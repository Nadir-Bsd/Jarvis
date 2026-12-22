# Protocole d'installation : MCP Paperless-ngx & Gmail (IMAP) sur Home Assistant

Ce guide décrit étape par étape comment déployer les serveurs MCP **Paperless** (`paperless-mcp`) et **Gmail** (`imap-mcp`), les sécuriser, les relier à **Home Assistant** et configurer **Ollama (Jarvis)** pour préparer des brouillons Gmail avec des pièces jointes PDF issues de Paperless-ngx, à la voix ou au clavier.

> **Rappel d'architecture :** Paperless-ngx ne possède pas de serveur MCP natif. On utilise donc deux conteneurs dédiés partageant un volume Docker (`mcp_outbox`) :
> 1. `paperless-mcp` (port `5000`) interroge l'API REST de Paperless-ngx et exporte les PDF dans `/home/mcp/outbox`.
> 2. `imap-mcp` (port `8081`) lit `/home/mcp/outbox` en lecture seule, recherche les contacts dans Gmail et crée uniquement des **brouillons** (aucun envoi automatique).
> 3. **Home Assistant** (en mode `host`) se connecte aux deux serveurs via l'intégration officielle **Model Context Protocol Client** et expose leurs outils à **Ollama**.

---

## 1. Prérequis et informations à rassembler

Avant de commencer, prépare ces trois éléments :
1. **IP locale du serveur :** ex. `192.168.1.94` (et Paperless-ngx accessible sur `http://192.168.1.94:8000`).
2. **Jeton API Paperless-ngx (40 caractères) :** dans Paperless → clique sur ton profil (`ben`) en haut à droite → **Mon profil** → **Jeton d'authentification API**.
3. **Mot de passe d'application Gmail (16 caractères) :** sur [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) (la validation en 2 étapes doit être active), crée un mot de passe dédié (ex. `MCP-HomeAssistant`).

---

## 2. Préparation du dossier et sécurisation des secrets

Crée le dossier de ta stack MCP (ex. `~/mcp-stack`) :

```bash
mkdir -p ~/mcp-stack
cd ~/mcp-stack
```

### 2.1. Créer le fichier `.gitignore` (indispensable si tu utilises Git/GitHub)

Pour ne jamais exposer tes clés ou mots de passe sur GitHub :

```bash
cat << 'EOF' > .gitignore
.env
config.env
EOF
```

### 2.2. Créer le fichier `.env` (pour Paperless MCP)

```bash
cat << 'EOF' > .env
PAPERLESS_URL=http://192.168.1.94:8000
PAPERLESS_TOKEN=TON_JETON_API_PAPERLESS_40_CARACTERES
EOF
```

### 2.3. Créer le fichier `config.env` (pour IMAP MCP / Gmail)

> **Attention :** `IMAP_HOST` doit impérativement être `imap.gmail.com` (et jamais ton adresse e-mail).

```bash
cat << 'EOF' > config.env
IMAP_HOST=imap.gmail.com
IMAP_PORT=993
MAIL_USER=ton.adresse@gmail.com
MAIL_PASSWORD=ton_mot_de_passe_d_application_16_caracteres
MAIL_ADDRESS=ton.adresse@gmail.com
ATTACHMENT_DIR=/home/mcp/outbox
DRAFT_UNREAD=true
EOF
```

---

## 3. Patcher et construire `imap-mcp`

Par défaut, `create_draft` dans `imap-mcp` rejette les appels si Ollama envoie `to` ou `attachments` sous forme de chaîne de texte simple au lieu d'une liste JSON (`Input should be a valid list`). Le script suivant rend `imap-mcp` tolérant aux deux formats et nettoie automatiquement le préfixe `/home/mcp/outbox/` si le modèle l'ajoute par erreur.

### 3.1. Créer `patch_server.py`

