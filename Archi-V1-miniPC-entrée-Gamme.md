# Document d'Architecture Technique (DAT) — Assistant IA 100 % Local

**Statut :** Validé pour prototypage (V1 — Gamme d'entrée)  
**Cible matérielle (Prototype) :** Mini PC — 24 Go RAM, CPU modeste uniquement (sans GPU dédié)  
**Positionnement produit :** Assistant vocal et écrit **100 % traitement local**, zéro cloud IA, fonctionnel même Internet coupé (confidentialité absolue des données).

---

## 1. Contexte, Vision Produit & Contraintes

### 1.1 Positionnement et exigences produit
* **Confidentialité stricte :** Aucune donnée utilisateur (voix, documents, mails, domotique) ne quitte le matériel local. Les services externes (ex. IMAP) ne sont synchronisés que si l'utilisateur choisit de les connecter.
* **Expérience utilisateur (« effet waouh ») :** Interaction naturelle à la voix (STT + TTS locaux) et à l'écrit (Open WebUI / Home Assistant), avec une latence perçue faible.
* **Scalabilité multi-services :** Capacité à brancher progressivement de nouveaux connecteurs (Paperless-ngx, IMAP, Home Assistant, Immich, Calendrier, etc.) sans dégrader les performances du LLM.
* **Vision multi-gammes :**
  * **Gamme d'entrée (objet de ce document) :** Matériel modeste (CPU uniquement), architecture hybride ultra-optimisée.
  * **Gammes supérieures (futur) :** Matériel doté de RAM rapide / mémoire unifiée (64–128 Go) ou accélération GPU, permettant de faire tourner des modèles MoE intégralement en RAM et d'évoluer vers du *Programmatic Tool Calling* (*CodeAct*) tout en conservant les mêmes connecteurs métier.

### 1.2 Contraintes matérielles réelles (24 Go RAM, CPU uniquement)
* **Budget RAM effectif pour le LLM :** Une fois l'OS (2,5–4 Go), la stack applicative + voix (2–4 Go), le KV Cache (1–3 Go) et la marge anti-swap déduits, le poids du modèle doit rester entre **4 et 8 Go** (`Q4_K_M`).
* **Mur de la bande passante mémoire :** Sur DDR4 standard, un modèle dense de 10B–14B plafonne à 2–4 tokens/s sur CPU.
* **Mur du *prefill* (traitement du prompt) :** Sans GPU ni instructions CPU récentes, un prompt système chargé (plusieurs milliers de tokens d'outils) fige l'assistant 15 à 30 secondes à chaque tour.
* **Conséquence :** Le modèle local doit rester compact (**4B à 8B**), et la taille du prompt système doit être strictement maintenue en **$O(1)$**.

---

## 2. Analyse Comparative des Architectures Envisagées

| Approche | Taille du prompt | Appels LLM / tâche | Polyvalence | Maintenance | Exigence modèle |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Scripts codés à la main (Macros)** | $O(1)$ | 0 ou 1 | Faible | Élevée | Très faible (1B–3B) |
| **2. Tous les MCP exposés en direct** | $O(n)$ | 3 à 6+ | Totale | Nulle | Moyenne (8B+) |
| **3. Meta-MCP (*Tool Search* pur)** | $O(1)$ | 2 à 4 | Totale | Faible | Moyenne (4B–8B) |
| **4. Code Mode / Sandbox (*CodeAct*)** | $O(1)$ | 1 à 2 | Totale | Faible | Élevée (7B–14B code) |
| **5. LLM au second plan (Sans agent)** | $O(1)$ | 0 ou 1 | Moyenne | Moyenne | Faible (3B–4B) |
| **6. Hybride (Voie rapide + Meta-MCP)** | **$O(1)$** | **0–1 (80 %) / 2–4 (20 %)** | **Totale** | **Progressive** | **Adaptée (4B–8B)** |

### Synthèse des Pour & Contre par option

1. **Scripts préconstruits / Macros ($O(1)$ strict)**
   * **Pour :** Ultra-rapide, déterministe, zéro fuite de données dans le contexte, fonctionne sur très petits modèles.
   * **Contre :** Rigide, ne couvre que les cas anticipés, charge de maintenance croissante à chaque nouveau besoin client.
2. **Tous les serveurs MCP en direct ($O(n)$)**
   * **Pour :** Polyvalence immédiate, ajout d'un service en quelques minutes.
   * **Contre :** *MCP Bloat* (prompt système de 2 000 à 5 000+ tokens), explosion du temps de *prefill* sur CPU, hausse des hallucinations de *tool-calling* sur petits modèles.
3. **Meta-MCP (*Tool Search* pur)**
   * **Pour :** Prompt système strictement constant en $O(1)$ (réutilisation maximale du KV Cache), extensible à l'infini, compatible avec l'écosystème MCP existant.
   * **Contre :** Coûte 2 à 4 passes LLM sur CPU pour les tâches complexes (latence élevée si utilisé pour les commandes du quotidien).
4. **Code Mode / *Programmatic Tool Calling* (*CodeAct*)**
   * **Pour :** Réduit les tâches complexes à 1–2 passes LLM, traitement déterministe des données en Python.
   * **Contre :** Inadapté aux petits modèles 4B–7B (erreurs de syntaxe entraînant des boucles de correction lentes sur CPU), nécessite une sandbox de sécurité stricte. *Écarté pour la gamme d'entrée, conservé pour les gammes supérieures.*
5. **LLM au second plan (Orchestrateur Python pur, sans boucle d'agent)**
   * **Pour :** Très fiable, zéro hallucination d'orchestration, latence minimale.
   * **Contre :** Trop rigide pour un produit commercial multi-services ; perd la capacité à absorber des demandes imprévues ou formulées de manière très floue sans développement spécifique.

---

## 3. Choix d'Architecture Retenu (ADR)

**Décision :** Adoption de l'**Architecture Hybride (Option 6)** combinant :
1. Une **Voie Rapide $O(1)$** (routeur sémantique léger + macros Python) pour absorber les ~80 % de tâches récurrentes.
2. Une **Voie Polyvalente via Proxy Meta-MCP** pour absorber les ~20 % de demandes imprévues, complexes ou formulées de manière non conventionnelle.
3. Une **Cristallisation progressive** (manuelle en V1 à partir des logs du proxy) pour transformer les séquences fréquentes en macros $O(1)$.

### Pourquoi ce choix ?
* **Préserve le KV Cache :** En gardant un Meta-MCP pur (outils fixes `search_tools` et `call_tool`), le prompt système ne varie jamais, ce qui maximise la réutilisation du KV Cache sur `llama.cpp` / Ollama.
* **Préserve l'intelligence sur les phrases floues :** Contrairement à une pré-injection pure par embeddings, le LLM reste capable de reformuler une demande implicite ou imagée en mots-clés propres avant d'interroger le moteur de recherche d'outils.
* **Évite la sur-ingénierie en V1 :** Pas de sandbox *CodeAct* complexe ni de moteur de cristallisation automatique dès le départ.

---

## 4. Architecture Détaillée & Composants

### 4.1 Schéma logique des flux

```text
[Utilisateur (Voix / Open WebUI / HA)]
                 │
                 ▼
┌────────────────────────────────────────────────────────┐
│  ÉTAGE 0 : Routeur Sémantique (ONNX + BM25, < 50 ms)   │
└───────────────┬──────────────────────────┬─────────────┘
                │ (~80 % récurrents)       │ (~20 % imprévus / flous)
                ▼                          ▼
┌────────────────────────────┐  ┌─────────────────────────────────────┐
│   VOIE RAPIDE O(1)         │  │   LLM LOCAL (4B–8B Q4_K_M)          │
│   Macros Python natives    │  │   Prompt système fixe O(1)          │
│   (0 ou 1 appel LLM court  │  │   Outils : search_tools / call_tool │
│    pour extraction JSON)   │  └──────────────────┬──────────────────┘
└─────────────┬──────────────┘                     │ ⇄ (2 à 4 passes max)
              │                                    ▼
              │                 ┌─────────────────────────────────────┐
              │                 │   PROXY META-MCP (Point unique)     │
              │                 │   • Moteur Search (ONNX + BM25)     │
              │                 │   • Filtre de sortie & artifact_id  │
              │                 │   • Pare-feu (confirmation humaine) │
              │                 │   • Journalisation (logs)           │
              │                 └──────────────────┬──────────────────┘
              │                                    │
              ▼                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│   SERVEURS MCP & SERVICES LOCAUX                                    │
│   Paperless-ngx  ·  IMAP  ·  Home Assistant  ·  Immich  ·  Agenda   │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Rôle exact de chaque brique

1. **Chaîne Vocale & Latence Perçue (UX)**
   * **STT / TTS locaux :** `whisper.cpp` (entrée) + moteur léger sur CPU type Kokoro ou Piper (sortie).
   * **Masquage de latence :** Dès qu'une requête bascule vers la voie polyvalente, lecture immédiate (< 300 ms) d'une courte phrase de transition (*« Je regarde ça dans tes documents… »*).
   * **Streaming vocal :** Envoi de la réponse du LLM au TTS phrase par phrase (dès le premier point ou virgule).
2. **Étage 0 — Routeur Sémantique**
   * Utilise un petit modèle d'embeddings local (`bge-small` ou `all-MiniLM` en ONNX) couplé à BM25.
   * Compare la requête au catalogue des macros cristallisées. Au-dessus d'un seuil de confiance strict → **Voie Rapide** ; sinon → **Voie Polyvalente**.
3. **Voie Rapide $O(1)$ (Macros Python)**
   * **Cas déterministe** (ex. domotique simple) : 0 appel LLM, exécution directe + réponse vocale pré-variée.
   * **Cas paramétré** (ex. *« dernière facture EDF »*) : 1 appel LLM ultra-court avec *Structured Outputs* (grammaire JSON forcée) pour extraire les paramètres, puis exécution Python native.
4. **Proxy Meta-MCP (Couche d'orchestration et de sécurité)**
   * **Outils exposés au LLM (uniquement 2) :**
     * `search_tools(queries: list[str])` : accepte une **liste** de besoins pour récupérer tous les outils nécessaires en une seule passe via le moteur ONNX/BM25 interne.
     * `call_tool(name: str, params: dict)` : exécute l'outil cible.
   * **Filtre anti-explosion du KV Cache :** Tronque les listes verbeuses, supprime les champs inutiles et remplace les objets lourds (PDF, pièces jointes) par un identifiant temporaire (`artifact_id: "doc_42"`) stocké localement et lisible directement par les autres outils MCP.
   * **Pare-feu centralisé :** Classe chaque outil en `read_only` (exécution libre) ou `side_effect` (ex. `send_email`, `delete_document` → mise en pause et confirmation humaine obligatoire).
   * **Découplage métier :** Les connecteurs (Paperless, IMAP, HA, Immich) restent indépendants du LLM pour être réutilisables tels quels dans les futures gammes (*CodeAct*).
5. **Cristallisation Progressive (V1 manuelle)**
   * Le proxy journalise les séquences d'outils réussies.
   * Lorsqu'une chaîne d'outils revient régulièrement (ex. `paperless.search` → `paperless.download` → `imap.create_draft`), elle est figée en script Python macro et ajoutée **à la fois** au Routeur Rapide et comme outil unique dans l'index du Meta-MCP.

---

## 5. Budget RAM Estimé (Cible : 24 Go)

| Composant | Empreinte RAM estimée | Notes |
| :--- | :--- | :--- |
| **OS + services système (Linux léger, Docker)** | 2,5 à 4,0 Go | Base système |
| **LLM local (4B à 8B `Q4_K_M`) + KV Cache** | 3,5 à 7,0 Go | Prompt $O(1)$ = KV Cache maîtrisé |
| **Chaîne vocale locale (STT + TTS)** | 1,0 à 2,0 Go | `whisper.cpp` + Piper/Kokoro |
| **Routeur + Embeddings ONNX** | 0,2 à 0,5 Go | Partagé entre Étage 0 et Meta-MCP |
| **Stack applicative + Proxy Meta-MCP + MCPs** | 1,5 à 3,0 Go | Open WebUI, connecteurs locaux |
| **Marge libre anti-swap** | **7,5 à 15,3 Go** | **Zéro débordement SSD garanti** |

---

## 6. Prochaines Étapes (Feuille de route Prototype)

1. **Benchmark matériel :** Mesurer sur le Mini PC actuel la vitesse de *prefill* et de génération (tokens/s) de 2–3 modèles (4B à 8B) en mode *Structured Outputs* (JSON strict).
2. **Squelette du Proxy Meta-MCP :** Implémenter en Python les 2 outils (`search_tools` en liste + `call_tool`), l'indexation ONNX/BM25, le filtre `artifact_id` et le pare-feu `read_only` / `side_effect`.
3. **Intégration de 2 services pilotes :** Connecter Home Assistant (cas rapide) et Paperless-ngx ou IMAP (cas polyvalent + texte non structuré) pour valider les deux voies de bout en bout.
4. **Intégration vocale :** Brancher STT/TTS avec streaming phrase par phrase et phrases de transition.
