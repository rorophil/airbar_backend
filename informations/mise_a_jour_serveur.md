# Guide de mise à jour du serveur AirBar (upgrade depuis GitHub)

**Objectif :** Récupérer une nouvelle version du code depuis GitHub et préparer son déploiement avec sauvegarde et plan de retour arrière. Une migration ou une restauration peut entraîner une perte de données : tester la procédure avant la production.

**Prérequis :** La stack tourne déjà via Docker Compose (voir `installation_serveur_production.md`).

**Retour d'expérience :** [mise à jour de la VM UbuntuTest du 2 décembre 2026](synthese_mise_a_jour_ubuntu_test_2026-12-02.md).

---

## Comment suivre ce guide sans expérience Linux

1. **Avant de commencer**, prévoyez une interruption de service, avertissez les utilisateurs et assurez-vous d'avoir accès à la machine et à une sauvegarde testée. Une *migration* modifie la structure de la base et peut être irréversible ; un retour au code précédent ne l'annule pas.
2. **Ouvrez un terminal** sur votre ordinateur : Terminal sur macOS/Linux ou PowerShell sur Windows. Pour un serveur Linux distant, connectez-vous par SSH. Exemple si l'alias est configuré :

   ```bash
   ssh ubuntuVMMB
   ```

   Sinon, remplacez l'alias par `utilisateur@adresse-du-serveur`. Vérifiez l'empreinte SSH par un canal fiable avant d'accepter une première connexion. Un mot de passe éventuellement demandé ne s'affiche pas pendant la saisie.
3. Après connexion, les commandes s'exécutent **sur le serveur**, pas sur votre ordinateur. La commande `exit` ferme la connexion SSH ; pour copier une sauvegarde hors serveur, utilisez un autre terminal sur votre ordinateur ou quittez d'abord SSH.
4. Choisissez les commandes **Linux/Bash** si le serveur est Linux et **Windows/PowerShell** si le serveur est Windows. Copiez un bloc à la fois, appuyez sur **Entrée** et attendez la fin avant de poursuivre. Remplacez les valeurs signalées (`NOM_CONTENEUR_CADDY`, chemins, adresses) avant exécution. Ne copiez pas les chevrons `<...>`.
5. Si une commande échoue, **arrêtez-vous** : ne lancez pas la suivante en supposant qu'elle a réussi. Ne partagez jamais les secrets, les sauvegardes ou la sortie complète de `.env`.

**Repères :** `~` est le dossier personnel de l'utilisateur connecté ; `cd` change de dossier ; `pwd` indique où vous êtes ; `ls` liste les fichiers. Sous Linux, dans `nano`, **Ctrl+O** puis **Entrée** enregistre, et **Ctrl+X** quitte. `sudo` demande les droits administrateur : ne l'utilisez qu'en comprenant son effet.

**Vocabulaire :** Git suit les versions du code ; un *commit* identifie une version ; Compose lance les *conteneurs* ; un *volume* conserve des données ; Caddy fournit HTTPS ; la *CA* signe le certificat ; un *dump* est une sauvegarde de base. Les noms affichés dans les exemples ne conviennent pas nécessairement à votre installation.

---

## 1. Vérifier l'état actuel avant upgrade

### Windows (PowerShell)

Depuis `C:\airbar_production\airbar_backend\airbar_backend_server` :

```powershell
cd C:\airbar_production\airbar_backend\airbar_backend_server
docker compose ps
git status
git branch --show-current
git log -1 --oneline
```

### Linux (Bash)

Depuis `~/airbar_production/airbar_backend/airbar_backend_server` :

```bash
cd ~/airbar_production/airbar_backend/airbar_backend_server
pwd
docker compose ps
git status
git branch --show-current
git log -1 --oneline
```