```bash
cat << 'EOF' > patch_server.py
from pathlib import Path

p = Path("server.py")
s = p.read_text()

replacements = [
    ("to: list[str] | None = None, cc: list[str] | None = None,",
     "to: list[str] | str | None = None, cc: list[str] | str | None = None,"),
    ("bcc: list[str] | None = None",
     "bcc: list[str] | str | None = None"),
    ("attachments: list[str] | None = None,",
     "attachments: list[str] | str | None = None,"),
]
for old, new in replacements:
    assert old in s, f"Introuvable dans server.py : {old}"
    s = s.replace(old, new, 1)

marker = '"""Store a draft in the account\'s drafts folder. Does NOT send.'
start = s.index(marker)
close_doc = s.index('"""', start + 3)
insert_pos = s.index('\n', close_doc) + 1

normalize = (
    '        if isinstance(to, str): to = [to.strip()] if to.strip() else None\n'
    '        if isinstance(cc, str): cc = [cc.strip()] if cc.strip() else None\n'
    '        if isinstance(bcc, str): bcc = [bcc.strip()] if bcc.strip() else None\n'
    '        if isinstance(attachments, str): attachments = [attachments.strip()] if attachments.strip() else None\n'
    '        if attachments: attachments = [a.removeprefix("/home/mcp/outbox/").lstrip("/") for a in attachments]\n'
)

s = s[:insert_pos] + normalize + s[insert_pos:]
p.write_text(s)
print("server.py patché avec succès")
EOF
```

### 3.2. Créer `Dockerfile.imap`

Assure-toi que ton `Dockerfile.imap` applique `patch_server.py` juste avant `CMD` et lance `mcp-proxy` sur `0.0.0.0:8081` avec `--allow-origin *` :

```dockerfile
# ... (étapes d'installation de imap-mcp et mcp-proxy) ...

COPY patch_server.py /tmp/patch_server.py
RUN python /tmp/patch_server.py && rm /tmp/patch_server.py

CMD ["mcp-proxy", "--host", "0.0.0.0", "--port", "8081", "--allow-origin", "*", "--", "python", "server.py", "--config", "/config.env"]
```

---

## 4. Créer le `docker-compose.yml` de la stack MCP

Ce fichier n'expose aucun secret en clair : il lit les variables depuis `.env` et monte `config.env` en lecture seule.

```yaml
services:
  paperless-mcp:
    image: ghcr.io/barryw/paperlessmcp:latest
    container_name: paperless-mcp
    restart: unless-stopped
    ports:
      - "5000:5000"
    environment:
      - PAPERLESS_URL=${PAPERLESS_URL}
      - PAPERLESS_TOKEN=${PAPERLESS_TOKEN}
      - PAPERLESS_OUTBOX_DIR=/home/mcp/outbox
    volumes:
      - mcp_outbox:/home/mcp/outbox

  imap-mcp:
    build:
      context: .
      dockerfile: Dockerfile.imap
    container_name: imap-mcp
    restart: unless-stopped
    ports:
      - "8081:8081"
    volumes:
      - ./config.env:/config.env:ro
      - mcp_outbox:/home/mcp/outbox:ro

volumes:
  mcp_outbox:
```

---

## 5. Démarrer et vérifier les conteneurs

### 5.1. Lancer la stack

```bash
cd ~/mcp-stack
docker compose up -d --build
```

### 5.2. Vérifier `imap-mcp`

```bash
# 1. Vérifier que le patch est appliqué
docker exec imap-mcp grep -n -A 7 "async def create_draft" server.py

# 2. Tester la connexion IMAP à Gmail (doit afficher OK sans ERROR)
docker compose exec imap-mcp python server.py --config /config.env --check

# 3. Tester les routes HTTP locales (doit renvoyer HTTP/1.1 200 OK sur /sse)
curl -i --max-time 3 http://127.0.0.1:8081/sse
```

### 5.3. Vérifier `paperless-mcp` et le pare-feu (UFW)

