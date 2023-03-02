## Premier déploiement (bootstrap)

Ou "comment regénérer un serveur si Philippe se prend un bus ou le datacenter prend feu une nouvelle fois".

Le serveur de production de l'AFS est un VPS chez OVH : il suffit de le (ré)-installer (avec un Debian 11 au moment d'écrire ces lignes), ou d'en créer un nouveau si besoin.

À partir de là, voici la liste des étapes à faire pour obtenir une image "neuve" :
  - ssh sur le serveur
  - récupérer une copie du dépôt (en fait ce qui nous intéresse c'est le dossier `ci/chef`) : soit via git, soit en téléchargeant un tgz. En détails il suffit de :
```bash
cd /tmp
sudo apt install git
git clone https://github.com/speedcubingfrance/speedcubingfrance.org.git
```
  - Récupérer le fichier "secret" (demander à un des admins ou au bureau) qui sert à déchiffrer le databag de production qui est [ici](https://github.com/speedcubingfrance/speedcubingfrance.org/blob/master/ci/chef/data_bags/variables/production.json).

Une fois le VPS d'OVH (ré)-installé (choisir Debian 11 en anglais), il faut se logger dessus (en root), récupérer le fichier `scripts/bootstrap.sh` du dépôt et l'exécuter.

```bash
wget https://raw.githubusercontent.com/speedcubingfrance/speedcubingfrance.org/master/scripts/bootstrap.sh
chmod +x ./bootstrap.sh
./bootstrap.sh
```

Il devrait :

  - Installer les packages nécessaires
  - Créer l'utilisateur afs
  - Installer les clés publiques github des admins
  - Cloner le dépôt speedcubingfrance.org
  - Configurer l'utilisateur postgres
  - Mettre en place le `DATABASE_PASSWORD` dans les variables d'environnements (dans le fichier `.env.production`). Le mot de passe est généré aléatoirement, le seul moyen de l'avoir est donc de consulter le fichier d'environnement.
  - Éventuellement créer un certificat (il faut rentrer l'adresse email de l'AFS, et accepter les conditions d'utilisation de letsencrypt)
  - Installer nginx et sa configuration
  - Installer le cron pour le renouvellement du certificat
  - Lancer le bootstrap AFS

Le bootstrap AFS quand à lui devrait :

  - Installer rbenv et la version de ruby nécessaire pour le site
  - Installer le crontab des jobs rake
  - Optionnellement mettre en place rails et une db vierge
  - Optionnellement mettre en place les variables d'environnements (dans le fichier `.env.production`) : `WCA_CLIENT_ID`, `WCA_CLIENT_SECRET`, `SENDGRID_API_KEY`.

Une fois le bootstrap terminé, il faut démarrer le serveur avec le **compte AFS** : `ssh afs@speedcubingfrance.org speedcubingfrance.org/scripts/deploy.sh rebuild_rails`.

### Notes concernant nginx

Lors du premier déploiement le certificat SSL n'est pas encore généré, il y a donc deux fichier de configuration pour `www.speedcubingfrance.org` :

  - une pour *avant* la création du certificat (`prod_conf/pre_certif.conf`)
  - une pour *après* la création du certificat (`prod_conf/post_certif.conf`)

Lors du bootsrap le script devrait automatiquement retirer la première configuration et ajouter la deuxième.
Néanmoins si la création du certificat échoue, il faudra remettre la configuration initiale en état (dans `/etc/nginx/conf.d`), retirer la configuration `post_certif.conf`, et vider le fichier `/etc/nginx/afs_https.conf` (il *doit* exister !).

## Déploiement régulier

Le script `deploy.sh` contient des commandes utiles pour le déploiement :

  - `pull_latest` : récupère la dernière master.
  - `restart_app` : (re)-démarre le serveur puma.
  - `rebuild_rails` : installe les gems ruby, recompile les assets, et lance `restart_app`.

Il suffit alors de lancer :

`ssh afs@speedcubingfrance.org speedcubingfrance.org/scripts/deploy.sh pull_latest rebuild_rails`

Et de se logguer pour effectuer les éventuelles migrations (ne pas oublier de redémarrer de serveur après les migrations !).


## Backup

Pour récupérer un backup de la base de données de production :

`pg_dump -Fc --no-acl --no-owner -h localhost -U speedcubingfrance speedcubingfrance-prod > prod.dump`

## Restauration d'un backup

### En production

Mettre latest.dump sur le serveur, et lancer :
`pg_restore --verbose --clean --no-acl --no-owner -h localhost -U speedcubingfrance -d speedcubingfrance-prod latest.dump`


### En local

`pg_restore --verbose --clean --no-acl --no-owner -h localhost -U speedcubingfrance -d speedcubingfrance-dev latest.dump`


