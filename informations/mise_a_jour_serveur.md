# Guide de mise à jour du serveur AirBar (upgrade depuis GitHub)

**Objectif :** Récupérer une nouvelle version du code depuis GitHub et préparer son déploiement avec sauvegarde et plan de retour arrière. Une migration ou une restauration peut entraîner une perte de données : tester la procédure avant la production.

**Prérequis :** La stack tourne déjà via Docker Compose (voir `installation_serveur_production.md`).

**Retour d'expérience :** [mise à jour de la VM UbuntuTest du 2 décembre 2026](synthese_mise_a_jour_ubuntu_test_2026-12-02.md).

---

## 1. Vérifier l'état actuel avant upgrade

### Windows (PowerShell)

Depuis `C:\airbar_production\airbar_backend\airbar_backend_server` :

```powershell
docker compose ps
git status
git log -1 --oneline
```

### Linux (Bash)

Depuis `~/airbar_production/airbar_backend/airbar_backend_server` :

```bash
docker compose ps
git status
git log -1 --oneline
```

**📝 Notez le commit actuel** : il servira de point de retour si l'upgrade échoue.
Notez aussi la branche, le mode réellement utilisé (`RUNMODE`), le projet et les volumes Compose, ainsi que l'adresse publique et les fichiers Compose supplémentaires éventuels. Ne vous fiez pas uniquement au nom des conteneurs ou du dossier.

## 2. Sauvegarder la base de données (obligatoire)

⚠️ **Ne jamais upgrader sans backup préalable.**

### Windows (PowerShell)

