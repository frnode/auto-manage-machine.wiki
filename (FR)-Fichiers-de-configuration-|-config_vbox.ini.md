# config_vbox.ini
_Permet la configuration pour une machine déployée sous [Virtualbox](https://github.com/frnode/auto-manage-machine/wiki/(FR)-Pr%C3%A9-requis-%7C-Virtualbox)_

## Paramètres détaillés

| Paramètre             | Description                         |
|-----------------------|-------------------------------------|
| **[machine]**         |                                     |
| memory_balloon_size   | Ballon de mémoire `(en mégaoctets)`. Voir [ici](http://www.vfrank.org/2013/09/18/understanding-vmware-ballooning/)|
| cpu_execution_cap     | Seuil maximal en pourcentage d'utilisation du processeur `(0-100)`|
| ova                                                          	| Fichier modèle (doit être présent dans le dossier `automanagemachine/data/ova`. Par exemple: `Modèle.ova`|
| ova_appliance_name                                           	| Nom du modèle, défini à l'export du modèle `.OVA`                                             	|
| network_attachement_type| Type d'adaptateur réseau: 
||`0` = Pas d'adaptateur|
||`1` = NAT|
||`2` = Ponté|
||`3` = Interne|
||`4` = Hôte seulement|
||`5` = Générique|
||`6` = Réseau NAT|
| network_attachement_slot                                     	| 0,                                                                	|
| network_bridged_interface                                    	| default,                                                          	|
| network_internal_network                                     	| intnet,                                                           	|
| network_host_only_interface                                  	| ,                                                                 	|
| network_host_only_interface_enable_type                      	| 1,                                                                	|
| network_host_only_interface_static_ip_config_ip_address      	| 192.80.1.1,                                                       	|
| network_host_only_interface_static_ip_config_network_mask    	| 255.255.0.0,                                                      	|
| network_host_only_interface_static_ip_config_v6_ip_address   	| ,                                                                 	|
| network_host_only_interface_static_ip_config_v6_network_mask 	| ,                                                                 	|
| network_host_only_interface_dhcp_enable                      	| 1,                                                                	|
| network_host_only_interface_dhcp_ip_address                  	| 192.80.1.2,                                                       	|
| network_host_only_interface_dhcp_network_mask                	| 255.255.0.0,                                                      	|
| network_host_only_interface_dhcp_lower_ip_address            	| 192.80.1.20,                                                      	|
| network_host_only_interface_dhcp_upper_ip_address            	| 192.80.1.40,                                                      	|
| network_generic_driver                                       	| default_generic_driver_name,                                      	|
| network_nat_network_name                                     	| default_nat_network,                                              	|
| network_nat_network                                          	| 10.0.8.0\/24                                                      	|
| },                                                           	|                                                                   	|
| sdk_virtualbox                                               	| {                                                                 	|
| vbox_sdk                                                     	| latest,                                                           	|
| vbox_url_latest_stable_version                               	| https:\/\/download.virtualbox.org\/virtualbox\/LATEST-STABLE.TXT, 	|
| vbox_url_repo                                                	| https:\/\/download.virtualbox.org\/virtualbox\/                   	|
| }                                                            	|                                                                   	|
| }                                                            	|                                                                   	|