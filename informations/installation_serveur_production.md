# Guide d'Installation AirBar Backend - Production

## Installation Serveur Local ou Distant (Windows / Linux)

**Version:** 3.0
**Dernière mise à jour :** 2026-12-21
**Testé sur:** Windows 10/11, Ubuntu 22.04/24.04

---

## Avant de commencer : mode d'emploi pour débuter

Ce guide sert à une **première installation**. Pour un serveur qui fonctionne déjà et contient des données, utilisez plutôt le [guide de mise à jour](mise_a_jour_serveur.md). Faites d'abord un essai sur une machine de test.

1. **Identifiez les deux machines.** Votre *ordinateur local* est celui devant vous. Le *serveur distant* est la machine qui exécutera AirBar. Si le serveur est votre ordinateur, il n'y en a qu'une.
2. **Ouvrez un terminal sur votre ordinateur** : Terminal sur macOS/Linux, ou PowerShell sur Windows. Une commande se copie dans ce terminal, puis s'exécute avec **Entrée**.
3. **Pour un serveur Linux distant**, connectez-vous par SSH. Exemple si l'alias SSH `ubuntuVMMB` est déjà configuré :

   ```bash
   ssh ubuntuVMMB
   ```

   Sinon, remplacez `utilisateur` et `adresse-du-serveur` dans `ssh utilisateur@adresse-du-serveur` par les valeurs fournies pour votre serveur. Acceptez une nouvelle empreinte SSH uniquement après l'avoir vérifiée par un canal fiable. Si un mot de passe est demandé, la saisie ne s'affiche pas : c'est normal.

4. Après connexion, les commandes s'exécutent **sur le serveur** jusqu'à la commande `exit`. Pour une copie *vers votre ordinateur*, ouvrez un second terminal local ou quittez SSH avec `exit`.
5. Un bloc marqué **Linux/Bash** s'exécute sur Linux ; un bloc **Windows/PowerShell** s'exécute dans PowerShell sur le serveur Windows. Ne lancez pas les deux variantes. Dans les exemples, remplacez les noms, chemins et adresses indiqués avant d'appuyer sur Entrée ; ne recopiez pas les chevrons `<...>`.
6. Après chaque commande, attendez le retour de l'invite. En cas d'erreur, arrêtez-vous et cherchez la cause avant de poursuivre. Ne partagez jamais les mots de passe, le contenu de `.env`, les clés ou les sauvegardes.

**Repères Linux :** `~` désigne le dossier personnel de l'utilisateur connecté ; `cd` change de dossier ; `pwd` affiche le dossier actuel ; `ls` liste son contenu. Dans `nano`, **Ctrl+O**, puis **Entrée**, enregistre ; **Ctrl+X** quitte. `sudo` demande les droits administrateur : comprenez la commande avant de l'exécuter.

**Mots utiles :** un *conteneur* exécute un service ; une *image* sert à le construire ; un *volume* conserve des données ; Compose décrit et lance les services ; Caddy fournit HTTPS ; la *CA* est l'autorité qui signe son certificat ; une *migration* modifie le schéma de la base. Un redémarrage ne remplace jamais une sauvegarde.

---

## 📋 Table des matières