Créez le dossier `backups` dans le dossier personnel de l'utilisateur, hors du dépôt :

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\backups" | Out-Null
```

Vérifiez que ses droits d'accès sont limités à l'utilisateur autorisé, puis effectuez le dump :

```powershell
docker exec airbar_postgres_prod pg_dump -U postgres -d airbar_backend -F c -f /tmp/airbar_backup.dump
docker cp airbar_postgres_prod:/tmp/airbar_backup.dump "$HOME\backups\airbar_backup_$(Get-Date -Format 'yyyyMMdd_HHmmss').dump"
```

### Linux (Bash)

Créez `~/backups` dans le dossier personnel de l'utilisateur, hors du dépôt :

```bash
umask 077
mkdir -p ~/backups
```

Si le dossier existait déjà, vérifiez que ses droits d'accès sont adaptés. Effectuez le dump et copiez-le dans ce dossier :

```bash
docker exec airbar_postgres_prod pg_dump -U postgres -d airbar_backend -F c -f /tmp/airbar_backup.dump
docker cp airbar_postgres_prod:/tmp/airbar_backup.dump ~/backups/airbar_backup_$(date +%Y%m%d_%H%M%S).dump
```

Adaptez le nom du conteneur, l'utilisateur et la base à votre installation. Vérifiez le fichier obtenu avec `pg_restore --list` sur une machine disposant de cet outil, puis testez régulièrement une restauration sur une base isolée. Le dossier personnel reste sur le même serveur : conservez aussi une copie sécurisée **hors du serveur** ; le dump peut contenir des données sensibles.

## 3. Sauvegarder les fichiers de configuration locaux

Sauvegardez la configuration effective, qu'elle soit suivie par Git ou non :

- `.env`
- `config/production.yaml` ou `config/staging.yaml`, selon le mode et les personnalisations
- fichiers Compose supplémentaires, `Caddyfile`, certificats et autres fichiers locaux nécessaires
- volumes et configuration Caddy : la clé privée de la CA doit rester confidentielle

Placez ces copies **hors du dépôt**, avec des droits d'accès restreints et une copie sécurisée hors serveur. Une copie `.backup` dans le dépôt peut elle aussi être incluse dans un stash. Le contexte de build Docker peut aussi inclure des fichiers du dépôt : ne laissez pas de sauvegardes ni de clés privées dans ce contexte. Ne publiez ni secrets, ni clé privée, ni dumps.

## 4. Récupérer la nouvelle version du code

### Windows (PowerShell)

```powershell
cd C:\airbar_production\airbar_backend
git fetch origin
git status
```

Vérifiez les changements locaux (`git status`, puis `git diff` si nécessaire). Attention : les différences et l'historique peuvent afficher des secrets. Si l'arbre de travail est propre et que la branche courante est `prod` :

```powershell
git pull --ff-only origin prod
```

### Linux (Bash)

```bash
cd ~/airbar_production/airbar_backend
git fetch origin
git status
```

Même précaution : si l'arbre de travail est propre et que la branche courante est `prod` :

```bash
git pull --ff-only origin prod
```

---

### 4bis. Si la nouvelle version est sur une autre branche que `prod`

> **Cas testé le 2 décembre 2026 :** `securite` contient l'architecture Caddy + TLS + certificate pinning et a été déployée sur la VM de test. Vérifiez son statut réel et choisissez la branche approuvée avant toute production (voir [migration_http_vers_caddy_tls.md](migration_http_vers_caddy_tls.md)).

Si le code à déployer se trouve sur une branche différente (ex: `securite`, `release/1.2`, `hotfix-xyz`), n'utilisez pas `git pull origin prod`. Procédez ainsi :

#### Windows (PowerShell)

```powershell
cd C:\airbar_production\airbar_backend
git fetch origin
git branch -r
```

#### Linux (Bash)

```bash
cd ~/airbar_production/airbar_backend
git fetch origin
git branch -r
```

`git branch -r` liste les références distantes déjà récupérées. Si un clone limité à une branche ne montre pas `origin/securite`, vérifiez que la branche existe, puis ajoutez-la aux branches suivies :

```bash
git ls-remote --heads origin securite
git remote set-branches --add origin securite
git fetch origin
git branch -r
```

N'exécutez les trois dernières commandes que si la première affiche bien la branche. Pour une autre branche, remplacez `securite` par son nom réel.

Si des fichiers locaux empêchent le changement de branche et doivent être conservés sans commit, sauvegardez-les d'abord hors du dépôt, puis :

```bash
git status --short
git stash push --include-untracked -m "Configuration avant changement de branche"
git stash list
```

Le stash englobe tous les changements suivis et fichiers non suivis du dépôt, y compris les sauvegardes qui s'y trouvent ; il ne comprend pas les fichiers ignorés comme `.env` s'il est ignoré. Il reste local, mais peut contenir des secrets en clair dans les données Git : protégez-le, ne le considérez pas comme une sauvegarde externe et ne l'appliquez pas aveuglément sur la nouvelle branche.

Première bascule vers la branche distante :

```bash
git switch --track origin/securite
```

Si la branche locale existe déjà, utilisez plutôt `git switch securite`. Vérifiez ensuite :

```bash
git status
git log -1 --oneline
git pull --ff-only origin securite
```

Inspectez le stash avec `git stash show --stat --include-untracked 'stash@{0}'`. Pour récupérer les fichiers, comparez d'abord leur contenu avec la nouvelle configuration ; `git stash apply 'stash@{0}'` peut produire des conflits et ne supprime pas le stash. N'exécutez pas cette commande sans avoir vérifié ses effets.

## 5. Comparer les fichiers sensibles

Après le pull, vérifiez si `docker-compose.yaml`, `Dockerfile` ou `config/production.yaml` ont changé (nouvelles variables d'environnement, nouveaux secrets requis, etc.) :

**Windows et Linux :**

```bash
git log -p -3 -- airbar_backend_server/docker-compose.yaml
git log -p -3 -- airbar_backend_server/config/production.yaml
```

Si de nouvelles variables `SERVERPOD_PASSWORD_*` ont été ajoutées, complétez votre `.env`.
Vérifiez aussi `RUNMODE`, `SERVER_ID`, `PUBLIC_ADDRESS`, le fichier `config/<mode>.yaml`, les chemins de volumes et les ports publiés. `docker compose config --services` affiche les services sans révéler les secrets ; la sortie complète de `docker compose config` peut en contenir. Une modification de `config/<mode>.yaml` doit être faite avant le build, car le Dockerfile la copie dans l'image.

## 6. Reconstruire l'image sans démarrer la nouvelle version

### Windows (PowerShell)

```powershell
cd .\airbar_backend_server
docker compose build airbar_server
```

### Linux (Bash)

```bash
cd airbar_backend_server
docker compose build airbar_server
```

Si vous migrez une installation HTTP vers Caddy, consultez d'abord le [guide de migration](migration_http_vers_caddy_tls.md) : le déploiement du Compose standard peut fermer l'accès HTTP et nécessite des clients compatibles TLS.

## 7. Examiner puis appliquer les migrations

Vérifiez d'abord si de nouvelles migrations sont arrivées :

**Windows et Linux :**

```bash
docker exec airbar_postgres_prod psql -U postgres -d airbar_backend -c 'SELECT module, version FROM serverpod_migrations ORDER BY id;'
```

Depuis `airbar_backend_server`, comparez la version du module `airbar_backend` à l'ordre de `migrations/migration_registry.txt`. Examinez **avant application** chaque `migration.sql` en attente, ainsi que les migrations éventuelles des modules Serverpod. Un `git log` ne détermine pas l'état de la base.

Par exemple, pour une migration effectivement en attente :

```bash
grep -niE 'DROP |TRUNCATE|DELETE FROM' migrations/20261119135038381/migration.sql
```

Remplacez cet identifiant par la migration à examiner. Ce filtre n'est qu'une aide : relisez **tout le SQL**, y compris les modifications potentiellement destructives non détectées. Les chevrons comme `<dossier-en-attente>` ne sont pas un chemin à copier dans le shell.

Après vérification de la sauvegarde et pendant une fenêtre de maintenance, arrêtez les applications et autres processus qui écrivent dans la base. Si des migrations sont nécessaires, exécutez **une seule fois**, en utilisant le même projet Compose, le même fichier d'environnement et les mêmes overlays que le déploiement :

```bash
docker compose stop airbar_server
docker compose run --rm airbar_server --apply-migrations
```

Cette commande lance aussi un serveur temporaire et reste au premier plan : vérifiez les lignes `Applied database migrations`, puis arrêtez-le avec **Ctrl+C** après initialisation. Contrôlez les versions en base avec la requête ci-dessus. L'entrypoint transmet le mode et l'identifiant configurés : assurez-vous qu'ils correspondent bien à l'environnement visé. Si la commande échoue, n'activez pas la nouvelle application avant diagnostic et, si nécessaire, restauration.

Puis démarrez la nouvelle version :

```bash
docker compose up -d airbar_server caddy
docker compose ps
```

Adaptez les services si l'installation n'utilise pas Caddy. Même sans migration, déployez uniquement après avoir validé configuration et compatibilité.

Ne jamais exécuter `docker compose down -v` : l'option `-v` supprime les volumes `postgres_data` (base) et `caddy_data` (CA locale Caddy).

## 8. Vérifier que tout fonctionne

### Logs du serveur

**Windows :**

```powershell
docker compose logs --tail 100 airbar_server
```

**Linux :**

```bash
docker compose logs --tail 100 airbar_server
```

**✅ Attendu :**

- Pas d'erreur `relation ... does not exist`
- Pas de boucle de restart
- Le serveur annonce le `runMode` prévu (`production` ou `staging`)

### Test rapide de l'API

Pour Caddy et sa CA locale, depuis une machine ayant accès au certificat racine public `root.crt`, remplacez `ADRESSE_PUBLIQUE` par le nom ou l'IP correspondant au certificat et à `PUBLIC_ADDRESS` :

```bash
curl --cacert root.crt "https://ADRESSE_PUBLIQUE/"
```

Une réponse HTTP prouve la connexion TLS, pas le bon fonctionnement métier : testez aussi la connexion et les opérations essentielles depuis l'application avec le certificat épinglé. Si l'installation utilise encore HTTP, adaptez le test au port réellement publié.

### Vérifier la présence de la CA locale (si architecture Caddy/TLS en place)

Vérifiez que le volume Caddy attendu et une sauvegarde sécurisée de la CA sont disponibles. La présence ou l'absence de copies locales `root.crt` et `root.key` ne prouve pas l'état du volume. La clé privée ne doit jamais être distribuée avec l'application ; reportez-vous au [guide de migration](migration_http_vers_caddy_tls.md) pour la sauvegarde de la CA.

## 9. En cas de problème : revenir en arrière

### Revenir au code précédent

Arrêtez les accès en écriture et vérifiez la compatibilité du schéma actuel avec l'ancien code. Si des migrations ont déjà été appliquées, revenir au seul commit précédent ne les annule pas et peut rendre l'application inutilisable.

Après sauvegarde des changements locaux, récupérez le commit noté à l'étape 1 et restaurez les fichiers de configuration compatibles. Prévoyez, si nécessaire, la restauration de la base décrite ci-dessous **avant** de reconstruire et redémarrer l'ancien serveur. Le retour à un commit précis avec `git switch --detach` laisse Git en état « HEAD détachée » ; repassez ensuite sur la branche prévue après validation.

### Restaurer la base si nécessaire

Arrêtez tous les accès en écriture et conservez l'état actuel avant toute intervention. Une restauration écrase potentiellement des données créées depuis le dump : validez la perte acceptable. Testez d'abord le dump et sa restauration sur une **base vide isolée** avec la version de PostgreSQL, les extensions et les droits appropriés. Planifiez ensuite la restauration de production et le retour au code et à la configuration compatibles ; vérifiez les erreurs de `pg_restore` et les données restaurées avant de redémarrer. `pg_restore --clean` sur une base existante ne garantit pas une remise à zéro complète.

---

## 10. Checklist upgrade

- [ ] Commit actuel noté (étape 1)
- [ ] Backup base de données effectué (étape 2)
- [ ] `.env` sauvegardé (étape 3)
- [ ] Branche vérifiée et modifications locales sauvegardées hors dépôt (étape 4)
- [ ] Fichiers sensibles (`docker-compose.yaml`, `production.yaml`) vérifiés (étape 5)
- [ ] Image reconstruite sans lancement prématuré (étape 6)
- [ ] Migrations examinées avant application, puis versions vérifiées (étape 7)
- [ ] Logs vérifiés (pas de crash) (étape 8)
- [ ] API testée et fonctionnelle (étape 8)
- [ ] Volume et sauvegarde sécurisée de la CA vérifiés si Caddy/TLS (étape 8)
- [ ] Plan de rollback identifié (commit + backup) au cas où (étape 9)

---

**📝 Maintenu par :** Philippe Robert ([@rorophil](https://github.com/rorophil))
**📅 Dernière mise à jour :** 2026-12-02
