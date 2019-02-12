
## Liste des étapes pour mettre en place l'automatisation des MLs


  1. activer google API dans les paramètres google suite
  2. activer google developer console pour tous les utilisateurs
  3. aller dans la console google developer, créer un nouveau projet, ajouter l'api "Admin SDK"
  4. créer des "credentials" de type oauth, récupérer le json quelque part et le nommer "oauth_credentials.json"
  5. installer [`gcloud`](https://cloud.google.com/sdk/docs/quickstart-debian-ubuntu)
  6. s'authentifier avec **le compte API bot** de l'AFS (cf les secrets), en exécutant : `gcloud beta auth application-default login --scopes='https://www.googleapis.com/auth/admin.directory.group' --client-id-file=oauth_credentials.json`
Cela devrait créer un fichier json automatiquement :
```
Credentials saved to file: [/home/fifi/.config/gcloud/application_default_credentials.json]
```
C'est ce fichier qui est copié à la racine du projet sur le serveur de prod en le renommant `credentials.json`, et qui est chargé par la librarie [ici TODO](TODO).

Il faudrait probablement répéter l'étape 6 si on réinstalle un serveur de prod un jour.
