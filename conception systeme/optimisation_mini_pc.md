# Optimisation d'une Stack IA Locale (Paperless + IMAP + Home Assistant)

Ce document recense les pistes d'architecture et d'optimisation matérielle pour accélérer un workflow agentique local (**recherche de PDF dans Paperless-ngx → création de brouillon mail via IMAP MCP**) sur une machine aux ressources modestes.

## Stack actuelle

- **Inférence & Interface :** Ollama, Open WebUI
- **Connecteurs MCP :** `paperless-mcp`, `imap-mcp`
- **Domotique & Voix :** Home Assistant, Faster-Whisper (STT), Piper (TTS), OpenWakeWord
- **Stockage & Médias :** Paperless-ngx (+ Redis), Immich (+ Postgres, ML, Valkey)

---

## 1. Analyse des pistes initiales

### Piste A : Script préconstruit façon PTC (*Programmatic Tool Calling*)
L'objectif est de remplacer une boucle agentique lente (3 à 5 appels LLM successifs : *chercher → lire → récupérer le PDF → rédiger → créer le brouillon*) par **un seul appel LLM**, voire aucun pour les cas récurrents.

- **Avantages :** Gain de latence immédiat, comportement déterministe, réduction drastique de la charge CPU/RAM.
- **Limites de Home Assistant seul :** Le YAML/Jinja de HA devient complexe dès qu'il faut manipuler des fichiers binaires (pièces jointes PDF), gérer les erreurs HTTP ou exposer proprement l'outil à Open WebUI.
- **Alternative recommandée (même philosophie) :** Déployer un micro-service Python (**FastMCP**) ou un workflow **n8n** qui expose *un seul outil composite* :
  ```text
  prepare_email_draft(search_query, recipient, context)
  ```
  Le script interroge directement l'API Paperless, télécharge le PDF et crée le brouillon IMAP avec la pièce jointe. L'IA n'a plus qu'à générer un JSON de 3 paramètres, et Home Assistant peut aussi appeler ce script directement sans passer par le LLM.

### Piste B : Modèle MoE avec déchargement disque (*Offloading*)
L'idée de stocker les poids sur disque et de ne charger que les experts actifs en RAM se heurte au goulot d'étranglement I/O dès que le stockage n'est pas un NVMe très rapide (et même avec un NVMe, la latence par token reste élevée).

- **Alternative viable sur machine modeste :** Utiliser un **petit MoE qui tient intégralement en RAM** sans jamais toucher au disque.
  - *Exemple :* Un modèle ~30B totaux avec seulement **~3B de paramètres actifs** par token (type `Qwen3-30B-A3B` en Q4, ~18 Go de RAM).
  - *Résultat :* Vitesse d'inférence d'un modèle 3B avec la qualité d'un modèle bien plus grand, si la machine dispose de 24 à 32 Go de RAM.

---

## 2. Optimisations d'architecture et de workflow

### Réduire le "MCP Bloat" (temps de *prefill*)
Sur un PC peu puissant, la lenteur vient souvent du **prefill** (temps de lecture du prompt avant le premier token). Chaque serveur MCP injecte les schémas JSON de *tous* ses outils dans le prompt système (souvent 2 000 à 5 000 tokens avant même la question).

