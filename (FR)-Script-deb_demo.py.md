## Présentation
Le script **deb_demo.py** est un exemple de ce qui est possible d'automatiser après la création de la machine, dans notre cas, il permet les actions suivantes (sous Debian9):
* Installer `python3-pip`
  * Installer les packages Python suivants: `wget` `ifaddr`
* Créer un utilisateur
* Configurer le serveur SSH
  * Télécharger et autoriser une clé SSH
* Installer `apache2`
  * Créer un espace web et domaine lié à l'utilisateur

## Configuration
Pour configurer le script, il suffit de paramétrer les valeurs suivantes (trouvable au début du fichier):


| Variable  | Description |
| ------------- | ------------- |
| `URL_SSH_PUB_KEY` | URL de la clé SSH à autoriser |
| `SSH_USER` | Nom d'utilisateur à créer |
| `DOMAIN` | Nom de domaine à créer |