1. [Vue d&#39;ensemble](#vue-densemble)
2. [Prérequis](#prérequis)
3. [Installation des outils](#installation-des-outils)
4. [Configuration initiale](#configuration-initiale)
5. [Déploiement](#déploiement)
6. [Vérification et tests](#vérification-et-tests)
7. [Dépannage](#dépannage)
8. [Maintenance](#maintenance)

---

## 🎯 Vue d'ensemble

### Architecture de déploiement

```
┌───────────────────────────────────────────────────────────┐
│  SERVEUR (Windows ou Linux)                               │
│  ┌───────────────────────────────────────────────────┐    │
│  │  Docker Engine                                     │    │
│  │  ┌──────────┐  ┌──────────┐  ┌─────────┐ ┌──────┐ │    │
│  │  │PostgreSQL│  │  Redis   │  │ AirBar  │ │Caddy │ │    │
│  │  │  :5432   │  │  :6379   │  │ Server  │ │ :443 │◄┼────┼── Internet (HTTPS uniquement)
│  │  │          │  │          │  │:8080-82 │ │ TLS  │ │    │
│  │  └──────────┘  └──────────┘  └────▲────┘ └──┬───┘ │    │
│  │                                   └──────────┘     │    │
│  │                            (reverse proxy interne)  │    │
│  └───────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────┘
```

**Avec le Compose Caddy :** l'API est publiée sur le port **443 (HTTPS)**. Caddy termine le TLS avec sa propre CA locale (`tls internal`, aucun nom de domaine requis) et relaie le trafic vers `airbar_server:8080` à l'intérieur du réseau Docker. Le Compose standard ne publie pas les ports API 8080, 8081 et 8082 ; une surcouche de migration peut toutefois publier 8080.

**Attention :** le Compose de ce dépôt publie aussi PostgreSQL (5432) et Redis (6379) sur l'hôte. Ne supposez pas que seul 443 est accessible : vérifiez `docker compose ps` et limitez l'accès à ces services avant une mise en production. Les règles UFW seules peuvent ne pas filtrer les ports publiés par Docker ; vérifiez la configuration réseau et de pare-feu propre à votre installation.

L'application Flutter épingle (certificate pinning) le certificat racine de cette CA locale : elle n'accepte que ce certificat précis, jamais une CA publique quelconque — voir [Déploiement](#déploiement) pour la procédure d'extraction/épinglage.

### Deux types d'installation

| Type              | Scénario                                                | Outils requis                           |
| ----------------- | -------------------------------------------------------- | --------------------------------------- |
| **Local**   | Machine de développement ou serveur physique accessible | Git + Docker + Dart/Flutter (optionnel) |
| **Distant** | Serveur VPS/Cloud accessible via SSH                     | Git + Docker uniquement                 |

### ⚠️ Point critique : Fichiers générés par Serverpod

**Depuis la version 4.0.3 de Serverpod**, les fichiers générés (`lib/src/generated/`) **DOIVENT être versionnés dans Git** pour un déploiement Docker sans Flutter.

**Pourquoi ?** La génération de code nécessite Flutter, mais Docker utilise une image Dart légère (~200MB vs ~2GB avec Flutter). Les fichiers générés sont donc créés en développement puis versionnés.

---

## 🔧 Prérequis

### Serveur Local (Windows ou Linux)

- **OS:** Windows 10/11 64-bit OU Linux (Ubuntu 22.04+, Debian 11+)
- **RAM:** 4 Go minimum, 8 Go recommandé
- **Disque:** 20 Go libres
- **Droits:** Administrateur (Windows) ou sudo (Linux)
- **Internet:** Connexion stable

### Serveur Distant (Linux uniquement)

- **OS:** Ubuntu 22.04+ ou Debian 11+
- **Accès:** SSH avec clés publiques (recommandé) ou mot de passe
- **RAM:** 4 Go minimum, 8 Go recommandé
- **Disque:** 20 Go libres
- **Ports:** 443 (HTTPS, Caddy) ouvert dans le pare-feu — 8080/8081/8082 restent internes au réseau Docker et NE DOIVENT PAS être exposés publiquement

---

## 📦 Installation des outils

### Option A : Windows (Local)

#### 1. Installer Git

1. Télécharger depuis https://git-scm.com/download/win
2. Exécuter l'installateur avec les options par défaut
3. Vérifier l'installation :

```powershell
git --version
# Attendu: git version 2.x.x
```

#### 2. Installer Docker Desktop

1. Télécharger depuis https://www.docker.com/products/docker-desktop/
2. Exécuter l'installateur
3. **Important:** Accepter l'utilisation de WSL2 (Windows Subsystem for Linux)
4. Redémarrer Windows si demandé
5. Lancer Docker Desktop et attendre l'état **"Running"** (icône verte)
6. Vérifier l'installation :

```powershell
docker --version
# Attendu: Docker version 24.x.x

docker compose version
# Attendu: Docker Compose version v2.x.x
```

**⚠️ Si `docker compose` n'est pas reconnu :** Fermez et rouvrez PowerShell après le démarrage de Docker Desktop.

#### 3. (Optionnel) Installer Dart et Flutter

**Nécessaire uniquement si vous modifiez le code serveur localement.**

- Flutter SDK: https://docs.flutter.dev/get-started/install/windows
- Dart est inclus avec Flutter

---

### Option B : Linux (Local ou Distant)

#### 1. Se connecter au serveur

**Serveur local :** Ouvrir un terminal
**Serveur distant :** Se connecter via SSH

```bash
ssh utilisateur@adresse-ip-serveur
```

Remplacez les deux parties de l'adresse avant exécution. Une fois connecté, `pwd` affiche le dossier courant sur le serveur. Les commandes suivantes s'exécutent dans cette session SSH. Cette procédure Docker utilise le dépôt **Ubuntu** : pour Debian ou une autre distribution, suivez la documentation officielle correspondante plutôt que de copier ces commandes.

#### 2. Installer Git

```bash
sudo apt update
sudo apt install -y git
git --version
```

#### 3. Installer Docker Engine + Docker Compose Plugin

```bash
# Installer les dépendances
sudo apt install -y ca-certificates curl gnupg

# Ajouter la clé GPG officielle de Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Ajouter le dépôt Docker
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Installer Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Vérifier l'installation
docker --version
docker compose version
```

#### 4. Configurer les permissions Docker (optionnel mais recommandé)

L'appartenance au groupe `docker` donne un accès équivalent à des droits administrateur sur la machine. Ne l'accordez qu'à un utilisateur de confiance.

```bash
# Ajouter l'utilisateur au groupe docker pour éviter sudo
sudo usermod -aG docker $USER

# Appliquer les changements (déconnexion/reconnexion)
newgrp docker

# Vérifier
docker ps
# Doit fonctionner sans erreur de permission
```

---

## ⚙️ Configuration initiale

### 🌿 Quelle branche utiliser ?

Deux branches de production coexistent actuellement, **non fusionnées entre elles** :

| Branche                | Contenu                                                                                                                                       |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **`prod`**     | Stable actuelle, accès HTTP direct sur le port 8080 (sans Caddy/TLS/pinning)                                                                 |
| **`securite`** | Nouvelle architecture Caddy + TLS (CA locale) + certificate pinning, voir [migration_http_vers_caddy_tls.md](migration_http_vers_caddy_tls.md) |

Dans toutes les commandes ci-dessous, remplacez `<branche>` par `prod` ou `securite` selon celle que vous souhaitez déployer.
Ces noms et leurs fonctionnalités peuvent évoluer : vérifiez la branche approuvée et son Compose avant de choisir. Ne copiez pas littéralement `<branche>` : par exemple, pour la branche `securite`, écrivez `-b securite`.

### 1. Récupérer le code source

#### Windows (PowerShell)

```powershell
# Créer le dossier de travail
cd C:\
mkdir airbar_production
cd airbar_production

# Cloner le dépôt (remplacer <branche> par prod ou securite)
git clone -b <branche> --single-branch https://github.com/rorophil/airbar_backend.git
cd .\airbar_backend\airbar_backend_server

# Vérifier la structure
dir
```

Le clonage crée `airbar_backend` ; n'exécutez pas cette étape par-dessus un dépôt existant. Si la connexion à GitHub ou le clonage échoue, arrêtez-vous avant de continuer. `dir` doit montrer notamment `docker-compose.yaml` et `Dockerfile`.

#### Linux (Bash)

```bash
# Créer le dossier de travail
mkdir -p ~/airbar_production
cd ~/airbar_production

# Cloner le dépôt (remplacer <branche> par prod ou securite)
git clone -b <branche> --single-branch https://github.com/rorophil/airbar_backend.git
cd airbar_backend/airbar_backend_server

# Vérifier la structure
ls -la
```

> **💡 Optimisation :** L'option `--single-branch` télécharge uniquement la branche choisie, ce qui réduit le temps de clonage et l'espace disque utilisé (on évite de télécharger toutes les branches de développement inutiles sur le serveur de production).

**Fichiers attendus :**

- `docker-compose.yaml`
- `Dockerfile`
- `config/production.yaml`
- `config/passwords.yaml`
- `.env.example`

### 2. Vérifier les fichiers générés (CRITIQUE)

```bash
# Les fichiers suivants DOIVENT exister
ls lib/src/generated/endpoints.dart
ls lib/src/generated/protocol.dart
ls lib/src/generated/protocol.yaml
```

**❌ Si ces fichiers n'existent pas :**

```bash
# Vérifier que vous avez bien la dernière version
git pull origin <branche>

# Vérifier le .gitignore à la racine du workspace
cat ../.gitignore | grep generated
```

**La ligne `**/generated/` NE DOIT PAS être présente** dans le `.gitignore` principal (à la racine du workspace, pas celui du serveur).

Si les fichiers générés sont absents et que vous avez Dart/Flutter installés :

```bash
# En développement local seulement
cd ..  # Retour à la racine du workspace
serverpod generate
cd airbar_backend_server
```

### 3. Configurer les secrets de production

#### Étape 3.1 : Examiner `config/passwords.yaml`

```bash
# Afficher les mots de passe de production actuels
cat config/passwords.yaml | grep -A 10 "production:"
```

**Exemple de sortie :**

```yaml
production:
  database: '-g4x7Ke0FV68yDNSi1xDQpirxejC2580'
  serviceSecret: 'k7N45MLCfD2PNbl_IvKc2bYwqn9FM05i'
  emailSecretHashPepper: '9j7p2HCkJevye1Eo8GndwhKSaw7X2SKd'
  jwtHmacSha512PrivateKey: 'QjjCRgRcEwJcjwH2sjbxF9n24TLvIpYL'
  jwtRefreshTokenHashPepper: 'XlrfjPF3mW_lfHT355US_dpcVLxgStfc'
```

#### Étape 3.2 : Créer le fichier `.env`

**⚠️ CRITIQUE :** Les valeurs dans `.env` **DOIVENT** correspondre EXACTEMENT à celles dans `config/passwords.yaml` section `production`.

**Windows (PowerShell) :**

```powershell
# Copier le template
copy .env.example .env

# Éditer avec notepad
notepad .env
```

**Linux (Bash) :**

```bash
# Copier le template
cp .env.example .env

# Éditer avec nano ou vim
nano .env
```

**Contenu du fichier `.env` :**

L'exemple ci-dessous illustre le format : **ne réutilisez jamais ces valeurs de secrets**. Définissez des secrets uniques pour chaque environnement et conservez-les dans un gestionnaire adapté.

```env
# ============================================
# AIRBAR BACKEND - CONFIGURATION PRODUCTION
# ============================================
# ⚠️ ATTENTION : Les valeurs ci-dessous DOIVENT
# correspondre à config/passwords.yaml (section production)

# Mode Serverpod pour CE serveur : "production" pour le vrai serveur,
# "staging" pour un serveur de test grandeur nature (même docker-compose.yaml)
RUNMODE=production
SERVER_ID=prod-001

# Adresse IP PUBLIQUE de ce serveur : utilisée par Caddy pour émettre
# son certificat TLS local (SAN = cette IP). Pas de nom de domaine requis.
PUBLIC_ADDRESS=203.0.113.10

# PostgreSQL - Base de données principale
# Doit correspondre à : passwords.yaml -> production -> database
POSTGRES_PASSWORD=-g4x7Ke0FV68yDNSi1xDQpirxejC2580

# Redis - Cache et sessions
REDIS_PASSWORD=VotreMotDePasseRedisSecurise456!

# Serverpod - Clé partagée entre serveurs
# Doit correspondre à : passwords.yaml -> production -> serviceSecret
SERVERPOD_PASSWORD_SHARED=k7N45MLCfD2PNbl_IvKc2bYwqn9FM05i

# Serverpod - Secret de service (même valeur que SHARED)
SERVERPOD_PASSWORD_SERVICE_SECRET=k7N45MLCfD2PNbl_IvKc2bYwqn9FM05i

# JWT - Pepper pour refresh tokens
# Doit correspondre à : passwords.yaml -> production -> jwtRefreshTokenHashPepper
SERVERPOD_PASSWORD_JWT_REFRESH_PEPPER=XlrfjPF3mW_lfHT355US_dpcVLxgStfc

# JWT - Clé privée HMAC SHA512
# Doit correspondre à : passwords.yaml -> production -> jwtHmacSha512PrivateKey
SERVERPOD_PASSWORD_JWT_HMAC_SHA512_PRIVATE_KEY=QjjCRgRcEwJcjwH2sjbxF9n24TLvIpYL

# Email - Pepper pour hash des secrets email
# Doit correspondre à : passwords.yaml -> production -> emailSecretHashPepper
SERVERPOD_PASSWORD_EMAIL_SECRET_HASH_PEPPER=9j7p2HCkJevye1Eo8GndwhKSaw7X2SKd
```

> **Adresse et certificat Caddy :** `PUBLIC_ADDRESS` doit être le nom DNS ou l'adresse IP que les clients utilisent dans leur URL HTTPS. En cas d'adresse IP dynamique, notamment sur une VM, vérifiez-la après un redémarrage ou un changement de réseau : une ancienne valeur peut provoquer une erreur TLS, même si Caddy fonctionne. L'adresse à renseigner est celle vue par les clients ; derrière un NAT, elle peut différer de l'adresse locale du serveur. Un nom DNS stable peut éviter de modifier l'application à chaque changement d'IP.
>
> Après sauvegarde du `.env`, modifiez uniquement celui de l'environnement concerné, puis recréez Caddy pour lui transmettre la nouvelle variable. Depuis `airbar_backend_server`, avec le même projet Compose, fichier d'environnement et éventuelles surcouches que le déploiement :
>
> ```bash
> docker compose up -d --no-deps caddy
> ```
>
> Adaptez la commande si des options `-f`, `--env-file` ou `-p` sont utilisées ; le serveur doit déjà fonctionner. Vérifiez aussi l'URL configurée dans l'application et les `publicHost` de `config/<mode>.yaml` : la configuration Serverpod étant copiée dans l'image, une modification de ce fichier exige une reconstruction et un redéploiement du serveur. Testez HTTPS avec la CA publique de l'environnement, par exemple `curl --cacert root.crt https://ADRESSE_PUBLIQUE/`, puis testez l'application. Ne désactivez pas la vérification TLS. Conservez les volumes Caddy : le changement d'adresse ne nécessite pas de supprimer ni de régénérer la CA.

#### Étape 3.3 : Sécuriser le fichier `.env`

**Windows :**

```powershell
# Vérifier que le fichier n'est pas versionné
git status .env
# Doit afficher : "Untracked files" ou rien (si dans .gitignore)
```

**Linux :**

```bash
# Restreindre les permissions (lecture seule pour le propriétaire)
chmod 600 .env

# Vérifier
ls -la .env
# Attendu: -rw------- 1 user user ...
```

### 4. Vérifier la configuration Serverpod

Examinez `config/production.yaml` :

```bash
cat config/production.yaml
```

**Points à vérifier :**

```yaml
apiServer:
  port: 8080
  publicHost: 203.0.113.10       # ⚠️ Remplacer par l'IP publique réelle (= PUBLIC_ADDRESS du .env)
  publicPort: 443                # ✅ Port public = celui de Caddy, pas 8080
  publicScheme: https            # ✅ HTTPS géré par Caddy

database:
  host: postgres                 # ✅ Ne pas changer (nom du service Docker)
  port: 5432
  name: airbar_backend
  user: postgres
  requireSsl: false              # ✅ Normal : la connexion postgres<->serveur reste interne au réseau Docker

redis:
  enabled: true
  host: redis                    # ✅ Ne pas changer (nom du service Docker)
  port: 6379
```

**Fichier `Caddyfile` (reverse proxy TLS) :** vérifiez qu'il existe bien à la racine de `airbar_backend_server/` et qu'il utilise la variable `${PUBLIC_ADDRESS}` :

```bash
cat Caddyfile
```

```caddyfile
{
	default_sni {$PUBLIC_ADDRESS}
}

{$PUBLIC_ADDRESS}:443 {
	tls internal
	reverse_proxy airbar_server:8080
}
```

> `default_sni` est indispensable : une connexion par adresse IP (sans nom de domaine) n'envoie pas de SNI TLS, Caddy a donc besoin de cette option pour savoir quel certificat présenter. Sans elle, le handshake TLS échoue avec une erreur `alert internal error` (voir [Dépannage](#dépannage)).

---

## 🚀 Déploiement

### 1. Construire et démarrer les services

**Windows (PowerShell) :**

```powershell
cd C:\airbar_production\airbar_backend\airbar_backend_server

# Build et démarrage en arrière-plan
docker compose -f .\docker-compose.yaml up -d --build

# Suivre les logs en temps réel
docker compose -f .\docker-compose.yaml logs -f
```

**Linux (Bash) :**

```bash
cd ~/airbar_production/airbar_backend/airbar_backend_server

# Build et démarrage en arrière-plan
docker compose -f ./docker-compose.yaml up -d --build

# Suivre les logs en temps réel
docker compose -f ./docker-compose.yaml logs -f
```

**Sortie attendue (après 30-60 secondes) :**

```
✔ Network airbar_backend_server_airbar_network  Created
✔ Volume airbar_backend_server_postgres_data    Created
✔ Volume airbar_backend_server_redis_data       Created
✔ Volume airbar_backend_server_caddy_data        Created
✔ Volume airbar_backend_server_caddy_config      Created
✔ Container airbar_postgres_prod                Healthy
✔ Container airbar_redis_prod                   Healthy
✔ Container airbar_backend_production            Started
✔ Container airbar_caddy_production               Started
```

### 2. Vérifier l'état des services

**Commande :**

```bash
# Windows
docker compose -f .\docker-compose.yaml ps

# Linux
docker compose -f ./docker-compose.yaml ps
```

**État attendu :**

```
NAME                        STATUS              PORTS
airbar_postgres_prod        Up (healthy)        0.0.0.0:5432->5432/tcp
airbar_redis_prod           Up (healthy)        0.0.0.0:6379->6379/tcp
airbar_backend_production  Up                  8080-8082/tcp (internes, non publiés)
airbar_caddy_production     Up                  0.0.0.0:443->443/tcp
```

**✅ Tous les services doivent être "Up"**
**✅ PostgreSQL et Redis doivent être "healthy"**
**✅ `airbar_server` ne doit avoir aucun port publié** dans le Compose standard. Vérifiez aussi l'exposition effective de PostgreSQL et Redis et restreignez-la avant la production.

### 3. Appliquer les migrations de base de données

**⚠️ À exécuter UNIQUEMENT au premier déploiement ou après mise à jour du schéma.** Pour une base existante, suivez plutôt le [guide de mise à jour](mise_a_jour_serveur.md) : sauvegarde, arrêt des écritures et examen des migrations sont indispensables.

**Windows (PowerShell) :**

```powershell
docker compose -f .\docker-compose.yaml run --rm airbar_server --apply-migrations
```

**Linux (Bash) :**

```bash
docker compose -f ./docker-compose.yaml run --rm airbar_server --apply-migrations
```

La commande démarre aussi un serveur temporaire et reste au premier plan. Après son initialisation et la vérification des migrations dans les messages, appuyez sur **Ctrl+C** pour l'arrêter ; ne lancez pas une seconde migration en parallèle. Si une erreur apparaît, arrêtez la procédure et analysez-la.

> **ℹ️ Serverpod 4 :** le `docker-entrypoint.sh` lance déjà `./bin/server` avec `--mode`, `--server-id`, `--logging` et `--role` lus depuis les variables d'environnement du service ; seul `--apply-migrations` est à transmettre. Cette note s'applique à toutes les commandes de migration de ce document.
>
> **Ancienne forme (invalide avec l'image actuelle, conservée pour mémoire) :**
>
> ```bash
> # Linux
> docker compose -f ./docker-compose.yaml run --rm --entrypoint /bin/sh airbar_server \
>   -c "./server --mode=production --server-id=prod-001 --logging=normal --role=monolith --apply-migrations"
>
> # Windows (PowerShell)
> docker compose -f .\docker-compose.yaml run --rm --entrypoint /bin/sh airbar_server `
>   -c "./server --mode=production --server-id=prod-001 --logging=normal --role=monolith --apply-migrations"
> ```
>
> Dans la section « Mise à jour », l'ancienne commande utilisait `./bin/server` au lieu de `./server`.

> **⚠️ Sur une base existante contenant des données :** `--apply-migrations` n'efface pas la base, mais une migration en attente peut contenir des `DROP`/`TRUNCATE`/`DELETE FROM`. Sauvegardez la base et relisez le SQL des migrations en attente avant d'exécuter la commande — procédure détaillée dans [mise_a_jour_serveur.md](mise_a_jour_serveur.md#7-appliquer-les-nouvelles-migrations-si-présentes). Ne jamais utiliser `docker compose down -v` (supprime la base et la CA Caddy).

**Sortie attendue :**

```
SERVERPOD version: 4.0.3
runMode: production
serverId: prod-001
applyMigrations: true
SERVERPOD initialized

Applying migrations...
✓ Migration 20260303162143579 applied successfully
✓ Migration 20260303165531206 applied successfully
[...]
All migrations applied successfully
```

**❌ Si erreur "password authentication failed" :**

Voir section [Dépannage - Problème d&#39;authentification PostgreSQL](#problème-dauthentification-postgresql)

### 4. Redémarrer le serveur

```bash
# Windows
docker compose -f .\docker-compose.yaml restart airbar_server

# Linux
docker compose -f ./docker-compose.yaml restart airbar_server
```

### 5. Sauvegarder la CA locale Caddy et préparer le certificat client

Caddy conserve sa CA dans son volume de données. Elle comprend un certificat **public** (`root.crt`) et une clé **privée** : seule la partie publique peut être distribuée aux clients. Ne copiez jamais la clé privée dans le dépôt, le contexte Docker ou l'application.

1. Une fois Caddy démarré, suivez l'[étape 3 du guide de mise à jour](mise_a_jour_serveur.md#3-sauvegarder-les-fichiers-de-configuration-locaux) pour sauvegarder les volumes Caddy dans un dossier privé hors dépôt, puis sur une autre machine. Vérifiez la sauvegarde. Elle contient la clé privée.
2. Pour récupérer **uniquement le certificat public** sur un serveur Linux, depuis `airbar_backend_server`, copiez les commandes suivantes. Le dossier indiqué doit être hors du dépôt et du contexte Docker :

   ```bash
   umask 077
   mkdir -p "$HOME/airbar-backups/public"
   chmod 700 "$HOME/airbar-backups/public"
   docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt "$HOME/airbar-backups/public/root.crt"
   ls -l "$HOME/airbar-backups/public/root.crt"
   ```

   Réutilisez les mêmes options Compose que pour le déploiement. Pour Windows, créez un dossier privé hors dépôt et adaptez le chemin de destination de `docker compose cp`.
3. Si l'application est construite sur un autre ordinateur, copiez-y le seul `root.crt` par un canal fiable, par exemple `scp`. Vérifiez son empreinte par un canal indépendant avant de lui faire confiance. Le certificat public ne remplace pas la sauvegarde protégée de la clé privée.
4. Suivez la configuration de l'application Flutter pour installer ou épingler **le certificat de son environnement**, puis recompilez et testez l'application. Staging et production doivent avoir des CA distinctes.

Ne supprimez jamais le volume `caddy_data` pour extraire le certificat ; `docker compose down -v` supprimerait la CA et d'autres données.

---

## ✅ Vérification et tests

### 1. Vérifier les logs du serveur

```bash
# Windows
docker compose -f .\docker-compose.yaml logs --tail 100 airbar_server

# Linux
docker compose -f ./docker-compose.yaml logs --tail 100 airbar_server
```

**Logs attendus (succès) :**

```
SERVERPOD version: 4.0.3
runMode: production
serverId: prod-001
SERVERPOD started
API Server listening on port 8080
Insights Server listening on port 8081
Web Server listening on port 8082
```

**❌ Erreurs à surveiller :**

- `password authentication failed` → Voir [Dépannage](#problème-dauthentification-postgresql)
- `No such file or directory: endpoints.dart` → Voir [Dépannage](#fichiers-générés-manquants)
- `relation "users" does not exist` → Examiner l'état et les migrations avant toute application ; voir le [guide de mise à jour](mise_a_jour_serveur.md#7-examiner-puis-appliquer-les-migrations).

### 2. Tester l'API (Health Check)

**Depuis le serveur ou votre ordinateur disposant du certificat public :** remplacez le chemin du certificat et l'adresse par leurs valeurs réelles.

```bash
curl --cacert chemin/vers/root.crt https://adresse-ip-serveur/
```

> ⚠️ Utilisez bien la valeur de `PUBLIC_ADDRESS` (définie dans `.env`), **pas** `curl -k https://localhost/` : Caddy ne présente un certificat (`tls internal`) que pour l'hôte `$PUBLIC_ADDRESS`. L'option `default_sni` du Caddyfile ne s'applique qu'aux connexions **sans SNI** (cas d'une IP littérale) ; `localhost` est un nom d'hôte qui envoie un SNI explicite, non reconnu par Caddy, d'où l'erreur `tlsv1 alert internal error` (voir [Dépannage](#erreur-tls--alert-internal-error--caddy)).

**Depuis un autre poste (si le pare-feu autorise le port 443), avec une copie vérifiée du certificat public :**

```bash
curl --cacert chemin/vers/root.crt https://adresse-ip-serveur/
```

Ne désactivez pas la vérification TLS : si elle échoue, vérifiez l'adresse, le certificat et la CA configurée dans l'application.

Une réponse HTTP confirme la connexion TLS, pas le fonctionnement métier. Testez aussi la connexion et les opérations essentielles depuis l'application.

### 3. Accéder à Serverpod Insights (monitoring)

Le Compose standard ne publie pas le port Insights 8081 sur l'hôte : un tunnel SSH vers `localhost:8081` ne suffit donc pas. Son accès nécessite une configuration spécifique et sécurisée ; ne publiez pas ce port sur Internet pour contourner cette restriction.

### 4. Vérifier les données de base

**Connexion à PostgreSQL :**

```bash
# Windows
docker compose -f .\docker-compose.yaml exec postgres psql -U postgres -d airbar_backend

# Linux
docker compose -f ./docker-compose.yaml exec postgres psql -U postgres -d airbar_backend
```

**Commandes SQL de vérification :**

```sql
-- Lister les tables
\dt

-- Vérifier les utilisateurs
SELECT * FROM serverpod_user_info;

-- Quitter
\q
```

---

## 🔧 Dépannage

### Erreur TLS « alert internal error » (Caddy)

**Symptôme :**

```
curl: (35) TLS connect error: error:0A000438:SSL routines::tlsv1 alert internal error
```

même en se connectant depuis le serveur lui-même, avec un certificat Caddy parfaitement valide.

**Cause :** une connexion par adresse IP littérale (sans nom de domaine) n'envoie **aucune SNI** dans le ClientHello TLS (RFC 6066). Caddy a besoin de la SNI — ou de l'adresse locale de la connexion — pour choisir quel certificat présenter. Derrière le NAT de Docker, l'adresse locale vue par le conteneur n'est jamais l'IP publique de l'hôte, donc ce mécanisme de repli échoue aussi.

**Solution :** ajouter l'option globale `default_sni` dans le `Caddyfile` :

```caddyfile
{
	default_sni {$PUBLIC_ADDRESS}
}

{$PUBLIC_ADDRESS}:443 {
	tls internal
	reverse_proxy airbar_server:8080
}
```

Puis redémarrer uniquement Caddy (pas besoin de rebuild, le fichier est monté en volume) :

```bash
docker compose restart caddy
curl --cacert chemin/vers/root.crt https://adresse-ip-serveur/
```

> ⚠️ Remplacez le chemin du certificat et l'adresse par leurs valeurs réelles. Testez avec l'adresse configurée dans `PUBLIC_ADDRESS`, pas avec `localhost` si le certificat est émis pour une autre adresse.

### Problème d'authentification PostgreSQL

**Symptôme :**

```
ERROR: password authentication failed for user "postgres"
```

**Cause :** Le mot de passe dans `.env` ne correspond pas au mot de passe configuré dans PostgreSQL.

**Marche à suivre :** ne supprimez pas le volume PostgreSQL : il contient la base. Vérifiez d'abord le mode (`production` ou `staging`), le projet Compose et les noms des conteneurs avec `docker compose ps`. Comparez les secrets dans les fichiers appropriés **en privé**, sans les copier dans un message ni dans une commande enregistrée dans l'historique.

Modifier `.env` ne change pas le mot de passe déjà enregistré dans une base existante. Si les valeurs ne correspondent pas, faites une sauvegarde vérifiée et demandez l'aide d'un administrateur pour coordonner la modification du mot de passe PostgreSQL et la recréation des services concernés. `docker compose restart` ne recharge pas les nouvelles variables d'environnement.

### Fichiers générés manquants

**Symptôme :**

```
Error when reading 'lib/src/generated/endpoints.dart': No such file or directory
```

**Cause :** Les fichiers générés par Serverpod ne sont pas présents dans le code source.

**Solution :**

1. **Vérifier le .gitignore du workspace** (à la racine, pas dans airbar_backend_server)

```bash
cd ~/airbar_production/airbar_backend  # Linux
cd C:\airbar_production\airbar_backend  # Windows

cat .gitignore | grep generated
```

**La ligne `**/generated/` NE DOIT PAS être présente.** Si elle existe, la supprimer :

```bash
# Éditer .gitignore et retirer la ligne **/generated/
nano .gitignore  # Linux
notepad .gitignore  # Windows
```

2. **Régénérer et versionner les fichiers (en développement local uniquement)**

```bash
# Nécessite Dart + Flutter installés
serverpod generate

# Vérifier que les fichiers sont créés
ls airbar_backend_server/lib/src/generated/

# Ajouter au Git
git add airbar_backend_server/lib/src/generated/
git commit -m "chore: add generated files for production deployment"
git push origin <branche>
```

3. **Sur le serveur distant, récupérer les fichiers**

```bash
git pull origin <branche>
docker compose up -d --build
```

### Le serveur redémarre en boucle

**Diagnostic :**

```bash
docker compose logs --tail 200 airbar_server
```

**Causes possibles :**

1. **Erreur de migration** → Vérifier les logs, corriger le schéma
2. **Problème de connexion BDD** → Vérifier PostgreSQL/Redis
3. **Configuration incorrecte** → Vérifier `production.yaml`
4. **Mémoire insuffisante** → Augmenter la RAM du serveur

### Docker Compose non reconnu (Windows)

**Symptôme :**

```
'docker' is not recognized as an internal or external command
```

**Solution :**

1. Vérifier que Docker Desktop est **démarré** (icône verte dans la barre des tâches)
2. Fermer et rouvrir PowerShell
3. Redémarrer Windows si nécessaire

### Permission denied (Linux)

**Symptôme :**

```
permission denied while trying to connect to the Docker daemon socket
```

**Solution :**

```bash
# Ajouter l'utilisateur au groupe docker
sudo usermod -aG docker $USER

# Appliquer les changements
newgrp docker

# Ou se déconnecter/reconnecter
exit
ssh utilisateur@serveur
```

---

## 🔄 Maintenance

### Arrêter les services

```bash
# Windows
docker compose -f .\docker-compose.yaml down

# Linux
docker compose -f ./docker-compose.yaml down
```

### Redémarrer les services

```bash
# Windows
docker compose -f .\docker-compose.yaml restart

# Linux
docker compose -f ./docker-compose.yaml restart
```

### Mettre à jour le code

Suivez les étapes du [guide de mise à jour](mise_a_jour_serveur.md), dans l'ordre : état initial, sauvegardes vérifiées, récupération du code, examen des migrations, déploiement puis tests. Une mise à jour ne doit pas démarrer la nouvelle version avant que les migrations nécessaires aient été examinées.

### Sauvegarder la base de données

Suivez l'[étape 2 du guide de mise à jour](mise_a_jour_serveur.md#2-sauvegarder-la-base-de-données-obligatoire), y compris la copie hors serveur et le test de restauration. Ne placez pas de dump dans le dépôt ou le contexte de build.

### Restaurer une sauvegarde

Une restauration peut écraser les données récentes. Arrêtez les écritures et testez d'abord la sauvegarde sur une base vide et isolée ; suivez les précautions de l'[étape 9 du guide de mise à jour](mise_a_jour_serveur.md#9-en-cas-de-problème--revenir-en-arrière). Ne lancez pas `pg_restore -c` directement sur la base de production sans plan de restauration validé.

### Sauvegarder/vérifier la CA Caddy

La CA locale est persistée dans le volume `caddy_data`. Vérifiez régulièrement la sauvegarde externe selon l'[étape 3 du guide de mise à jour](mise_a_jour_serveur.md#3-sauvegarder-les-fichiers-de-configuration-locaux). Depuis le dossier serveur, cette commande affiche l'empreinte du certificat public utilisé par Caddy, sans afficher la clé :

```bash
docker compose exec caddy sha256sum /data/caddy/pki/authorities/local/root.crt
```

Comparez-la à l'empreinte du certificat public sauvegardé (`sha256sum chemin/vers/root.crt` sur Linux, `shasum -a 256 chemin/vers/root.crt` sur macOS ou `Get-FileHash -Algorithm SHA256 chemin\vers\root.crt` sur Windows). Des empreintes différentes doivent être examinées avant de modifier les clients. La comparaison du certificat ne remplace pas un test de restauration de la sauvegarde du volume.

### Voir les logs en temps réel

```bash
# Tous les services
docker compose logs -f

# Serveur uniquement
docker compose logs -f airbar_server

# PostgreSQL uniquement
docker compose logs -f postgres
```

### Nettoyer les ressources Docker

Ne lancez pas de nettoyage global sans avoir identifié chaque ressource et vérifié les sauvegardes. Les commandes de nettoyage Docker peuvent supprimer des images ou des volumes nécessaires, y compris à d'autres projets sur le serveur. En particulier, ne lancez pas `docker compose down -v` : cette option supprime les volumes du projet.

---

## 🔐 Sécurité - Checklist Production

### ⚠️ AVANT LA MISE EN PRODUCTION RÉELLE

- [ ] **Changer TOUS les mots de passe** dans `config/passwords.yaml` ET `.env`
- [ ] **Utiliser des mots de passe de 32+ caractères** générés aléatoirement
- [ ] **Configurer un pare-feu** (UFW sur Linux, Windows Firewall) — seul le port 443 doit être ouvert publiquement
- [X] **TLS géré automatiquement par Caddy** (`tls internal` + `default_sni`, pas de nom de domaine requis)
- [ ] **Sauvegarder la CA Caddy** (`root.crt`/`root.key`) hors du serveur et hors de tout dépôt Git, avec `chmod 600` sur la clé
- [ ] **Épingler le certificat de production** dans `airbar/assets/certs/production_root_ca.pem` et vérifier que l'app refuse bien une CA différente (test négatif de pinning)
- [ ] **Configurer les sauvegardes automatiques** (cron job quotidien)
- [ ] **Restreindre l'accès SSH** (clés uniquement, désactiver mot de passe)
- [ ] **Configurer la surveillance** (monitoring, alertes)
- [ ] **Documenter les mots de passe** dans un gestionnaire sécurisé (1Password, Bitwarden)

### Générer des mots de passe forts

**Linux/macOS :**

```bash
# Générer un mot de passe de 32 caractères
openssl rand -base64 32
```

**Windows (PowerShell) :**

```powershell
# Générer un mot de passe de 32 caractères
-join ((48..57) + (65..90) + (97..122) | Get-Random -Count 32 | ForEach-Object {[char]$_})
```

### Configuration pare-feu (Linux)

```bash
# Installer UFW
sudo apt install -y ufw

# Configurer les règles
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 443/tcp   # HTTPS (Caddy) - seul port à exposer publiquement
# Les ports 8080/8081/8082 sont internes au réseau Docker, ne pas les ouvrir

# Activer
sudo ufw enable
sudo ufw status
```

---

## 📞 Support et ressources

- **Documentation Serverpod :** https://docs.serverpod.dev
- **Docker Documentation :** https://docs.docker.com
- **Repository GitHub :** https://github.com/rorophil/airbar_backend
- **Issues :** https://github.com/rorophil/airbar_backend/issues

---

## 📝 Changelog

### Mise à jour du 2026-12-21

- Explications pour débutants, vérifications de l'adresse Caddy et procédures de sauvegarde et de maintenance sécurisées.

### Version 3.4 (2026-10-20)

- 🔧 Commande de migration adaptée à Serverpod 4 (`docker compose run --rm airbar_server --apply-migrations`, l'entrypoint fournit déjà les options) et avertissement sur la préservation des données (sauvegarde + relecture des migrations en attente)

### Version 3.3 (2026-10-20)

- 📝 Précision sur l'exécution de `scp` depuis le poste local, le nom d'hôte qui peut résoudre vers `127.0.1.1` et la correction des droits de lecture des fichiers extraits

### Version 3.2 (2026-10-20)

- 📝 Ajout d'exemples de sauvegarde et de vérification de la CA avec le serveur de production `docker-ce-ubuntu-airbarserver`

### Version 3.1 (2026-10-16)

- 🐛 Correction : l'extraction/sauvegarde de la CA Caddy (étape 5) et sa vérification périodique (section Maintenance) supposaient à tort un serveur local — un `cp` exécuté sur un serveur distant ne sort pas réellement la CA de ce serveur. Ajout de la procédure `scp`/`ssh` dédiée au cas « Serveur distant (SSH) », à exécuter depuis le poste local
- 🔎 Ajout d'une vérification de présence (`ls -la root.crt root.key`) juste après l'extraction

### Version 3.0 (2026-10-12)

- ✅ Ajout de Caddy comme reverse proxy TLS (`tls internal`, sans nom de domaine)
- ✅ Seul le port 443 est désormais exposé publiquement (8080-8082 internes)
- ✅ Variables `.env` `RUNMODE` et `PUBLIC_ADDRESS` (un même docker-compose.yaml pour staging et production)
- ✅ Procédure d'extraction, de sauvegarde et d'épinglage (certificate pinning) de la CA locale
- ✅ Nouvelle entrée de dépannage pour l'erreur TLS `alert internal error` (nécessité de `default_sni`)
- ✅ Accès à Serverpod Insights désormais via tunnel SSH (plus exposé publiquement)

### Version 2.0 (2026-08-16)

- ✅ Ajout de la procédure complète Windows et Linux
- ✅ Documentation du problème des fichiers générés
- ✅ Correction de l'erreur d'authentification PostgreSQL
- ✅ Ajout de la section sécurité complète
- ✅ Procédures de dépannage étendues

### Version 1.0 (2026-08-10)

- 🎉 Version initiale

---

**© 2026 AirBar Backend - Guide d'installation**
