# config.ini
## Paramètres détaillés

| Paramètre             | Description	        |
|----------------------	|----------------------	|
| **[app]**             | -                     |
| name                 	| auto-manage-machine, 	|
| version              	| 0.1                  	|
| machine              	|                      	|
| virtual_environment  	| vbox,                	|
| os                   	| Debian_64,           	|
| name                 	| test-machine,        	|
| virtual_memory       	| 2048,                	|
| cpu                  	| 2,                   	|
| hard_drive_gb        	| 10,                  	|
| script_copy_to_guest 	| deb_demo.py,         	|
| script_copy_dest     	| /tmp,                	|
| command              	| /usr/bin/python3.5,  	|
| command_args         	| /tmp/deb_demo.py,    	|
| command_wait_time    	| 30,                  	|
| username             	| root,                	|
| password             	| root                 	|