```bash
# Vérifier que PAPERLESS_URL est bien résolu (jamais "ip_de_paperless")
docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' paperless-mcp | grep PAPERLESS_URL

# Si UFW est actif et bloque l'accès des conteneurs au port 8000 de Paperless :
sudo ufw allow from 172.16.0.0/12 to any port 8000 proto tcp
```

---

## 6. Connecter les MCP dans Home Assistant

1. Va dans **Paramètres → Appareils et services → Ajouter une intégration**.
2. Recherche et sélectionne **Model Context Protocol Client** *(ne pas confondre avec MCP Server)*.
3. Ajoute les deux serveurs (comme Home Assistant tourne en mode hôte sur la même machine, `127.0.0.1` évite tout blocage pare-feu) :
   * **Serveur Paperless :** `http://127.0.0.1:5000/mcp`
   * **Serveur Gmail (IMAP) :** `http://127.0.0.1:8081/sse` *(ou `http://127.0.0.1:8081/mcp` selon la version de `mcp-proxy`)*

> **Astuce :** Après toute modification ou reconstruction d'un conteneur MCP, retourne dans **Model Context Protocol Client**, clique sur **`⋮` → Recharger** sur l'entrée concernée pour rafraîchir le schéma des outils.

---

## 7. Configurer Ollama (Jarvis) dans Home Assistant

1. Va dans **Paramètres → Appareils et services → Ollama**, puis clique sur l'engrenage (**Configurer**) de ton agent de conversation.
2. Dans **Outils d'IA**, coche tes **deux serveurs MCP** (Paperless et IMAP) tout en gardant **Contrôle des appareils** coché.
3. Règle **Taille de la fenêtre de contexte (Context window)** sur **`16384`** minimum (ou **`32768`** si ta RAM/VRAM le permet).
4. Colle les **Instructions système** suivantes (adapte ton adresse e-mail par défaut si besoin) :

```text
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
- Une adresse e-mail valide doit TOUJOURS contenir un "@" (ex. nom@gmail.com). Si la demande contient une adresse mal transcrite sans "@" (ex. "jeremie.pelice.com"), cherche plutôt le prénom ou le nom dans les mails existants, et sinon utilise bensadi.nadir42400@gmail.com par défaut.
- Ne demande JAMAIS à l'utilisateur d'épeler une adresse e-mail.

ÉTAPE 2 - RÉCUPÉRER ET EXPORTER LES DOCUMENTS PAPERLESS (uniquement si un PDF, une facture, une attestation ou un document est mentionné, même sans prononcer le mot "Paperless") :
- Tu DOIS OBLIGATOIREMENT appeler paperless_documents_search en premier avec des mots-clés simples (ex. "Exemple 1", sans préfixe "nom:") et TOUJOURS page_size: 5.
- N'affirme JAMAIS qu'un document est introuvable et ne demande JAMAIS son ID à l'utilisateur avant d'avoir exécuté paperless_documents_search.
- Une fois l'ID numérique obtenu (ex. 1), tu DOIS OBLIGATOIREMENT appeler paperless_documents_export_to_outbox pour chaque document à joindre.
- INTERDIT d'utiliser original_file_name directement dans create_draft sans avoir d'abord exécuté paperless_documents_export_to_outbox : tant que cet outil n'est pas appelé, le fichier n'existe pas sur le disque.

ÉTAPE 3 - CRÉER LE BROUILLON AVEC create_draft :
- Le champ "to" doit TOUJOURS être une liste JSON, même pour une seule adresse (ex. ["bensadi.nadir42400@gmail.com"]), JAMAIS une simple chaîne de texte.
- Si un PDF est demandé, n'appelle JAMAIS create_draft avant d'avoir obtenu une réponse réussie de paperless_documents_export_to_outbox.
- Rédige un objet clair et un texte administratif poli.
- Dans attachments, passe UNIQUEMENT le nom de fichier relatif exact retourné par paperless_documents_export_to_outbox (ex. ["2026-12-19 exemple-1_1.pdf"]), JAMAIS le chemin complet "/home/mcp/outbox/...".
- Si aucun document n'est demandé, n'ajoute pas de pièce jointe.

ÉTAPE 4 - CONFIRMATION VOCALE :
- Si un outil renvoie une erreur (isError: true), NE DIS JAMAIS que le brouillon a été créé : annonce simplement en une phrase courte que la création a échoué.
- Si tout a réussi, confirme en une seule phrase courte et orale (sans Markdown) le sujet du brouillon, le destinataire retenu et les PDF joints éventuels.
```

