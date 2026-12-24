# Optimiser un assistant IA sur Mini PC (24 Go de RAM, CPU uniquement) : du *Tool Calling* classique au *Programmatic Tool Calling*

## 1. Le Contexte et les vraies contraintes matérielles

Faire tourner un assistant IA complet en local sur un mini PC équipé de **24 Go de RAM**, **sans GPU** et avec un **CPU modeste** (pas de dernière génération) pose un vrai problème d'ingénierie. Sur le papier, 24 Go semblent confortables ; en conditions réelles, deux murs physiques s'imposent très vite.

### Le vrai budget RAM : pourquoi un gros modèle est inutilisable

Même si un modèle de 20B ou 30B de paramètres quantifié (par exemple en `Q4_K_M`) peut théoriquement « rentrer » dans 24 Go pour un test isolé, c'est une impasse pour un véritable assistant. La RAM doit être partagée entre plusieurs éléments indispensables :

* **Le système d'exploitation et les services de fond :** 2 à 5 Go (Linux léger ou Windows).
* **La stack applicative de l'assistant :** l'orchestrateur, les scripts locaux, les outils, éventuellement un serveur web, du vocal ou une base de données (2 à 4 Go).
* **La fenêtre de contexte (KV Cache) :** dès que l'assistant gère un historique et des retours d'outils, le cache mémoire consomme vite 1 à 3 Go supplémentaires.
* **La marge anti-swap :** si la RAM sature et déborde sur le SSD, les performances s'effondrent instantanément.

**Résultat :** le budget réaliste pour les poids du modèle tourne plutôt autour de **4 à 8 Go** (10 Go grand maximum en serrant tout).

### Le mur du CPU sur un mini PC modeste

Même si l'on parvient à faire tenir un modèle de 10B à 14B en mémoire, un CPU de mini PC qui n'est pas de dernière génération se heurte à deux limites :

