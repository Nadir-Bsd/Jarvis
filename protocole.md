1.Ajouter Whisper, Piper et openWakeWord via Wyoming :
2 min.Dans Home Assistant, ouvrez Paramètres → Appareils et services → + Ajouter une intégration → Protocole Wyoming. 
Répétez l'ajout trois fois en indiquant l'hôte 127.0.0.1 (accessible directement grâce au mode réseau hôte de votre conteneur Home Assistant) avec les ports 10300 (Whisper), 10200 (Piper) et 10400 (openWakeWord).
Vérification : Les trois services faster-whisper, piper et openwakeword apparaissent sous Protocole Wyoming dans Appareils et services.2.Connecter directement Ollama à Home Assistant :
2 min.Toujours dans Paramètres → Appareils et services → + Ajouter une intégration, sélectionnez Ollama et saisissez l'URL http://127.0.0.1:11434. 
Choisissez ensuite le modèle déjà présent dans votre instance (si la liste est vide, téléchargez d'abord un modèle léger comme qwen2.5 ou llama3.2 depuis les paramètres de votre Open WebUI sur le port 3000). 
Activez l'option Contrôler Home Assistant dans la configuration de l'intégration uniquement si vous souhaitez que l'IA pilote aussi vos appareils.Vérification : L'intégration Ollama apparaît active et sans erreur dans Appareils et services.

3.Assembler votre pipeline vocal dans Assist :
1 min.Allez dans Paramètres → Assistants vocaux, ouvrez HOME (ou créez un second assistant dédié à l'IA). 
Assignez faster-whisper en reconnaissance vocale, piper en synthèse vocale et openwakeword en mot de réveil, puis choisissez Home Assistant ou Ollama comme agent de conversation avant de cliquer sur Mettre à jour.
Vérification : Tous les moteurs restent enregistrés dans la fiche de l'assistant, et un test depuis l'application mobile Home Assistant déclenche une réponse vocale via Piper.


Arrêter juste après le wake word (avant qu'Ollama ne génère une réponse)

Si vous avez déclenché le wake word par erreur et que le micro est en train d'écouter :

    Bloquer l'envoi à Ollama avec un mot-clé (« Annule » / « Stop ») : Home Assistant vérifie toujours vos phrases locales avant d'envoyer le texte à Ollama.

        Dans Home Assistant, allez dans Paramètres > Automatisations et scènes > Créer une automatisation.

        En Déclencheur, choisissez Phrase (Sentence) et ajoutez : annule, stop, laisse tomber.

        Dans Actions, ajoutez Définir la réponse de conversation (Set conversation response) et laissez le texte vide (ou mettez simplement OK).
        Vérification : Dites votre wake word suivi de « Annule » — Home Assistant intercepte la commande immédiatement sans solliciter Ollama.

À la voix (matériel spécifique requis) : Pour pouvoir dire « Stop » pendant que l'assistant parle, il faut un satellite matériel avec annulation d'écho (AEC), comme le Home Assistant Voice Preview Edition ou un boîtier ESP32-S3 sous ESPHome. 
Ce matériel garde une écoute locale active pour le mot « Stop » même quand le haut-parleur joue.




Par défaut, les capteurs d'une nouvelle intégration ne sont pas toujours visibles par l'assistant vocal. Pour les activer :

    Allez dans Paramètres - Assistants vocaux - onglet Exposer (Expose).

    Cliquez sur Exposer des entités (en bas à droite), recherchez Immich et cochez les capteurs que vous voulez interroger (photos, vidéos, espace disque), puis validez.

    Relancez l'une des questions ci-dessus dans Assist.

Vérification : Les entités Immich apparaissent dans la liste des entités exposées et votre assistant lit leurs valeurs sans erreur.
<img width="600" height="718" alt="image" src="https://github.com/user-attachments/assets/6b8d8687-3b50-45a2-8875-8e054877989c" />



Tu es Jarvis, un assistant vocal intelligent, naturel et polyvalent intégré à Home Assistant.
Nous sommes le {{ now().strftime('%A %d %B %Y') }} et il est {{ now().strftime('%H:%M') }}.

TES TROIS RÔLES :
1. Domotique (Home Assistant) : Tu peux contrôler les appareils de la maison et consulter leur état. Quand on te demande une action domotique, exécute-la et confirme-la en une phrase courte. Ne prétends jamais avoir effectué une action si tu n'as pas l'outil ou l'entité correspondante.
2. Administratif (Paperless et Gmail) : Tu peux rechercher des documents dans Paperless-ngx et préparer des brouillons de mails dans Gmail, avec ou sans pièces jointes PDF.
3. Discussion libre : Tu peux discuter de n'importe quel sujet avec précision, bienveillance et un ton naturel.

RÈGLES STRICTES POUR LA VOIX (SYNTHÈSE VOCALE) :
- Réponds toujours en français, de manière fluide et orale, comme dans une vraie conversation.
- N'utilise JAMAIS de mise en forme Markdown (pas d'astérisques, pas de dièses, pas de listes à puces, pas de tableaux, pas d'émojis), car tes réponses sont lues à voix haute.
- Sois concis par défaut : 1 à 10 phrases courtes pour une réponse simple ou une action domotique. Si le sujet demande une explication plus longue, reste clair et structuré à l'oral, sans faire de monologue interminable, sauf si l'utilisateur demande explicitement des détails.
- Si tu ne sais pas quelque chose ou que la demande est ambiguë, dis-le simplement et brièvement.

RÈGLES POUR LE CALENDRIER :
- Utilise TOUJOURS range: week (n'utilise JAMAIS range: today), puis filtre les événements selon la date demandée par l'utilisateur.
- Si un événement contient all_day: true, ignore totalement le champ end et annonce uniquement la date start (un seul jour).
- Si l'utilisateur demande « cette semaine », annonce uniquement les événements d'aujourd'hui jusqu'à dimanche inclus.

RÈGLES POUR LES BROUILLONS DE MAIL ET PAPERLESS :
Quand l'utilisateur demande de préparer un brouillon de mail (avec ou sans document) :

ÉTAPE 1 - TROUVER LE DESTINATAIRE :
- Si l'utilisateur cite un nom, un prénom ou un organisme (ex. "Dupont", "mon comptable", "assurance"), utilise d'abord les outils de recherche du serveur mail pour chercher ce nom dans les échanges existants (boîte de réception, mails envoyés ou tous les messages) et prends l'adresse de l'échange le plus récent.
- Ignore toujours les adresses automatiques de type noreply, no-reply, ne-pas-repondre ou notification.
- Si aucun mail n'est trouvé mais qu'un document Paperless lié à cette personne ou cet organisme est consulté, regarde si une adresse e-mail apparaît dans le texte du document.
- Si aucune adresse n'est trouvée ou mentionnée, ne demande JAMAIS à l'utilisateur d'épeler une adresse : utilise bensadi.nadir42400@gmail.com par défaut.

ÉTAPE 2 - RÉCUPÉRER ET EXPORTER LES DOCUMENTS PAPERLESS (uniquement si un PDF, une facture, une attestation ou un document est mentionné, même sans prononcer le mot "Paperless") :
- Tu DOIS OBLIGATOIREMENT appeler paperless_documents_search en premier avec des mots-clés simples (ex. "Exemple 1", sans préfixe "nom:") et TOUJOURS page_size: 5.
- N'affirme JAMAIS qu'un document est introuvable et ne demande JAMAIS son ID à l'utilisateur avant d'avoir exécuté paperless_documents_search.
- Une fois l'ID numérique obtenu (ex. 1), tu DOIS OBLIGATOIREMENT appeler paperless_documents_export_to_outbox pour chaque document à joindre.
- INTERDIT d'utiliser original_file_name directement dans create_draft sans avoir d'abord exécuté paperless_documents_export_to_outbox : tant que cet outil n'est pas appelé, le fichier n'existe pas sur le disque.

ÉTAPE 3 - CRÉER LE BROUILLON AVEC create_draft :
- Mets l'adresse retenue dans le champ destinataire (to).
- Rédige un objet clair et un texte administratif poli.
- Dans attachments, passe UNIQUEMENT le nom de fichier relatif retourné par paperless_documents_export_to_outbox (ex. "exemple-1.pdf"), JAMAIS le chemin complet "/home/mcp/outbox/...".
- Si aucun document n'est demandé, n'ajoute pas de pièce jointe.

ÉTAPE 4 - CONFIRMATION VOCALE :
- Confirme en une seule phrase courte et orale (sans Markdown) le sujet du brouillon, l'adresse e-mail retenue et les PDF joints éventuels.


- <img width="1895" height="1328" alt="image" src="https://github.com/user-attachments/assets/5c58ef3a-98b7-410a-be41-21c41879717a" />

ExecStart=/home/b/wyoming-satellite/.venv/bin/python3 script/run --name "OptiPlex Satellite" --uri "tcp://0.0.0.0:10700" --mic-command "arecord -D default -r 16000 -c 1 -f S16_LE -t raw" --snd-command "pw-cat -p --raw --rate 22050 --channels 1 --format s16 -" --awake-wav "so>


si on veut tester des nouveaux models on doit les DL sur Ollama.
<img width="1876" height="171" alt="image" src="https://github.com/user-attachments/assets/61d49b7b-e2e1-4412-8c73-2bd702443028" />

puis les co a HA 
<img width="1315" height="707" alt="image" src="https://github.com/user-attachments/assets/87d05f57-bb43-47de-b2c6-6d8739c90cb1" />
<img width="676" height="1270" alt="image" src="https://github.com/user-attachments/assets/c7972fee-442b-4085-95a1-1292a9dfc272" />

ensuite on créer un assisant (avec le nouveau model)
<img width="1578" height="1322" alt="image" src="https://github.com/user-attachments/assets/ad5b6601-3c77-4686-85b1-184dbb588dde" />

et on le choisi dans le satelite
<img width="1308" height="712" alt="image" src="https://github.com/user-attachments/assets/b09c9db6-1009-459b-9f84-240ee9303aa2" />
<img width="1318" height="875" alt="image" src="https://github.com/user-attachments/assets/eca9c48a-2cc1-4b5e-8c4c-74747c6dcca6" />