5. Clique sur **Valider**.

---

## 8. Protocole de test (en 3 paliers)

Ouvre **Assist** dans Home Assistant et teste dans cet ordre :

1. **Test 1 — Brouillon simple sans PDF :**
   > *« Crée un brouillon de mail avec l'objet Test Home Assistant et écris simplement bonjour. »*
   * **Vérification :** le brouillon apparaît dans **Gmail → Brouillons**.
2. **Test 2 — Export Paperless isolé :**
   > *« Appelle paperless_documents_export_to_outbox pour le document ID 1. »*
   * **Vérification :** `docker exec imap-mcp ls -la /home/mcp/outbox` affiche bien le fichier exporté (ex. `2026-12-19 exemple-1_1.pdf`).
3. **Test 3 — Chaîne complète (recherche → export → brouillon PDF) :**
   > *« Prépare un brouillon de mail avec l'objet Test PDF, écris bonjour et joins le document exemple-1 de Paperless. »*
   * **Vérification :** dans **Paramètres → Assistants vocaux → `⋮` → Déboguer**, tu vois l'enchaînement `paperless_documents_search` → `paperless_documents_export_to_outbox` → `create_draft` sans `isError: true`, et le PDF est lisible dans le brouillon sur ton téléphone.

---

## 9. Fiche de dépannage rapide

| Symptôme | Cause probable | Solution |
|---|---|---|
| `Échec de la connexion` dans Home Assistant | Pare-feu sur l'IP réseau ou `config.env` non rechargé | Utiliser `127.0.0.1`, vérifier `docker logs --tail 50 imap-mcp` et faire `docker compose up -d --force-recreate imap-mcp`. |
| `Connection to ...@gmail.com:993 failed` | `IMAP_HOST` contient l'adresse mail au lieu du serveur | Mettre `IMAP_HOST=imap.gmail.com` dans le bon `config.env` (`docker inspect` pour vérifier le chemin monté) et recréer le conteneur. |
| `Resource temporarily unavailable (ip_de_paperless:8000)` | Variable `PAPERLESS_URL` non remplacée dans `.env` / `docker-compose.yml` | Mettre `http://192.168.1.94:8000` dans le bon dossier actif puis `docker compose up -d --force-recreate paperless-mcp`. |
| `Attachment '...' not found or not readable` | Ollama a sauté l'export ou passé `original_file_name` au lieu du nom exporté | Vérifier `ls -la /home/mcp/outbox`, vérifier que `paperless_documents_export_to_outbox` est bien appelé et que `page_size: 5` est dans le prompt. |
| `Input should be a valid list` sur `to` | Modèle Ollama envoie un texte simple au lieu d'une liste | Appliquer `patch_server.py` dans `Dockerfile.imap`, reconstruire `imap-mcp` et recharger l'entrée IMAP dans Home Assistant. |
| **Fuite de secrets sur GitHub** | `docker-compose.yml` ou `config.env` poussé en public | 1. Régénérer `PAPERLESS_TOKEN` (Profil Paperless).<br>2. Régénérer `PAPERLESS_SECRET_KEY` (`python3 -c "import secrets; print(secrets.token_urlsafe(64))"`).<br>3. Révoquer/recréer le mot de passe d'app Gmail si `config.env` a fuité.<br>4. Passer le dépôt en Privé et utiliser `.env` + `.gitignore`. |