* **La bande passante mémoire (vitesse de génération) :** pour générer chaque token, le CPU doit relire tous les poids actifs du modèle en RAM. Avec de la DDR4 standard (25 à 40 Go/s effectifs, voire moins en *single-channel*), un modèle dense de 10B à 14B en Q4 (~7 à 9 Go) plafonne à **2 à 4 tokens/seconde**, ce qui rend l'assistant péniblement lent.
* **Le temps de traitement du prompt (*prefill*) :** avant d'afficher le premier mot, le CPU doit digérer tout le prompt système, la description des outils et l'historique. Sans un CPU très récent (peu de cœurs performants, pas d'instructions AVX-512), un contexte chargé peut figer l'assistant **15 à 30 secondes** à chaque tour.

> **Nuance sur les modèles MoE (*Mixture of Experts*) :** un modèle MoE (ex. 14B de paramètres totaux mais seulement 2B à 3B actifs par token) allège effectivement la charge CPU lors de la génération. Toutefois, il continue d'occuper l'intégralité de son poids en RAM et reste limité en raisonnement par sa faible taille active.

**Conséquence directe :** pour garder une machine fluide et utilisable, on est contraint de se rabattre sur de **très petits modèles** (**1,5B à 4B**, éventuellement **7B–8B** à la limite du confortable).

---

## 2. Le Problème : l'échec du *Tool Calling* classique

Dans l'approche classique du *Tool Calling* (boucle JSON / ReAct), le LLM appelle un outil, reçoit toute la réponse brute dans son contexte, réfléchit, appelle un second outil, et ainsi de suite.

Sur notre mini PC et avec un petit modèle, cette méthode cumule tous les défauts :

* **Explosion de la latence CPU :** chaque aller-retour force le CPU à relancer un *prefill* sur un contexte qui grossit à chaque étape.
* **Saturation du contexte et de la RAM :** les retours bruts des outils (logs, listes de fichiers, résultats JSON verbeux) remplissent rapidement la fenêtre de contexte et font gonfler le KV Cache.
* **Hallucinations en chaîne :** les petits modèles perdent très vite le fil lorsque leur fenêtre de contexte est polluée par de multiples allers-retours et des données brutes.

---

## 3. La Solution envisagée : le *Programmatic Tool Calling* (*CodeAct*)

Pour contourner la lenteur des allers-retours et la saturation du contexte, une approche beaucoup plus efficace existe : le **Programmatic Tool Calling** (ou paradigme **CodeAct**).

Au lieu de demander au LLM d'enchaîner des appels JSON tour par tour, on lui demande de **générer à la volée un petit script** (souvent en Python) qui va lui-même appeler les outils, boucler, filtrer et traiter les données.

### Comparaison des deux approches

| Critère | *Tool Calling* classique (JSON / ReAct) | *Programmatic Tool Calling* (*CodeAct*) |
| :--- | :--- | :--- |
| **Fonctionnement** | Allers-retours multiples : 1 outil = 1 passe LLM. | Le LLM écrit un script en 1 passe, le script appelle les outils et filtre, le LLM rédige la réponse finale. |
| **Nombre de passes LLM** | $N$ passes (souvent 3 à 6 pour une tâche simple). | **2 passes** (génération du script + synthèse finale). |
| **Traitement des données** | Fait par le LLM dans sa fenêtre de contexte. | Fait nativement par le CPU (Python) en quelques millisecondes. |
| **Impact sur le contexte** | Contexte pollué par les sorties brutes des outils. | Contexte propre : seul le résultat final condensé revient au LLM. |

### Comment ça se déroule concrètement ?

1. **Demande utilisateur :** *« Regarde les 50 dernières lignes de logs, compte les erreurs 500 et vérifie s'il reste assez d'espace disque. »*
2. **Passe 1 (LLM) :** Le modèle génère un court script Python qui appelle `read_logs(50)`, compte les occurrences de `"500"`, appelle `get_disk_space()` et retourne un résumé minimal (ex. `{"erreurs_500": 4, "disque_libre_go": 12.4}`).
3. **Exécution locale :** Le mini PC exécute le script nativement en quelques millisecondes.
4. **Passe 2 (LLM) :** Le modèle reçoit uniquement ce résultat propre et formule une réponse claire pour l'utilisateur.

---

## 4. Les Avantages (sur le papier)

* **Réduction drastique du temps d'attente sur CPU :** en passant de plusieurs allers-retours à seulement deux passes LLM, on divise le temps de *prefill* et de génération.
* **Économie de RAM (KV Cache) :** les données intermédiaires ne rentrent jamais dans la fenêtre de contexte du modèle.
* **Fiabilité du traitement :** les calculs, tris, boucles et filtrages sont exécutés par du code déterministe, et non devinés par un petit modèle.
* **Moins d'hallucinations liées au bruit :** lors de la phase finale, le LLM ne lit qu'un résultat court et structuré.

---

## 5. Les Inconvénients et le vrai verrou technique

Si le *Programmatic Tool Calling* règle théoriquement le problème du CPU et du contexte, il se heurte à un **verrou majeur** dans notre configuration : **la puissance requise pour écrire du code fiable du premier coup**.

* **Les très petits modèles (1,5B à 4B) peinent à le faire :** générer un script sans faute de syntaxe, en utilisant les bons noms de fonctions et les bons arguments, demande une capacité de raisonnement que les modèles très légers n'ont généralement pas de façon fiable.
* **Le piège de la boucle de correction :** si le script généré à la volée plante à l'exécution, il faut renvoyer le message d'erreur au LLM pour qu'il corrige son code. Si le modèle échoue 2 ou 3 fois de suite, on retombe dans des allers-retours lents sur CPU et **on perd tout le bénéfice de l'approche**.
* **Un besoin de guidage très strict :** contrairement à une grosse IA capable d'improviser, un modèle local modeste (par exemple un 7B–8B spécialisé en code) ne réussira que si les outils exposés sont extrêmement simples, bien typés et accompagnés d'exemples clairs dans le prompt système.
* **Un risque de sécurité accru :** exécuter du code généré à la volée par un petit modèle qui peut se tromper impose de mettre en place une **sandbox stricte** (interpréteur restreint, aucun accès système non autorisé, *timeout* court pour bloquer les boucles infinies).

---

## 6. Conclusion : un vrai compromis d'ingénierie

Sur un mini PC de 24 Go tournant uniquement sur un CPU modeste, il n'existe pas de solution miracle :

1. **Les gros modèles** sont exclus par le budget RAM réel et la lenteur du CPU.
2. **Le *Tool Calling* classique** sur petits modèles échoue à cause des allers-retours lents et de la saturation du contexte.
3. **Le *Programmatic Tool Calling* (*CodeAct*)** est l'architecture la plus cohérente pour optimiser le CPU et la mémoire, mais elle bute sur la frontière de capacité des modèles légers : **plus le modèle est assez petit pour être rapide sur CPU, moins il est fiable pour générer le script sans erreur du premier coup.**

L'enjeu sur ce type de machine consiste donc à trouver le point d'équilibre exact — généralement autour d'un modèle spécialisé en code de taille intermédiaire (7B à 8B très bien quantifié) couplé à des outils ultra-simplifiés et strictement encadrés.



____________________________________________________________________________________________________________________________________________________________________



# Architecture d'un Agent IA Local : Vitesse $O(1)$ vs Polyvalence & Scaling

Ce document analyse le dilemme principal d'une stack IA locale sur matériel modeste : comment obtenir la rapidité d'exécution d'un script spécialisé ($O(1)$) sans perdre la capacité à répondre aux demandes imprévues de l'utilisateur ni exploser la charge de maintenance lorsque de nouveaux services (Paperless, IMAP, Home Assistant, Immich, etc.) sont ajoutés.

---

## Tableau comparatif

| Approche | Taille du prompt | Nb d'appels LLM | Polyvalence | Maintenance humaine | Exigence modèle local |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Scripts codés à la main** | $O(1)$ | 0 ou 1 | Faible | Élevée | Très faible (1B–3B) |
| **2. Tous les MCP en direct** | $O(n)$ | 3 à 6+ | Totale | Nulle | Moyenne (8B+) |
| **3. Meta-MCP (Tool Search)** | $O(1)$ | 2 à 4 | Totale | Faible | Moyenne (7B–8B) |
| **4. Code Mode (Sandbox PTC)** | $O(1)$ | 1 à 2 | Totale | Faible | Plus haute (7B–14B code) |
| **5. Hybride + Cristallisation** | $O(1)$ | 0–1 (fréquent) / 2+ (rare) | Totale | Progressive | Adaptative |

---

## Détail des options (Pour & Contre)

### Option 1 : Scripts préconstruits / Outils "Macro" ($O(1)$ strict)
Regrouper une chaîne d'actions précise (ex. *chercher dans Paperless + télécharger PDF + créer brouillon IMAP*) dans un seul outil ou une automatisation Home Assistant.

* **Pour :**
  * Ultra-rapide et déterministe (0 ou 1 seul appel LLM).
  * Fonctionne très bien même avec de très petits modèles locaux (1B–4B).
  * Zéro fuite de données volumineuses (PDF, gros JSON) dans le contexte du LLM.
* **Contre :**
  * Ne couvre que les scénarios anticipés à l'avance.
  * Charge de maintenance qui grandit à chaque nouveau besoin utilisateur.
  * Ne passe pas à l'échelle si l'utilisateur veut combiner librement plusieurs services.

---

### Option 2 : Tous les serveurs MCP exposés en direct ($O(n)$)
Brancher directement `paperless-mcp`, `imap-mcp`, Home Assistant, Immich, etc., sur Open WebUI.

* **Pour :**
  * Polyvalence maximale immédiate, aucune logique métier à coder à l'avance.
  * Ajout d'un nouveau service en quelques minutes.
* **Contre :**
  * **MCP Bloat :** le prompt système grossit à chaque nouvel outil (souvent 2 000 à 5 000+ tokens), ce qui rallonge fortement le temps de *prefill* sur un PC modeste.
  * Nécessite 3 à 6 allers-retours complets du LLM pour une tâche multi-étapes.
  * Plus il y a d'outils, plus les petits modèles locaux font d'erreurs de *tool-calling*.

---

### Option 3 : Meta-MCP / "Tool Search" (Contexte en $O(1)$)
Intercaler un proxy MCP qui n'expose au LLM que **2 outils fixes**, quel que soit le nombre de services derrière : `search_tools(besoin)` (recherche locale BM25/embeddings) et `call_tool(nom, params)`.

* **Pour :**
  * Taille du prompt système strictement constante ($O(1)$), même avec 200 outils derrière.
  * Polyvalence totale et ajout de nouveaux services (Immich, calendrier, etc.) sans alourdir le LLM.
  * Compatible avec tes serveurs MCP existants sans tout réécrire.
* **Contre :**
  * Ajoute une étape de recherche d'outil, donc reste à 2–4 appels LLM pour une tâche complexe.
  * Dépend de la qualité des descriptions d'outils pour que `search_tools` trouve le bon outil du premier coup.

---

### Option 4 : Code Mode / Sandbox PTC (Appels LLM en $O(1)$) A combiner avec le MoE et le stockage des poids en SSD
Donner au LLM **un seul outil** (`run_python`) dans un conteneur isolé où tes services sont exposés comme de simples fonctions Python (`paperless.search()`, `imap.create_draft()`, etc.). Le LLM écrit un mini-script à la volée pour répondre à n'importe quelle demande.

* **Pour :**
  * Réduit les tâches complexes et imprévues à **1 seul appel LLM** ($O(1)$ en contexte et en nombre d'appels).
  * Permet des opérations impossibles en MCP classique (boucles, calculs, filtres sur plusieurs documents) sans faire transiter les données dans le LLM.
  * Scaling naturel : ajouter un service revient à ajouter un petit module Python dans la sandbox.
* **Contre :**
  * Exige un modèle local bon en génération de code Python (souvent 7B–14B minimum).
  * Demande une vraie isolation de sécurité (conteneur sans accès réseau libre, pas d'actions destructrices comme `delete()` ou `send_email()`).
  * Si le script généré contient une erreur, un 2e appel LLM est nécessaire pour corriger.

---

### Option 5 : Architecture Hybride + Cristallisation progressive (Recommandée)
Combiner une **voie rapide $O(1)$** (routeur léger par intents HA ou embeddings en < 50 ms) pour les 80 % de demandes récurrentes, et une **voie polyvalente** (Option 3 ou 4) pour les 20 % d'imprévus.

* **Principe de cristallisation :** ne rien coder à l'avance. Laisser la voie polyvalente absorber les nouvelles demandes, et ne transformer une séquence en script $O(1)$ qu'à partir du moment où elle revient réellement plusieurs fois par mois.
* **Pour :**
  * Meilleur compromis vitesse / polyvalence / temps de maintenance.
  * La machine reste ultra-réactive au quotidien tout en restant capable de tout faire.
* **Contre :**
  * Un peu plus de plomberie initiale pour mettre en place le routeur entre voie rapide et voie polyvalente.

---

## Questions clés pour trancher

Avant de choisir et d'implémenter une architecture, voici les questions à se poser :

1. **Capacité du modèle local :** Quel modèle tourne actuellement sur Ollama (taille en milliards de paramètres, quantification, CPU vs GPU) ? Est-il assez fiable pour écrire du Python propre (*Code Mode*) ou vaut-il mieux rester sur du JSON simple (*Meta-MCP*) ?
2. **Temps de latence acceptable :** Quel temps d'attente maximum est tolérable pour une commande vocale (Home Assistant) vs une demande écrite (Open WebUI) ?
3. **Niveau de sécurité souhaité :** Quelles actions doivent être strictement interdites à l'IA (envoi direct de mail, suppression de documents Paperless, modification de fichiers) pour limiter les risques en *Code Mode* ou en *MCP* ?
4. **Fréquence des cas d'usage :** Quels sont les 2 ou 3 workflows qui reviennent vraiment toutes les semaines (candidats immédiats à la voie rapide $O(1)$) par rapport aux demandes ponctuelles ?
5. **Évolution prévue de la stack :** Quels autres services comptes-tu connecter prochainement (Immich, calendrier, domotique avancée, gestion financière) ? Plus la liste est longue, plus le *Meta-MCP* ou le *Code Mode* devient indispensable.
