# config.ini
_Allows the general configuration of the application._

## Detailed parameters

| Parameter             | Description	        |
|----------------------	|----------------------	|
| **[app]**             |                       |
| `name`                 	| Name of the application  |
| `version`              	| Application version |
| **[machine]**         |                      	|
| `virtual_environment`  	| Platform used to deploy the machine: [vbox](https://github.com/frnode/auto-manage-machine/wiki/(EN)-Prerequisites-%7C-Virtualbox) |
| `os`                   	| Operating system |
| `name`                 	| Name of the machine     |
| `virtual_memory`       	| RAM (in megabytes)         |
| `cpu`                  	| Number of CPUs         |
| `hard_drive_gb`        	| Hard disk size (Not implemented)  |
| `script_copy_to_guest` 	| Script to copy on the machine: It is possible to copy all kinds of scripts: Python, Bash, PowerShell etc. Must be found in `automanagemachine/data/scripts` |
| `script_copy_dest`     	| Destination where the script `script_copy_to_guest` is copied. For example `/tmp` |
| `command`              	| Interpreter used to initiate the command. For example: `/usr/bin/python3.5` |
| `command_args`         	| Arguments of the execution command. For example `/tmp/deb_demo.py`. Warning: to pass several arguments it is imperative to make a line break. Example for: `ls /home` the parameter must include `ls` _linefeed_ `/home` |
| `command_wait_time`    	| Waiting time before starting the command. The operating system must have time to boot |
| `username`             	| User name. If _virtual_environment_ is set to _vbox_, the user name defined in the operating system of the `.OVA` model must be defined here |
| `password`             	| Password. If _virtual_environment_ is set to _vbox_, the user name defined in the operating system of the `.OVA` model must be defined here |