# Protocole d'installation : MCP Paperless-ngx & Gmail (IMAP) sur Home Assistant

Ce guide décrit étape par étape comment déployer les serveurs MCP **Paperless** (`paperless-mcp`) et **Gmail** (`imap-mcp`), les sécuriser, les relier à **Home Assistant** et configurer **Ollama (Jarvis)** pour préparer des brouillons Gmail avec des pièces jointes PDF issues de Paperless-ngx, à la voix ou au clavier.

> **Rappel d'architecture :** Paperless-ngx ne possède pas de serveur MCP natif. On utilise donc deux conteneurs dédiés partageant un volume Docker (`mcp_outbox`) :
> 1. `paperless-mcp` (port `5000`) interroge l'API REST de Paperless-ngx et exporte les PDF dans `/home/mcp/outbox`.
> 2. `imap-mcp` (port `8081`) lit `/home/mcp/outbox` en lecture seule, recherche les contacts dans Gmail et crée uniquement des **brouillons** (aucun envoi automatique).
> 3. **Home Assistant** (en mode `host`) se connecte aux deux serveurs via l'intégration officielle **Model Context Protocol Client** et expose leurs outils à **Ollama**.

---

## 1. Prérequis et informations à rassembler

Avant de commencer, prépare ces trois éléments :
1. **IP locale du serveur :** ex. `192.168.1.94` (et Paperless-ngx accessible sur `http://192.168.1.94:8000`).
2. **Jeton API Paperless-ngx (40 caractères) :** dans Paperless → clique sur ton profil (`ben`) en haut à droite → **Mon profil** → **Jeton d'authentification API**.
3. **Mot de passe d'application Gmail (16 caractères) :** sur [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) (la validation en 2 étapes doit être active), crée un mot de passe dédié (ex. `MCP-HomeAssistant`).

---

## 2. Préparation du dossier et sécurisation des secrets

Crée le dossier de ta stack MCP (ex. `~/mcp-stack`) :

```bash
mkdir -p ~/mcp-stack
cd ~/mcp-stack
```

### 2.1. Créer le fichier `.gitignore` (indispensable si tu utilises Git/GitHub)

Pour ne jamais exposer tes clés ou mots de passe sur GitHub :

```bash
cat << 'EOF' > .gitignore
.env
config.env
EOF
```

### 2.2. Créer le fichier `.env` (pour Paperless MCP)

```bash
cat << 'EOF' > .env
PAPERLESS_URL=http://192.168.1.94:8000
PAPERLESS_TOKEN=TON_JETON_API_PAPERLESS_40_CARACTERES
EOF
```

### 2.3. Créer le fichier `config.env` (pour IMAP MCP / Gmail)

> **Attention :** `IMAP_HOST` doit impérativement être `imap.gmail.com` (et jamais ton adresse e-mail).

```bash
cat << 'EOF' > config.env
IMAP_HOST=imap.gmail.com
IMAP_PORT=993
MAIL_USER=ton.adresse@gmail.com
MAIL_PASSWORD=ton_mot_de_passe_d_application_16_caracteres
MAIL_ADDRESS=ton.adresse@gmail.com
ATTACHMENT_DIR=/home/mcp/outbox
DRAFT_UNREAD=true
EOF
```

---

## 3. Patcher et construire `imap-mcp`

Par défaut, `create_draft` dans `imap-mcp` rejette les appels si Ollama envoie `to` ou `attachments` sous forme de chaîne de texte simple au lieu d'une liste JSON (`Input should be a valid list`). Le script suivant rend `imap-mcp` tolérant aux deux formats et nettoie automatiquement le préfixe `/home/mcp/outbox/` si le modèle l'ajoute par erreur.

### 3.1. Créer `patch_server.py`

