
Voici, dans l'ordre exact, les étapes réalisées pour connecter ton compte Gmail à Paperless-ngx, sous forme de protocole réutilisable :Identifier le prérequis dans Paperless-ngx : ouvrir le menu Courriel à gauche avant de créer une règle, car une règle de courriel ne peut pas être enregistrée tant qu'aucun compte n'est configuré dans Comptes de messagerie (le menu déroulant Compte reste vide).
Vérifier l'accès IMAP dans Gmail : ouvrir Gmail sur navigateur, puis aller dans Paramètres → Voir tous les paramètres → Transfert et POP/IMAP et regarder la section Accès IMAP. Aucune case n'est à modifier, l'accès IMAP étant actif par défaut (seules les options de suppression et de limite de dossiers s'affichent).

Ouvrir la page des mots de passe d'application Google : s'assurer que la Validation en 2 étapes est activée sur le compte Google, puis se rendre sur [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords).Passer la vérification d'identité Google (sur Firefox) : si la page Confirmez qu'il s'agit bien de vous bloque sur la clé d'accès et que Firefox affiche la fenêtre Appuyez sur votre clé de sécurité, cliquer sur Annuler dans la fenêtre Firefox puis sélectionner Autres méthodes de validation (ou ouvrir [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) sur un téléphone connecté au compte Google ou sur Chrome) pour valider son identité.

Générer le mot de passe d'application : dans Nom de l'appli, saisir Paperless-ngx (ou un autre libellé), cliquer sur Créer, puis copier immédiatement le code de 16 caractères généré et retirer les espaces entre les blocs. Ce code ne sera généralement plus réaffiché après fermeture de la fenêtre ; il remplace ton mot de passe Google habituel et ne doit pas être partagé.

Créer, tester et enregistrer le compte dans Paperless-ngx : retourner dans Courriel → Comptes de messagerie → Créer un nouveau compte de messagerie, remplir les paramètres ci-dessous, cliquer sur Tester pour vérifier que la connexion réussit, puis cliquer sur Enregistrer.

Créer la règle d'import complet des PDF et vérifierAjouter la règle : sous Règles de courriel, clique sur + Ajouter une règle, remplis les champs selon le mémo ci-dessous, puis clique sur Enregistrer.Vérification : la règle apparaît dans le tableau Règles de courriel avec son Ordre de tri à 1, son Compte sur Paperless-ngx et son État actif.Lancer le traitement : clique sur Traiter les courriels dans le bloc Comptes de messagerie pour lancer la récupération sans attendre la tâche automatique.

Vérification : le compteur Processed Mail de la règle s'incrémente progressivement.   Contrôler l'avancement et le résultat : ouvre Tâches en bas à gauche pour suivre la file d'attente d'OCR (et Journaux en cas d'erreur), puis vérifie dans Gmail et dans Documents que tout se range comme prévu.

Vérification : les fichiers PDF apparaissent dans Documents sans erreur bloquante dans Tâches, les e-mails contenant un PDF passent d'INBOX vers le libellé Import_Initial dans Gmail, et les e-mails sans PDF restent dans INBOX.

Points de vigilance à noter dans ton protocoleOrdre de lecture sur une grosse boîte : sur un historique de plusieurs milliers de messages, IMAP traite généralement les e-mails du plus ancien au plus récent. Si tu veux voir tes PDF récents immédiatement, passe temporairement Âge maximum (jours) à 30, lance Traiter les courriels, puis élargis à nouveau la période.

E-mails utiles sans PDF (ex. suivi de colis HTML) : laisse la règle globale sur les pièces jointes pour éviter d'aspirer des milliers de newsletters et notifications. Pour garder un message précis, utilise Ctrl + P → Enregistrer au format PDF puis dépose-le dans Paperless-ngx. Si tu veux automatiser ce cas plus tard, il faudra une 2e règle sur un libellé dédié (ou un expéditeur précis) en mode .eml sans *.pdf — ce qui requiert généralement l'installation et l'activation de Gotenberg et Apache Tika.   

Après le premier grand import : pense à désactiver cette règle de balayage massif (ou à la remplacer par une règle plus ciblée sur un libellé Gmail dédié) si tu préfères que tes nouveaux e-mails contenant un PDF restent dans INBOX au quotidien.


Récupérer ton Token API Paperless
    Ouvre Paperless dans ton navigateur (http://IP_DE_TON_SERVEUR:8000).
    Clique sur ton nom d'utilisateur en haut à droite → My Profile.
    Dans la section Auth Token, copie la clé affichée (ou clique sur le bouton de régénération si le champ est vide).
    Vérification : Tu as une chaîne alphanumérique d'environ 40 caractères copiée dans ton presse-papiers.

Connecter l'intégration Paperless-ngx à Home Assistant
    Dans Home Assistant, va dans Paramètres → Appareils et services → + Ajouter une intégration.
    Recherche Paperless-ngx (si elle n'apparaît pas nativement dans ta version, installe-la d'abord via HACS).
    Entre l'URL http://IP_DE_TON_SERVEUR:8000 et ton Token API récupéré à l'étape 1.
    Vérification : L'appareil Paperless-ngx apparaît avec des entités du type sensor.paperless_documents_total ou sensor.paperless_documents_inbox.