Adaptez le chemin si l'installation se trouve ailleurs. `docker compose ps` liste les services ; `git status` signale les fichiers modifiés ; `git branch --show-current` affiche la branche ; `git log -1 --oneline` donne l'identifiant et le titre du dernier commit. Si l'une des commandes échoue ou si vous ne comprenez pas une modification locale, arrêtez-vous avant de récupérer du code.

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
$stamp = Get-Date -Format 'yyyyMMdd_HHmmss'
$remoteDump = "/tmp/airbar_backup_$stamp.dump"
$localDump = "$HOME\backups\airbar_backup_$stamp.dump"
docker exec airbar_postgres_prod pg_dump -U postgres -d airbar_backend -F c -f $remoteDump
if ($LASTEXITCODE -ne 0) { throw 'Échec du dump : ne poursuivez pas.' }
docker exec airbar_postgres_prod pg_restore --list $remoteDump | Out-Null
if ($LASTEXITCODE -ne 0) { throw 'Dump illisible : ne poursuivez pas.' }
docker cp "airbar_postgres_prod:$remoteDump" $localDump
if ($LASTEXITCODE -ne 0) { throw 'Échec de la copie : ne poursuivez pas.' }
Write-Host "Sauvegarde sur le serveur : $localDump"
```

### Linux (Bash)

Créez `~/backups` dans le dossier personnel de l'utilisateur, hors du dépôt :

```bash
umask 077
mkdir -p ~/backups
```

Si le dossier existait déjà, vérifiez que ses droits d'accès sont adaptés. Effectuez le dump et copiez-le dans ce dossier :

```bash
(
  set -eu
  umask 077
  stamp=$(date +%Y%m%d_%H%M%S)
  remote_dump="/tmp/airbar_backup_$stamp.dump"
  local_dump="$HOME/backups/airbar_backup_$stamp.dump"
  docker exec airbar_postgres_prod pg_dump -U postgres -d airbar_backend -F c -f "$remote_dump"
  docker exec airbar_postgres_prod pg_restore --list "$remote_dump" >/dev/null
  docker cp "airbar_postgres_prod:$remote_dump" "$local_dump"
  chmod 600 "$local_dump"
  printf 'Sauvegarde sur le serveur : %s\n' "$local_dump"
)
```

Adaptez le nom du conteneur, l'utilisateur et la base à votre installation. Ces commandes vérifient la lisibilité du dump dans le conteneur avant la copie ; vérifiez aussi la copie obtenue avec `pg_restore --list` sur une machine disposant de cet outil, puis testez une restauration sur une base isolée. Le fichier temporaire reste dans le conteneur : il contient des données sensibles et doit être géré selon votre politique de conservation. Le dossier personnel reste sur le même serveur : conservez aussi une copie sécurisée **hors du serveur** ; le dump peut contenir des données sensibles.

## 3. Sauvegarder les fichiers de configuration locaux

Sauvegardez la configuration effective, qu'elle soit suivie par Git ou non :

- `.env`
- `config/production.yaml` ou `config/staging.yaml`, selon le mode et les personnalisations
- fichiers Compose supplémentaires, `Caddyfile`, certificats et autres fichiers locaux nécessaires
- volumes et configuration Caddy : la clé privée de la CA doit rester confidentielle

Placez ces copies **hors du dépôt et du contexte de build Docker**, avec des droits d'accès restreints et une copie sécurisée hors serveur. Ne publiez ni secrets, ni clé privée, ni dumps. Une copie `.backup` dans le dépôt peut elle aussi être incluse dans un stash.

### 3.1. Sauvegarder sur le serveur distant

#### Serveur Linux

Connectez-vous au serveur, par exemple `ssh ubuntuVMMB`, puis placez-vous dans le dossier du serveur :

```bash
cd ~/airbar_production/airbar_backend/airbar_backend_server
pwd
```

Adaptez ce chemin et les fichiers ci-dessous à l'installation réelle. Vérifiez que `~/airbar-backups` est hors du dépôt **et de tout contexte de build**.

La commande suivante crée un dossier privé et copie `.env`, tout le dossier `config`, les fichiers Compose présents, le `Caddyfile`, le `Dockerfile` et les éventuelles copies locales de la CA. Elle s'arrête si `.env` ou `config` est absent :

```bash
(
  set -eu
  umask 077
  mkdir -p "$HOME/airbar-backups"
  chmod 700 "$HOME/airbar-backups"
  backup=$(mktemp -d "$HOME/airbar-backups/config-$(date +%Y%m%d-%H%M%S)-XXXXXX")
  mkdir "$backup/files"
  cp -a .env config "$backup/files/"
  for file in docker-compose*.yaml docker-compose*.yml compose*.yaml compose*.yml Caddyfile Dockerfile root.crt root.key _backup_pre_caddy; do
    if [ -e "$file" ]; then
      cp -a "$file" "$backup/files/"
    fi
  done
  chmod -R u=rwX,go= "$backup"
  printf 'Sauvegarde : %s\n' "$backup"
)
```

Copiez aussi dans ce dossier tout autre fichier nécessaire : fichier d'environnement fourni avec `--env-file`, surcouche Compose située ailleurs, certificat ou configuration personnalisée. Si les fichiers utilisent des liens symboliques, vérifiez que leurs cibles seront disponibles lors de la restauration et sauvegardez-les séparément si nécessaire. Vérifiez les fichiers copiés sans afficher leurs secrets.

Si l'installation n'utilise pas Caddy, passez directement à la création de l'archive ci-dessous. Sinon, repérez le nom réel du conteneur et ses montages, sans afficher ses variables d'environnement :

```bash
docker ps --format '{{.Names}}'
docker inspect --format '{{range .Mounts}}{{println .Type .Name .Destination}}{{end}}' NOM_CONTENEUR_CADDY
```

La première commande affiche les noms, par exemple `airbar_caddy_staging`. Dans la seconde, remplacez `NOM_CONTENEUR_CADDY` par le nom affiché. Les lignes de sortie indiquent le type, le nom du volume et le chemin dans le conteneur. Notez le nom pour la suite.

Pour obtenir une sauvegarde cohérente, prévoyez une interruption de l'accès HTTPS, puis arrêtez Caddy **sur le serveur**, depuis le dossier du projet :

```bash
docker compose stop caddy
```

Cette commande n'efface pas ses volumes. Utilisez les mêmes options `-f`, `--env-file` et `-p` que votre déploiement si nécessaire. Les clients ne pourront plus se connecter pendant l'arrêt.

Remplacez les deux valeurs ci-dessous par le chemin affiché précédemment et le nom du conteneur. Si Caddy utilise bien les montages `/data` et `/config`, sauvegardez-les dans le même dossier :

```bash
(
  set -eu
  umask 077
  backup="$HOME/airbar-backups/config-REMPLACER"
  caddy="NOM_CONTENEUR_CADDY"
  test -d "$backup/files"
  docker cp "$caddy:/data" - > "$backup/caddy-data.tar"
  docker cp "$caddy:/config" - > "$backup/caddy-config.tar"
  chmod 600 "$backup/caddy-data.tar" "$backup/caddy-config.tar"
  tar -tf "$backup/caddy-data.tar" >/dev/null
  tar -tf "$backup/caddy-config.tar" >/dev/null
)
```

La clé privée de la CA peut se trouver dans `caddy-data.tar` : protégez l'ensemble de la sauvegarde. `docker cp` fonctionne sur un conteneur arrêté. Si les montages diffèrent, adaptez la procédure ; si Caddy n'est pas utilisé, ignorez cette étape.

Après la copie, redémarrez Caddy **même si la sauvegarde a échoué**, puis vérifiez son état ; gardez les mêmes options Compose :

```bash
docker compose start caddy
docker compose ps
```

Le service doit apparaître `Up`. En cas d'erreur de copie ou de redémarrage, arrêtez-vous et corrigez le problème avant de poursuivre ; ne considérez pas la sauvegarde comme complète.

Créez ensuite une archive privée pour le transfert, en utilisant le même chemin :

```bash
(
  set -eu
  umask 077
  backup="$HOME/airbar-backups/config-REMPLACER"
  test -d "$backup/files"
  tar -C "$backup" -cf "$backup.tar" .
  chmod 600 "$backup.tar"
  tar -tf "$backup.tar" >/dev/null
  printf 'Archive : %s.tar\n' "$backup"
  sha256sum "$backup.tar"
)
```

La lecture de l'archive et les empreintes vérifient son intégrité, pas sa capacité de restauration : testez régulièrement une restauration isolée. Cette sauvegarde ne remplace pas celle de la base de l'étape 2 ni celle d'autres volumes applicatifs nécessaires.

#### Serveur Windows (PowerShell 7.4 ou ultérieur)

Sur le serveur, ouvrez **PowerShell 7.4 ou ultérieur** et placez-vous dans `C:\airbar_production\airbar_backend\airbar_backend_server`, en adaptant le chemin. Cette version est nécessaire pour que la redirection de la sortie binaire de `docker cp` conserve les archives intactes. Vérifiez la version avec `$PSVersionTable.PSVersion`.

Vérifiez que `$HOME\airbar-backups` est hors du dépôt et du contexte de build. La commande suivante crée un nouveau dossier dont l'accès est limité au compte courant, puis y copie la configuration. Les administrateurs de la machine peuvent néanmoins reprendre possession des fichiers ; utilisez aussi un volume chiffré si nécessaire.

```powershell
& {
  $ErrorActionPreference = 'Stop'
  if ($PSVersionTable.PSVersion -lt [version]'7.4') {
    throw 'PowerShell 7.4 ou ultérieur est requis.'
  }
  $base = Join-Path $HOME 'airbar-backups'
  New-Item -ItemType Directory -Force -Path $base | Out-Null
  $backup = Join-Path $base ("config-" + [guid]::NewGuid().ToString('N'))
  New-Item -ItemType Directory -Path $backup | Out-Null
  $sid = [System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value
  icacls $backup /inheritance:r /grant:r "*${sid}:(OI)(CI)F" | Out-Null
  if ($LASTEXITCODE -ne 0) { throw 'Impossible de protéger le dossier.' }

  $content = Join-Path $backup 'contenu'
  $files = Join-Path $content 'files'
  New-Item -ItemType Directory -Path $files -Force | Out-Null
  Copy-Item -LiteralPath '.env', 'config' -Destination $files -Recurse -Force
  foreach ($pattern in @('docker-compose*.yaml', 'docker-compose*.yml', 'compose*.yaml', 'compose*.yml', 'Caddyfile', 'Dockerfile', 'root.crt', 'root.key', '_backup_pre_caddy')) {
    Get-ChildItem -LiteralPath . -Force | Where-Object { $_.Name -like $pattern } |
      Copy-Item -Destination $files -Recurse -Force
  }
  Write-Host "Sauvegarde : $backup"
}
```

Copiez également les autres fichiers effectivement utilisés, y compris ceux situés ailleurs. Vérifiez les permissions des fichiers copiés et leurs éventuels liens symboliques, sans afficher de secrets. Si une copie échoue, corrigez le problème avant de continuer.

Si Caddy n'est pas utilisé, passez directement à la création de l'archive. Sinon, repérez le conteneur et ses montages avec les commandes `docker ps` et `docker inspect` de la section Linux. Pendant une fenêtre de maintenance, arrêtez Caddy pour obtenir une copie cohérente ; `docker cp` fonctionne aussi sur un conteneur arrêté. Remplacez les valeurs ci-dessous. Elles supposent que les montages Caddy sont bien `/data` et `/config` :

Depuis le dossier du projet sur le serveur Windows, avec les mêmes options Compose que pour le déploiement :

```powershell
docker compose stop caddy
```

Les clients perdent temporairement l'accès HTTPS, mais les volumes ne sont pas supprimés. Si l'arrêt échoue, ne lancez pas la copie.

```powershell
& {
  $ErrorActionPreference = 'Stop'
  if ($PSVersionTable.PSVersion -lt [version]'7.4') {
    throw 'PowerShell 7.4 ou ultérieur est requis.'
  }
  $backup = 'C:\Users\UTILISATEUR\airbar-backups\config-REMPLACER'
  $caddy = 'NOM_CONTENEUR_CADDY'
  $content = Join-Path $backup 'contenu'
  if (-not (Test-Path -LiteralPath (Join-Path $content 'files') -PathType Container)) {
    throw 'Dossier de sauvegarde introuvable.'
  }
  docker cp "${caddy}:/data" - > (Join-Path $content 'caddy-data.tar')
  if ($LASTEXITCODE -ne 0) { throw 'Échec de la copie des données Caddy.' }
  docker cp "${caddy}:/config" - > (Join-Path $content 'caddy-config.tar')
  if ($LASTEXITCODE -ne 0) { throw 'Échec de la copie de la configuration Caddy.' }
  foreach ($name in @('caddy-data.tar', 'caddy-config.tar')) {
    tar.exe -tf (Join-Path $content $name) | Out-Null
    if ($LASTEXITCODE -ne 0) { throw "Archive illisible : $name" }
  }
}
```

Redémarrez ensuite Caddy, **même en cas d'erreur de copie**, avec les mêmes options Compose :

```powershell
docker compose start caddy
docker compose ps
```

Vérifiez que le service est `Up`. En cas d'erreur, arrêtez-vous et corrigez-la avant de continuer. Si Caddy n'est pas utilisé, ignorez cette étape. La clé privée de la CA peut se trouver dans l'archive des données : ne la publiez pas.

Créez l'archive de transfert dans le dossier privé, en remplaçant le chemin :

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $backup = 'C:\Users\UTILISATEUR\airbar-backups\config-REMPLACER'
  $content = Join-Path $backup 'contenu'
  $archive = Join-Path $backup 'configuration.tar'
  if (-not (Test-Path -LiteralPath (Join-Path $content 'files') -PathType Container)) {
    throw 'Dossier de sauvegarde introuvable.'
  }
  tar.exe -C $content -cf $archive .
  if ($LASTEXITCODE -ne 0) { throw 'Échec de création de l’archive.' }
  tar.exe -tf $archive | Out-Null
  if ($LASTEXITCODE -ne 0) { throw 'Archive illisible.' }
  Get-FileHash -Algorithm SHA256 -LiteralPath $archive
}
```

Les permissions Windows ne remplacent pas une sauvegarde chiffrée hors serveur. Testez une restauration isolée adaptée au système de destination, notamment les droits et propriétaires des fichiers Caddy. Sauvegardez séparément la base et les autres volumes nécessaires.

### 3.2. Copier sur l'ordinateur local

Sur l'ordinateur local, dans un autre terminal, créez un dossier privé **hors du dépôt et du contexte Docker**. Utilisez de préférence un volume chiffré, en particulier pour une application sensible. Les permissions seules ne remplacent pas le chiffrement.

#### Ordinateur macOS/Linux

Remplacez l'hôte et le chemin par ceux de votre installation, sans inclure de mot de passe dans la commande :

```bash
umask 077
mkdir -p "$HOME/airbarsecret"
chmod 700 "$HOME/airbarsecret"
REMOTE=ubuntuVMMB
REMOTE_ARCHIVE=/home/robert/airbar-backups/config-REMPLACER.tar
scp "$REMOTE:$REMOTE_ARCHIVE" "$HOME/airbarsecret/"
chmod 600 "$HOME/airbarsecret/$(basename "$REMOTE_ARCHIVE")"
```

Cet exemple suppose un chemin distant sans espaces. Comparez les deux empreintes et vérifiez que l'archive locale est lisible :

```bash
ssh "$REMOTE" sha256sum "$REMOTE_ARCHIVE"
shasum -a 256 "$HOME/airbarsecret/$(basename "$REMOTE_ARCHIVE")"
tar -tf "$HOME/airbarsecret/$(basename "$REMOTE_ARCHIVE")" >/dev/null
```

Sur Linux, si `shasum` n'est pas disponible, utilisez `sha256sum` avec le même chemin local. Les empreintes doivent être identiques. En cas d'échec ou de différence, recommencez le transfert et conservez les originaux.

Copiez également le dump de l'étape 2, dans un autre terminal **sur votre ordinateur**. Dans l'exemple ci-dessous, remplacez le chemin après `ubuntuVMMB:` par le chemin exact affiché à l'étape 2 :

```bash
scp ubuntuVMMB:/home/robert/backups/airbar_backup_REMPLACER.dump "$HOME/airbarsecret/"
```

Comparez son empreinte sur le serveur et sur l'ordinateur, comme pour l'archive de configuration, en utilisant le chemin du dump sur chaque machine. Vérifiez aussi sa lisibilité et testez séparément sa restauration sur une base isolée.

#### Ordinateur Windows (PowerShell)

Cet exemple copie l'archive d'un **serveur Linux** via SSH. Adaptez l'hôte et le chemin distant ; n'inscrivez pas de mot de passe dans la commande. `ssh`, `scp` et `tar.exe` doivent être disponibles sur le poste. Le chemin distant de cet exemple ne doit pas contenir d'espaces.

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $remote = 'ubuntuVMMB'
  $remoteArchive = '/home/robert/airbar-backups/config-REMPLACER.tar'
  $base = Join-Path $HOME 'airbarsecret'
  New-Item -ItemType Directory -Force -Path $base | Out-Null
  $local = Join-Path $base ("ubuntuVMMB-" + [guid]::NewGuid().ToString('N'))
  New-Item -ItemType Directory -Path $local | Out-Null
  $sid = [System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value
  icacls $local /inheritance:r /grant:r "*${sid}:(OI)(CI)F" | Out-Null
  if ($LASTEXITCODE -ne 0) { throw 'Impossible de protéger le dossier local.' }

  $archive = Join-Path $local 'configuration.tar'
  scp "${remote}:$remoteArchive" $archive
  if ($LASTEXITCODE -ne 0) { throw 'Échec du transfert.' }
  $remoteResult = ssh $remote sha256sum $remoteArchive
  if ($LASTEXITCODE -ne 0) { throw 'Échec du calcul de l’empreinte distante.' }
  $remoteHash = ($remoteResult -split '\s+')[0]
  $localHash = (Get-FileHash -Algorithm SHA256 -LiteralPath $archive).Hash
  if ($localHash -ne $remoteHash) { throw 'Empreintes différentes : conservez les originaux.' }
  tar.exe -tf $archive | Out-Null
  if ($LASTEXITCODE -ne 0) { throw 'Archive locale illisible.' }
  Write-Host "Copie vérifiée : $archive"
}
```

Pour un serveur Windows avec SSH et SFTP configurés, créez d'abord un dossier local privé comme ci-dessus. Adaptez ensuite cet exemple au chemin de l'archive et au dossier privé :

```powershell
$remote = 'UTILISATEUR@SERVEUR'
$remoteArchive = 'C:/Users/UTILISATEUR/airbar-backups/config-REMPLACER/configuration.tar'
$local = 'C:\Users\UTILISATEUR\airbarsecret\DOSSIER-PRIVE'
$archive = Join-Path $local 'configuration.tar'
scp "${remote}:$remoteArchive" $archive
if ($LASTEXITCODE -ne 0) { throw 'Échec du transfert.' }
Get-FileHash -Algorithm SHA256 -LiteralPath $archive
tar.exe -tf $archive | Out-Null
if ($LASTEXITCODE -ne 0) { throw 'Archive locale illisible.' }
```

Comparez l'empreinte affichée avec celle obtenue sur le serveur Windows lors de la création de l'archive. Les chemins acceptés par SFTP dépendent de sa configuration ; n'utilisez pas cet exemple tel quel si le chemin distant contient des espaces. Dans les deux cas, vérifiez les permissions, privilégiez un volume chiffré et copiez séparément le dump de l'étape 2.

### 3.3. Nettoyage optionnel des secrets dans le contexte Docker

Pour une application sensible, après avoir vérifié les deux copies et testé la restauration, inspectez les fichiers présents dans le contexte de build. Dans ce projet, celui-ci peut être la racine du dépôt, et le `Dockerfile` copie notamment le dossier serveur et sa configuration. Une clé ou une sauvegarde qui y reste peut donc être envoyée au build ou copiée dans une image.

Déplacez hors du dépôt les **copies devenues inutiles** de clés privées et les anciennes sauvegardes, par exemple `root.key` ou `_backup_pre_caddy`, uniquement après avoir vérifié qu'aucun service, script ou processus ne les utilise. Pour éviter toute suppression irréversible, privilégiez d'abord un déplacement vers un nouveau dossier privé sous `~/airbar-backups`, puis vérifiez de nouveau le fonctionnement. Supprimez ensuite ces copies déplacées seulement si elles ne sont plus nécessaires et après vérification des sauvegardes conservées.

Par exemple, si vous avez confirmé que ces deux chemins précis sont inutilisés et présents dans les sauvegardes vérifiées, exécutez depuis le dossier serveur :

**Serveur Linux :**

```bash
(
  set -eu
  umask 077
  destination=$(mktemp -d "$HOME/airbar-backups/deplaces-$(date +%Y%m%d-%H%M%S)-XXXXXX")
  if [ -e root.key ]; then mv -i -- root.key "$destination/"; fi
  if [ -e _backup_pre_caddy ]; then mv -i -- _backup_pre_caddy "$destination/"; fi
  chmod -R u=rwX,go= "$destination"
  printf 'Fichiers déplacés vers : %s\n' "$destination"
)
```

Cette commande ne supprime pas les copies déplacées. Vérifiez le service, puis décidez séparément de leur conservation ou de leur suppression.

**Serveur Windows :** appliquez les mêmes vérifications, puis déplacez uniquement les copies devenues inutiles vers un dossier privé hors dépôt, par exemple avec `Move-Item -LiteralPath`. Vérifiez les autorisations des fichiers déplacés : un déplacement peut conserver leurs anciennes ACL. Ne les supprimez qu'après avoir vérifié les sauvegardes et le fonctionnement du service.

Ne déplacez pas `.env`, les fichiers de configuration actifs, les certificats utilisés ou les volumes Caddy sans avoir prévu et testé leur remplacement. Ne supprimez jamais le volume contenant la CA pour ce nettoyage. Vérifiez aussi les règles `.dockerignore` et les images déjà construites : déplacer un fichier ne le retire pas d'une image ou d'un stash existant. Un stash peut conserver des secrets en clair.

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

`git fetch` récupère les informations distantes sans changer vos fichiers. `git pull --ff-only` avance la branche locale seulement si aucune fusion n'est nécessaire. Si Git refuse ou signale des modifications, ne forcez pas la commande : vérifiez la branche et sauvegardez les fichiers avant de décider de la suite. Pour une autre branche, suivez la section 4bis.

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

> **Si l'adresse du serveur a changé :** `PUBLIC_ADDRESS` doit correspondre au nom DNS ou à l'IP de l'URL HTTPS utilisée par les clients, pas nécessairement à l'adresse locale derrière un NAT. Une ancienne adresse, par exemple après redémarrage d'une VM à IP dynamique, peut rendre le certificat présenté par Caddy invalide pour l'URL de l'application. Vérifiez également les `publicHost` du fichier `config/<mode>.yaml` et l'URL de l'application.
>
> Après la sauvegarde de l'étape 3, corrigez le `.env` du serveur concerné puis, depuis `airbar_backend_server`, recréez Caddy avec le même projet, fichier d'environnement et surcouches Compose que le déploiement :
>
> ```bash
> docker compose up -d --no-deps caddy
> ```
>
> Ajoutez les options `-f`, `--env-file` ou `-p` si elles sont nécessaires. Le serveur doit déjà fonctionner ; une modification de `config/<mode>.yaml` requiert aussi la reconstruction et le redéploiement de son image. Vérifiez HTTPS avec la CA publique et testez l'application (étape 8). Ne désactivez pas la vérification TLS et ne supprimez pas les volumes Caddy : il n'est pas nécessaire de régénérer la CA pour changer d'adresse.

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

Cette commande construit l'image du serveur sans la démarrer. Attendez la fin du build ; en cas d'erreur, ne passez pas aux migrations.

Si vous migrez une installation HTTP vers Caddy, consultez d'abord le [guide de migration](migration_http_vers_caddy_tls.md) : le déploiement du Compose standard peut fermer l'accès HTTP et nécessite des clients compatibles TLS.

## 7. Examiner puis appliquer les migrations

Vérifiez d'abord si de nouvelles migrations sont arrivées :

**Windows et Linux :**

```bash
docker exec airbar_postgres_prod psql -U postgres -d airbar_backend -c 'SELECT module, version FROM serverpod_migrations ORDER BY id;'
```

Depuis `airbar_backend_server`, comparez la version du module `airbar_backend` à l'ordre de `migrations/migration_registry.txt`. Examinez **avant application** chaque `migration.sql` en attente, ainsi que les migrations éventuelles des modules Serverpod. Un `git log` ne détermine pas l'état de la base.

Sur Linux, vous pouvez afficher le registre avec la commande ci-dessous ; sous Windows, utilisez `Get-Content migrations\migration_registry.txt`. Si vous ne savez pas déterminer les migrations en attente ou évaluer leur SQL, demandez de l'aide avant de poursuivre.

```bash
cat migrations/migration_registry.txt
```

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
- [ ] Configuration et volumes Caddy sauvegardés hors dépôt, copie hors serveur vérifiée (étape 3)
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
**📅 Dernière mise à jour :** 2026-12-21