```bash
cat << 'EOF' > patch_server.py
from pathlib import Path

p = Path("server.py")
s = p.read_text()

replacements = [
    ("to: list[str] | None = None, cc: list[str] | None = None,",
     "to: list[str] | str | None = None, cc: list[str] | str | None = None,"),
    ("bcc: list[str] | None = None",
     "bcc: list[str] | str | None = None"),
    ("attachments: list[str] | None = None,",
     "attachments: list[str] | str | None = None,"),
]
for old, new in replacements:
    assert old in s, f"Introuvable dans server.py : {old}"
    s = s.replace(old, new, 1)

marker = '"""Store a draft in the account\'s drafts folder. Does NOT send.'
start = s.index(marker)
close_doc = s.index('"""', start + 3)
insert_pos = s.index('\n', close_doc) + 1

normalize = (
    '        if isinstance(to, str): to = [to.strip()] if to.strip() else None\n'
    '        if isinstance(cc, str): cc = [cc.strip()] if cc.strip() else None\n'
    '        if isinstance(bcc, str): bcc = [bcc.strip()] if bcc.strip() else None\n'
    '        if isinstance(attachments, str): attachments = [attachments.strip()] if attachments.strip() else None\n'
    '        if attachments: attachments = [a.removeprefix("/home/mcp/outbox/").lstrip("/") for a in attachments]\n'
)

s = s[:insert_pos] + normalize + s[insert_pos:]
p.write_text(s)
print("server.py patché avec succès")
EOF
```

### 3.2. Créer `Dockerfile.imap`

Assure-toi que ton `Dockerfile.imap` applique `patch_server.py` juste avant `CMD` et lance `mcp-proxy` sur `0.0.0.0:8081` avec `--allow-origin *` :

```dockerfile
# ... (étapes d'installation de imap-mcp et mcp-proxy) ...

COPY patch_server.py /tmp/patch_server.py
RUN python /tmp/patch_server.py && rm /tmp/patch_server.py

CMD ["mcp-proxy", "--host", "0.0.0.0", "--port", "8081", "--allow-origin", "*", "--", "python", "server.py", "--config", "/config.env"]
```

---

## 4. Créer le `docker-compose.yml` de la stack MCP

Ce fichier n'expose aucun secret en clair : il lit les variables depuis `.env` et monte `config.env` en lecture seule.

```yaml
services:
  paperless-mcp:
    image: ghcr.io/barryw/paperlessmcp:latest
    container_name: paperless-mcp
    restart: unless-stopped
    ports:
      - "5000:5000"
    environment:
      - PAPERLESS_URL=${PAPERLESS_URL}
      - PAPERLESS_TOKEN=${PAPERLESS_TOKEN}
      - PAPERLESS_OUTBOX_DIR=/home/mcp/outbox
    volumes:
      - mcp_outbox:/home/mcp/outbox

  imap-mcp:
    build:
      context: .
      dockerfile: Dockerfile.imap
    container_name: imap-mcp
    restart: unless-stopped
    ports:
      - "8081:8081"
    volumes:
      - ./config.env:/config.env:ro
      - mcp_outbox:/home/mcp/outbox:ro

volumes:
  mcp_outbox:
```

---

## 5. Démarrer et vérifier les conteneurs

### 5.1. Lancer la stack

```bash
cd ~/mcp-stack
docker compose up -d --build
```

### 5.2. Vérifier `imap-mcp`

```bash
# 1. Vérifier que le patch est appliqué
docker exec imap-mcp grep -n -A 7 "async def create_draft" server.py

# 2. Tester la connexion IMAP à Gmail (doit afficher OK sans ERROR)
docker compose exec imap-mcp python server.py --config /config.env --check

# 3. Tester les routes HTTP locales (doit renvoyer HTTP/1.1 200 OK sur /sse)
curl -i --max-time 3 http://127.0.0.1:8081/sse
```

### 5.3. Vérifier `paperless-mcp` et le pare-feu (UFW)

