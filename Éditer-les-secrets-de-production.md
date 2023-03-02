Les secrets de prod (tels que le token du site de la WCA) sont stockés dans un fichier chiffrés dans le dépôts ([ici](https://github.com/speedcubingfrance/speedcubingfrance.org/blob/master/ci/chef/data_bags/variables/production.json)).
L'édition de ce fichier se fait avec l'outil `knife`.

TODO : faire un conteneur docker compose avec juste knife pour avoir un truc simple à utiliser, compléter ce wiki.
Voilà comment j'ai créé/édité le data bag :
```bash
knife data bag create variables production --secret-file /etc/chef/encrypted_data_bag_secret  -z -e vim
knife data bag edit variables production --secret-file /etc/chef/encrypted_data_bag_secret  -z -e vim
```