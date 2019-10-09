# config.ini
_Permet la configuration générale de l'application._

## Paramètres détaillés

| Paramètre             | Description	        |
|----------------------	|----------------------	|
| **[app]**             |                       |
| name                 	| Nom de l'application  |
| version              	| Version de l'application |
| **[machine]**         |                      	|
| virtual_environment  	| Plateforme utilisée pour déployer la machine: [vbox](https://github.com/frnode/auto-manage-machine/wiki/(FR)-Pr%C3%A9-requis-%7C-Virtualbox)|
| os                   	| Système d'exploitation|
| name                 	| Nom de la machine     |
| virtual_memory       	| Mémoire vive (en mégaoctets)         |
| cpu                  	| Nombre de CPU         |
| hard_drive_gb        	| Taille du disque dur (Non implémenté)  |
| script_copy_to_guest 	| Script à copier sur la machine: Il est possible de copier toutes sortes de scripts: Python, Bash, PowerShell etc.|
| script_copy_dest     	| Destination où le script `script_copy_to_guest` est copié. Par exemple `/tmp` |
| command              	| Interpréteur utilisé pour lancer la commande. Par exemple: `/usr/bin/python3.5` |
| command_args         	| Arguments de la commande. Par exemple `/tmp/deb_demo.py`. Attention: pour passer plusieurs arguments il est impératif de faire un retour à la ligne. Exemple pour: `ls /home` le paramètre devra comprendre `ls` _saut de ligne_ `/home` |
| command_wait_time    	| Temps d'attente avant de lancer la commande. Le système d'exploitation doit avoir le temps de démarrer|
| username             	| Nom d'utilisateur. Si [vbox](https://github.com/frnode/auto-manage-machine/wiki/(FR)-Pr%C3%A9-requis-%7C-Virtualbox) est utilisé comme plateforme, il faut définir ici le nom d'utilisateur défini dans le système d'exploitation du modèle `.OVA` |
| password             	| Mot de passe. Si [vbox](https://github.com/frnode/auto-manage-machine/wiki/(FR)-Pr%C3%A9-requis-%7C-Virtualbox) est utilisé comme plateforme, il faut définir ici le nom d'utilisateur défini dans le système d'exploitation du modèle `.OVA`                 	|