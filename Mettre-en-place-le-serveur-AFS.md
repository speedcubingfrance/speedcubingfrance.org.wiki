Le serveur de production de l'AFS est un VPS chez OVH (cf les infos des identifiants).

Une fois le VPS d'OVH (ré)-installé, il faut récupérer le fichier `scripts/bootstrap.sh` du dépôt et l'exécuter.

```bash
wget https://raw.githubusercontent.com/speedcubingfrance/speedcubingfrance.org/v2/scripts/bootstrap.sh
chmod +x ./bootstrap.sh
./bootstrap.sh
```

FIXME: changer v2 quand la branche est fusionnée

Il devrait :

  - Installer les packages nécessaires
  - Créer l'utilisateur afs
  - Installer les clés publiques github des admins
  - Cloner le dépôt speedcubingfrance.org
  - Configurer l'utilisateur postgres
  - Mettre en place le `DATABASE_PASSWORD` dans les variables d'environnements (dans le fichier `.env.production`).
  - Éventuellement créer un certificat (il faut rentrer l'adresse email de l'AFS)
  - Installer nginx et sa configuration
  - Installer le cron pour le renouvellement du certificat
  - Lancer le bootstrap AFS

Le bootstrap AFS quand à lui devrait :

  - Installer rbenv et la version de ruby nécessaire pour le site
  - Installer le crontab des jobs rake
  - Optionnellement mettre en place rails et une db vierge
  - Optionnellement mettre en place les variables d'environnements (dans le fichier `.env.production`)

#### Notes concernant nginx

Lors du premier déploiement le certificat SSL n'est pas encore généré, il y a donc deux fichier de configuration pour `www.speedcubingfrance.org` :

  - une pour *avant* la création du certificat (`prod_conf/pre_certif.conf`)
  - une pour *après* la création du certificat (`prod_conf/post_certif.conf`)

Lors du bootsrap le script devrait automatiquement retirer la première configuration et ajouter la deuxième.
Néanmoins si la création du certificat échoue, il faudra remettre la configuration initiale en état (dans `/etc/nginx/conf.d`), retirer la configuration `post_certif.conf`, et vider le fichier `/etc/nginx/afs_https.conf` (il *doit* exister !).