```bash
# Vérifier que PAPERLESS_URL est bien résolu (jamais "ip_de_paperless")
docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' paperless-mcp | grep PAPERLESS_URL

# Si UFW est actif et bloque l'accès des conteneurs au port 8000 de Paperless :
sudo ufw allow from 172.16.0.0/12 to any port 8000 proto tcp
```

---

## 6. Connecter les MCP dans Home Assistant

1. Va dans **Paramètres → Appareils et services → Ajouter une intégration**.
2. Recherche et sélectionne **Model Context Protocol Client** *(ne pas confondre avec MCP Server)*.
3. Ajoute les deux serveurs (comme Home Assistant tourne en mode hôte sur la même machine, `127.0.0.1` évite tout blocage pare-feu) :
   * **Serveur Paperless :** `http://127.0.0.1:5000/mcp`
   * **Serveur Gmail (IMAP) :** `http://127.0.0.1:8081/sse` *(ou `http://127.0.0.1:8081/mcp` selon la version de `mcp-proxy`)*

> **Astuce :** Après toute modification ou reconstruction d'un conteneur MCP, retourne dans **Model Context Protocol Client**, clique sur **`⋮` → Recharger** sur l'entrée concernée pour rafraîchir le schéma des outils.

---

## 7. Configurer Ollama (Jarvis) dans Home Assistant

1. Va dans **Paramètres → Appareils et services → Ollama**, puis clique sur l'engrenage (**Configurer**) de ton agent de conversation.
2. Dans **Outils d'IA**, coche tes **deux serveurs MCP** (Paperless et IMAP) tout en gardant **Contrôle des appareils** coché.
3. Règle **Taille de la fenêtre de contexte (Context window)** sur **`16384`** minimum (ou **`32768`** si ta RAM/VRAM le permet).
4. Colle les **Instructions système** suivantes (adapte ton adresse e-mail par défaut si besoin) :

```text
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
- Une adresse e-mail valide doit TOUJOURS contenir un "@" (ex. nom@gmail.com). Si la demande contient une adresse mal transcrite sans "@" (ex. "jeremie.pelice.com"), cherche plutôt le prénom ou le nom dans les mails existants, et sinon utilise bensadi.nadir42400@gmail.com par défaut.
- Ne demande JAMAIS à l'utilisateur d'épeler une adresse e-mail.

ÉTAPE 2 - RÉCUPÉRER ET EXPORTER LES DOCUMENTS PAPERLESS (uniquement si un PDF, une facture, une attestation ou un document est mentionné, même sans prononcer le mot "Paperless") :
- Tu DOIS OBLIGATOIREMENT appeler paperless_documents_search en premier avec des mots-clés simples (ex. "Exemple 1", sans préfixe "nom:") et TOUJOURS page_size: 5.
- N'affirme JAMAIS qu'un document est introuvable et ne demande JAMAIS son ID à l'utilisateur avant d'avoir exécuté paperless_documents_search.
- Une fois l'ID numérique obtenu (ex. 1), tu DOIS OBLIGATOIREMENT appeler paperless_documents_export_to_outbox pour chaque document à joindre.
- INTERDIT d'utiliser original_file_name directement dans create_draft sans avoir d'abord exécuté paperless_documents_export_to_outbox : tant que cet outil n'est pas appelé, le fichier n'existe pas sur le disque.

ÉTAPE 3 - CRÉER LE BROUILLON AVEC create_draft :
- Le champ "to" doit TOUJOURS être une liste JSON, même pour une seule adresse (ex. ["bensadi.nadir42400@gmail.com"]), JAMAIS une simple chaîne de texte.
- Si un PDF est demandé, n'appelle JAMAIS create_draft avant d'avoir obtenu une réponse réussie de paperless_documents_export_to_outbox.
- Rédige un objet clair et un texte administratif poli.
- Dans attachments, passe UNIQUEMENT le nom de fichier relatif exact retourné par paperless_documents_export_to_outbox (ex. ["2026-12-19 exemple-1_1.pdf"]), JAMAIS le chemin complet "/home/mcp/outbox/...".
- Si aucun document n'est demandé, n'ajoute pas de pièce jointe.

ÉTAPE 4 - CONFIRMATION VOCALE :
- Si un outil renvoie une erreur (isError: true), NE DIS JAMAIS que le brouillon a été créé : annonce simplement en une phrase courte que la création a échoué.
- Si tout a réussi, confirme en une seule phrase courte et orale (sans Markdown) le sujet du brouillon, le destinataire retenu et les PDF joints éventuels.
```

