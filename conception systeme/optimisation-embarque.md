# Optimisations Embarqué & Edge AI pour une Stack IA Locale

Les ingénieurs en systèmes embarqués et en *Edge AI* travaillent sous des contraintes identiques à celles d'un serveur domestique ou d'un mini-PC modeste : **RAM limitée, bande passante mémoire serrée, stockage lent et ressources CPU partagées**. Ce document recense les techniques issues de ce domaine directement applicables à une stack IA locale (Ollama / `llama.cpp`, MCP, Home Assistant, Paperless, Immich).

---

## 1. Machines à états → Décodage contraint (GBNF / JSON Schema)

En embarqué, on ne parse jamais du texte libre : on impose un protocole strict via une machine à états finis (FSM).

* **Application LLM :** Activer le **Constrained Decoding** (grammaires GBNF dans `llama.cpp` ou paramètre `format` / JSON Schema dans Ollama). Le moteur masque mathématiquement les tokens invalides à chaque étape de génération.
* **Bénéfices :**
  * Zéro blabla inutile avant ou après la réponse.
  * Zéro erreur de syntaxe JSON, donc zéro *retry*.
  * Un petit modèle (1.5B–4B) devient aussi fiable qu'un modèle plus gros pour remplir des appels d'outils.

---

## 2. Tables précalculées (LUT) → Prefix Caching & piège du préfixe dynamique

En embarqué, tout ce qui est constant est précalculé une seule fois en mémoire au démarrage.

* **Application LLM :** Le **Prompt / Prefix Caching** (`llama-server` ou Ollama) conserve en RAM l'état déjà calculé du prompt système et des schémas d'outils MCP. À la requête suivante, le modèle ne relit que les nouveaux tokens.
* **Le piège à éviter :** Injecter la date ou l'heure exacte (`14:32:07`) *au tout début* du prompt système invalide 100 % du cache à chaque requête et force un recalcul complet (*prefill*).
* **Règle d'or :** Placer **tout le contenu statique au début** (instructions, schémas MCP) et **tout le contenu dynamique à la fin** (date, heure, état courant), juste avant la question de l'utilisateur.

---

## 3. Ordonnancement & mémoire figée (Éviter la guerre de RAM)

En temps réel embarqué, deux tâches lourdes ne se disputent jamais le bus mémoire et le *swap* sur stockage lent est proscrit.

* **Contexte stack Docker :** Faire cohabiter Ollama, Immich ML, Paperless OCR, Whisper et Piper sur une même machine peut déclencher du swap (effondrement des performances) ou l'*OOM Killer* Linux si aucun swap n'est présent.
* **Actions concrètes :**
  * **Verrouiller les poids en RAM :** Utiliser `mlock` (si disponible) et limiter le swap (`vm.swappiness=1`) pour empêcher l'OS de décharger le LLM sur disque.
  * **Isolation via cgroups Docker :** Plafonner `cpus` et `mem_limit` sur les services secondaires (`immich_machine_learning`, `paperless`), et abaisser leur priorité (`nice` / `ionice`) face à Ollama et Whisper.
  * **Planification temporelle (*Time-Division Multiplexing*) :** Déporter les gros traitements (indexation ML Immich, gros lots OCR Paperless) sur des plages nocturnes ou d'inactivité.

---

## 4. Overlays mémoire → 1 modèle figé + Hot-swap de LoRA

Sur un stockage lent, décharger un modèle de plusieurs gigaoctets pour en charger un autre crée des temps morts importants. En embarqué, on garde un noyau fixe en RAM et on applique de légers patchs (*overlays*).

* **Application LLM :** Conserver **un seul modèle de base résident en RAM** (`OLLAMA_KEEP_ALIVE=-1`) et charger à la volée des **adaptateurs LoRA** (quelques mégaoctets) selon la tâche (tool-calling, code, rédaction) via `llama.cpp`.
* **Bénéfice :** Changement de spécialité en quelques millisecondes, sans aucune lecture disque lourde.

---

## 5. Pipeline multi-étages façon "Wake Word" (Réveil progressif)

Tout comme `openwakeword` (ultra-léger, toujours actif) ne réveille `whisper` qu'au mot-clé, le même principe s'applique aux requêtes texte et agents.

* **Application LLM :** Intercaler un micro-routeur avant le LLM principal, basé sur un petit modèle d'embeddings quantifié en **INT8 sur ONNX Runtime** (~30 Mo, exécution en 10 à 20 ms sur CPU).
* **Fonctionnement :**
  1. Si la demande correspond à un schéma connu (score > 90 %), déclencher directement le script $O(1)$ sans réveiller Ollama.
  2. Sinon, basculer sur le LLM principal.

---

## 6. Protocoles compacts & Silicium oublié

* **Minification des payloads :** Supprimer l'indentation inutile dans les réponses JSON des serveurs MCP et filtrer les champs techniques superflus (IDs internes, permissions, métadonnées inutiles) avant de les renvoyer au LLM.
* **Buffer circulaire (*Ring Buffer*) :** Limiter l'historique conservé dans la fenêtre de contexte au prompt système + les 2 ou 3 derniers échanges utiles.
* **Exploiter l'iGPU dormant :** Même sans carte graphique dédiée, l'iGPU intégré d'un processeur Intel ou AMD peut être exploité via **OpenVINO** ou **`llama.cpp` (Vulkan)** pour accélérer l'inférence ou décharger des tâches annexes (`immich_machine_learning`, `faster-whisper`) afin de libérer le CPU principal.

---

## Checklist d'implémentation

- [ ] Vérifier l'ordre du prompt système (statique au début, date/heure à la fin) pour préserver le *Prefix Caching*.
- [ ] Activer le décodage contraint (JSON Schema / GBNF) sur les appels d'outils.
- [ ] Ajouter des limites `cpus` et `mem_limit` sur `immich_machine_learning` et `paperless` dans Docker Compose.
- [ ] Planifier les traitements lourds (OCR / indexation photos) hors heures d'utilisation.
- [ ] Nettoyer/minifier les réponses JSON renvoyées par les outils MCP.
- [ ] Vérifier la présence d'un iGPU exploitable (Vulkan / OpenVINO) sur le serveur.