- Filtrer les outils exposés par `paperless-mcp` et `imap-mcp` (désactiver la suppression, l'édition de tags, etc.).
- Créer des **presets/modèles dédiés dans Open WebUI** qui ne chargent que les 2 ou 3 outils strictement nécessaires au workflow mail.
- *Bénéfice :* *Time To First Token* (TTFT) divisé par 2 à 3 et moins d'hallucinations lors du *tool-calling*.

### Déplacer le travail IA en asynchrone (à l'ingestion)
Éviter de faire lire l'OCR complet des PDF au LLM au moment où l'utilisateur demande un brouillon.

- Analyser les documents **une seule fois à leur arrivée** dans Paperless (via *Paperless-AI* ou un script cron nocturne) pour générer : titre normalisé, correspondant, date, tags propres et résumé court en métadonnée.
- Lors de la demande de mail, la recherche se fait instantanément sur ces métadonnées propres.

### Architecture "Petit Routeur + Rédacteur" (ou Templates)
Ne pas utiliser un seul gros modèle pour toutes les étapes :

1. **Extraction / Routage :** Un très petit modèle (1.5B–4B) ou les *intents* natifs de Home Assistant extraient les paramètres (*document, destinataire*).
2. **Rédaction :** Utiliser de simples **templates** remplis avec les métadonnées Paperless pour les mails administratifs récurrents (instantané), et réserver le LLM principal aux mails complexes.

---

## 3. Optimisations d'inférence locale

### Quantifier le KV Cache dans Ollama
Le KV Cache (en `f16` par défaut) grossit vite avec les schémas MCP et le texte OCR, ce qui peut forcer un basculement VRAM → CPU.

Ajouter ces variables d'environnement au conteneur `ollama` :

```yaml
environment:
  - OLLAMA_FLASH_ATTENTION=1
  - OLLAMA_KV_CACHE_TYPE=q8_0   # Divise la RAM du contexte par ~2 (q4_0 pour /4)
  - OLLAMA_KEEP_ALIVE=30m       # Garde le modèle chargé en RAM entre deux requêtes
```

- Penser également à limiter `num_ctx` (ex. `8192` au lieu de `32768`) pour éviter de réserver inutilement de la RAM.

### Quantifications dynamiques
Privilégier les quantifications modernes (`IQ4_XS` ou *Unsloth Dynamic Quants*) plutôt qu'un `Q4_0` classique. Elles conservent les couches sensibles (attention, routage) en plus haute précision, ce qui améliore nettement la fiabilité du *tool-calling* à empreinte mémoire égale.

### Speculative Decoding / MTP (*Multi-Token Prediction*)
Utiliser un mini *draft model* de la même famille (ex. `0.6B` pour accélérer un `8B`) ou les têtes natives MTP permet un gain de vitesse de **1,5× à 3× sans perte de qualité**.
- *Attention :* Très efficace sur **GPU**, mais gain quasi nul en **CPU-only** (les deux modèles se disputent la même bande passante RAM).

### Passer à `llama-server` (`llama.cpp`) pour un contrôle fin
Si Ollama atteint ses limites, `llama-server` permet :
- Un placement fin couche par couche (ex. garder l'attention sur GPU et les experts MoE sur CPU via `-ot`).
- Un *prompt caching* plus agressif (idéal pour les longs prompts système MCP fixes).
- Un réglage précis des threads CPU.

---

## 4. Feuille de route (Checklist)

- [ ] Activer `OLLAMA_FLASH_ATTENTION=1` et `OLLAMA_KV_CACHE_TYPE=q8_0` dans le `docker-compose.yml`.
- [ ] Restreindre la liste des outils MCP exposés dans Open WebUI.
- [ ] Prototyper un outil macro unique (`FastMCP` ou `n8n`) pour fusionner recherche Paperless + création brouillon IMAP.
- [ ] Mettre en place l'enrichissement asynchrone des métadonnées Paperless.
- [ ] Tester un modèle MoE résidant en RAM (si capacité RAM suffisante).1. Le script préconstruit dans HA façon PTC (Programmatic Tool Calling)C'est de loin ton meilleur levier immédiat. Aujourd'hui, un workflow agentique classique enchaîne 3 à 5 cycles complets d'inférence (chercher dans Paperless → lire le résultat → récupérer le PDF → rédiger → créer le brouillon IMAP). En regroupant tout dans un seul outil "macro", tu réduis ça à 1 seul appel LLM — voire zéro pour les cas répétitifs via une automatisation HA.La limite de HA seul : le YAML/Jinja de Home Assistant devient vite pénible dès qu'il faut manipuler des pièces jointes PDF binaires, gérer des erreurs réseau ou exposer proprement le flux à Open WebUI.L'alternative plus propre sur le même principe : un petit conteneur Python FastMCP (ou un workflow n8n) qui expose un seul outil composite du type prepare_email_draft(search_query, recipient, context). Ce script interroge directement l'API Paperless, récupère le PDF et crée le brouillon IMAP avec la pièce jointe. L'IA n'a plus qu'à fournir 3 paramètres JSON, et tu peux aussi déclencher ce même endpoint depuis HA sans passer par le LLM.2. Le MoE avec stockage disque + experts en RAMTu as déjà mis le doigt sur le mur physique : le streaming d'experts depuis le stockage (mmap/offloading disque) s'effondre dès que le disque n'est pas un NVMe très rapide — et même sur un bon NVMe, la latence à chaque token reste pénible.L'angle mort intéressant du MoE : un petit MoE qui tient intégralement en RAM (sans jamais toucher au disque). Par exemple un modèle ~30B totaux avec seulement ~3B de paramètres actifs par token (type Qwen3-30B-A3B en Q4, ~18 Go de RAM). Si tu as 24–32 Go de RAM, tu obtiens la vitesse de calcul d'un petit modèle 3B avec la qualité d'un modèle bien plus gros, le tout sans aucune lecture disque.Autres techniques d'optimisation en local (sans changer de PC)1. Couper le "MCP Bloat" (souvent la vraie cause de lenteur)Sur un PC peu puissant, ce qui tue la réactivité n'est pas toujours la génération, mais le prefill (le temps de lecture du prompt avant le 1er mot).   Chaque serveur MCP (paperless-mcp, imap-mcp, HA) injecte les schémas JSON de tous ses outils dans le prompt système à chaque tour — facilement 2 000 à 5 000 tokens consommés avant même ta question.Action : filtre les outils exposés (désactive les actions d'édition, suppression, gestion de tags inutiles pour ce workflow) et crée des modèles/presets dédiés dans Open WebUI qui ne connectent que les 2 ou 3 outils strictement nécessaires. Moins d'outils = prompt plus court, Time To First Token divisé par 2 ou 3, et beaucoup moins d'erreurs de tool-calling.
2. Quantifier le KV Cache dans Ollama   Quand tu ajoutes du contexte (schémas MCP + texte OCR de Paperless), le KV Cache (en f16 par défaut) gonfle vite et peut faire basculer une partie du modèle de la VRAM vers le CPU.   Ajoute ces variables d'environnement à ton conteneur ollama :environment:
  - OLLAMA_FLASH_ATTENTION=1
  - OLLAMA_KV_CACHE_TYPE=q8_0   # divise la mémoire du contexte par ~2 sans perte visible (ou q4_0 pour /4)
  - OLLAMA_KEEP_ALIVE=30m       # évite de recharger le modèle en RAM à chaque requête
Passer en q8_0 réduit d'environ moitié l'empreinte mémoire du contexte avec un impact quasi imperceptible sur la qualité. Pense aussi à borner num_ctx (ex. 8192 au lieu de 32768) : chaque doublement du contexte double la RAM réservée au cache.

3. Déplacer le travail IA en asynchrone (hors temps réel)

Au lieu de demander au LLM d'analyser le contenu OCR des PDF au moment où tu veux envoyer ton mail, fais le travail une seule fois à l'ingestion dans Paperless (la nuit ou à l'arrivée du document, via Paperless-AI ou un petit cron) : titre normalisé, correspondant, date, tags propres et court résumé en métadonnée.

    Quand tu demandes ensuite un brouillon, la recherche devient une requête instantanée sur des métadonnées propres — l'IA n'a même plus besoin d'ingérer le texte du PDF.

4. Découper en "Petit routeur + Rédacteur" (ou Templates)Tu n'as pas besoin d'un seul gros modèle pour tout faire :Un modèle minuscule (1.5B–4B) ou les intents natifs de Home Assistant se chargent d'extraire les paramètres (quel document ? quel destinataire ?).   Pour des mails administratifs récurrents, un simple template de texte rempli avec les métadonnées Paperless évite complètement la rédaction IA (quasi instantané). Tu réserves le plus gros modèle aux mails complexes qui demandent une vraie rédaction.

5. Moteur d'inférence, Quants dynamiques et Speculative DecodingQuantifications dynamiques (IQ4_XS / Unsloth Dynamic Quants) : plutôt qu'un Q4_0 basique, les quants modernes gardent les couches sensibles (attention / routage) en plus haute précision tout en compressant le reste — à taille RAM identique, le tool-calling est nettement plus fiable.   Speculative Decoding / MTP : un mini draft model de la même famille (ex. 0.6B pour accélérer un 8B) ou les têtes natives Multi-Token Prediction accélèrent la génération de 1,5× à 3× sans perte de qualité. Attention toutefois : le gain est massif sur GPU, mais quasi nul en CPU-only car les deux modèles se disputent la même bande passante RAM.   Remplacer Ollama par llama-server (llama.cpp) si tu veux pousser l'optimisation matérielle : contrôle fin du placement couche par couche (garder l'attention sur GPU et les experts MoE sur CPU via -ot), prompt caching plus agressif et meilleur contrôle des threads CPU.  
