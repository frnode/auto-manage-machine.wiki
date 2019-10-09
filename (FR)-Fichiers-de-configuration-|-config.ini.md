# config.ini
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
| virtual_memory       	| Mémoire vive          |
| cpu                  	| Nombre de CPU         |
| hard_drive_gb        	| Taille du disque dur  |
| script_copy_to_guest 	| Script à copier sur la machine: Il est possible de copier toutes sortes de scripts: Python, Bash, PowerShell etc.|
| script_copy_dest     	| Destination où le script `script_copy_to_guest` est copié. Par exemple `/tmp` |
| command              	| /usr/bin/python3.5,  	|
| command_args         	| /tmp/deb_demo.py    	|
| command_wait_time    	| 30,                  	|
| username             	| root,                	|
| password             	| root                 	|