5. Clique sur **Valider**.

---

## 8. Protocole de test (en 3 paliers)

Ouvre **Assist** dans Home Assistant et teste dans cet ordre :

1. **Test 1 — Brouillon simple sans PDF :**
   > *« Crée un brouillon de mail avec l'objet Test Home Assistant et écris simplement bonjour. »*
   * **Vérification :** le brouillon apparaît dans **Gmail → Brouillons**.
2. **Test 2 — Export Paperless isolé :**
   > *« Appelle paperless_documents_export_to_outbox pour le document ID 1. »*
   * **Vérification :** `docker exec imap-mcp ls -la /home/mcp/outbox` affiche bien le fichier exporté (ex. `2026-12-19 exemple-1_1.pdf`).
3. **Test 3 — Chaîne complète (recherche → export → brouillon PDF) :**
   > *« Prépare un brouillon de mail avec l'objet Test PDF, écris bonjour et joins le document exemple-1 de Paperless. »*
   * **Vérification :** dans **Paramètres → Assistants vocaux → `⋮` → Déboguer**, tu vois l'enchaînement `paperless_documents_search` → `paperless_documents_export_to_outbox` → `create_draft` sans `isError: true`, et le PDF est lisible dans le brouillon sur ton téléphone.

---

## 9. Fiche de dépannage rapide

| Symptôme | Cause probable | Solution |
|---|---|---|
| `Échec de la connexion` dans Home Assistant | Pare-feu sur l'IP réseau ou `config.env` non rechargé | Utiliser `127.0.0.1`, vérifier `docker logs --tail 50 imap-mcp` et faire `docker compose up -d --force-recreate imap-mcp`. |
| `Connection to ...@gmail.com:993 failed` | `IMAP_HOST` contient l'adresse mail au lieu du serveur | Mettre `IMAP_HOST=imap.gmail.com` dans le bon `config.env` (`docker inspect` pour vérifier le chemin monté) et recréer le conteneur. |
| `Resource temporarily unavailable (ip_de_paperless:8000)` | Variable `PAPERLESS_URL` non remplacée dans `.env` / `docker-compose.yml` | Mettre `http://192.168.1.94:8000` dans le bon dossier actif puis `docker compose up -d --force-recreate paperless-mcp`. |
| `Attachment '...' not found or not readable` | Ollama a sauté l'export ou passé `original_file_name` au lieu du nom exporté | Vérifier `ls -la /home/mcp/outbox`, vérifier que `paperless_documents_export_to_outbox` est bien appelé et que `page_size: 5` est dans le prompt. |
| `Input should be a valid list` sur `to` | Modèle Ollama envoie un texte simple au lieu d'une liste | Appliquer `patch_server.py` dans `Dockerfile.imap`, reconstruire `imap-mcp` et recharger l'entrée IMAP dans Home Assistant. |
| **Fuite de secrets sur GitHub** | `docker-compose.yml` ou `config.env` poussé en public | 1. Régénérer `PAPERLESS_TOKEN` (Profil Paperless).<br>2. Régénérer `PAPERLESS_SECRET_KEY` (`python3 -c "import secrets; print(secrets.token_urlsafe(64))"`).<br>3. Révoquer/recréer le mot de passe d'app Gmail si `config.env` a fuité.<br>4. Passer le dépôt en Privé et utiliser `.env` + `.gitignore`. |
