# Synthèse — mise à jour UbuntuTest du 2 décembre 2026

Cette synthèse reprend le journal de la VM de test, pas une vérification en direct. Pour une prochaine mise à jour, voir le [guide de mise à jour](mise_a_jour_serveur.md).

## Contexte

- Dépôt : `~/airbar_production/airbar_backend`.
- Avant intervention : branche locale `prod`, commit `82576b1`.
- Objectif : tester `securite`, destinée à devenir la branche de production après validation ; cela ne signifie pas que la production a déjà basculé.
- Le serveur Serverpod, PostgreSQL, Redis et Caddy étaient déjà en cours d'exécution. Le serveur observé fonctionnait en **staging**, malgré les noms de dossier et de certains conteneurs contenant « production » ou « prod ».

## Opérations réalisées

1. Une sauvegarde PostgreSQL au format personnalisé a été créée et copiée sous `airbar_backend_server/backups/airbar_backup_20261202_110023.dump`. Des copies de `.env` et `config/production.yaml` ont également été créées dans le dépôt. Le journal ne montre pas de test de restauration ni de copie hors serveur.
2. `git fetch origin` ne récupérait que `origin/prod`. L'existence de `securite` sur le dépôt distant a été confirmée avec `git ls-remote --heads origin securite` ; `git remote set-branches --add origin securite`, puis `git fetch origin`, ont ajouté cette branche aux références récupérées.
3. La première tentative de changement de branche a été refusée : quatre fichiers suivis étaient modifiés et deux fichiers non suivis risquaient d'être écrasés. Les changements locaux ont été mis de côté sans commit :

   ```bash
   git stash push --include-untracked -m "Configuration UbuntuTest avant securite"
   git switch securite
   git pull origin securite
   ```

   La branche locale `securite` suit `origin/securite` ; le pull indiquait qu'elle était à jour.
4. L'historique de `docker-compose.yaml` et de `config/production.yaml` a été consulté. Le journal montre notamment l'architecture Caddy/TLS et la fin de l'exposition directe du port API par le Compose de la branche.
5. `docker compose up -d --build` a construit l'image et démarré le serveur. Le contrôle ultérieur montrait le serveur, Caddy, PostgreSQL et Redis en fonctionnement ; PostgreSQL et Redis étaient indiqués `healthy`.
6. La commande `docker compose run --rm airbar_server --apply-migrations` a démarré un serveur temporaire en mode `staging` et annoncé l'application des migrations `20261119135038381` et `20261119143034199`. Le processus a ensuite été arrêté avec Ctrl+C ; le serveur principal restait démarré.
7. La table `serverpod_migrations` indiquait ensuite `20261119143034199` pour le module `airbar_backend`. Une tentative de recherche SQL avec le texte littéral `<dossier-en-attente>` a échoué : les chevrons sont interprétés par le shell et ne constituent pas un nom de dossier.

## Points importants à vérifier maintenant

### Sauvegardes et stash

Le `git status` précédant le stash indiquait que `backups/`, les fichiers `.backup`, `root.crt`, `root.key` et d'autres fichiers étaient non suivis. **Ils ont donc été inclus dans le stash** avec `--include-untracked` et peuvent ne plus être visibles dans le répertoire de travail. Les fichiers ignorés, eux, n'y sont pas inclus. Le stash peut contenir des secrets et une clé privée : il doit rester local et protégé.

Le 2 décembre, le dump a été recopié depuis le stash dans `/home/robert/backups/airbar_backup_20261202_110023.dump`, hors du dépôt, avec des droits restreints. `pg_restore --list` a confirmé que son catalogue est lisible ; cela ne remplace ni un test de restauration ni une copie sécurisée hors serveur. Le stash a été conservé.

Depuis la racine du dépôt sur la VM, inspecter sans réappliquer :

```bash
git stash list
git stash show --stat --include-untracked 'stash@{0}'
```

Le numéro peut avoir changé : vérifier le message du stash avant de l'utiliser. Extraire ou récupérer les fichiers nécessaires après comparaison, sans appliquer aveuglément l'ancienne configuration sur `securite`. Placer notamment une copie du dump et des configurations indispensables dans un emplacement sécurisé **hors du dépôt et hors du serveur**, puis tester la restauration sur une base isolée. Ne pas supprimer le stash avant d'avoir vérifié les sauvegardes.

### Validation de la mise à jour

- Le journal ne montre pas de test de l'API en HTTPS, ni de test fonctionnel de l'application avec le certificat épinglé, ni de revue complète des logs après déploiement.
- L'image et le serveur principal ont été démarrés **avant** l'examen et l'application des migrations. Pour les prochaines mises à jour, examiner le SQL et planifier une fenêtre de maintenance avant de lancer la nouvelle version.
- La commande de recherche SQL a échoué **après** application : elle ne démontre ni l'absence de SQL destructif ni l'intégrité des données. Examiner les deux migrations et vérifier les données et fonctionnalités.
- Les noms `airbar_postgres_prod` et `airbar_redis_prod` ne prouvent pas que la base est isolée de la production. Vérifier les volumes, le projet Compose, la base visée et les accès avant toute nouvelle opération.
- Le journal montre PostgreSQL sur `5432` et Redis sur `6379` publiés sur toutes les interfaces. Vérifier leur exposition réseau et le pare-feu selon la politique du serveur.
- L'historique affiché contenait des valeurs de mots de passe. Ne pas recopier ces valeurs dans la documentation ; si elles sont encore utilisées ou ont été exposées, les remplacer selon la procédure adaptée.
- Sur la VM, des mises à jour système et de sécurité en attente étaient annoncées ; leur installation et ses impacts restent à évaluer.

## État final connu

La branche `securite` a été récupérée et testée sur UbuntuTest ; les deux migrations citées ont été annoncées comme appliquées. Le journal ne suffit pas à confirmer la validation fonctionnelle, la restauration des sauvegardes, ni une mise en production. La promotion de `securite` doit attendre ces vérifications.
