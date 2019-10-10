# config_vbox.ini
_Permet la configuration pour une machine déployée sous [Virtualbox](https://github.com/frnode/auto-manage-machine/wiki/(FR)-Pr%C3%A9-requis-%7C-Virtualbox)_

## Paramètres détaillés

| Paramètre             | Description                         |
|-----------------------|-------------------------------------|
| **[machine]**         |                                     |
| `memory_balloon_size`   | Ballon de mémoire `(en mégaoctets)`. Voir [ici](http://www.vfrank.org/2013/09/18/understanding-vmware-ballooning/)|
| `cpu_execution_cap`| Seuil maximal en pourcentage d'utilisation du processeur `(0-100)`|
| `ova` | Fichier modèle (doit être présent dans le dossier `automanagemachine/data/ova`. Par exemple: `Modèle.ova`|
| `ova_appliance_name`| Nom du modèle, défini à l'export du modèle `.OVA`|
| `network_attachement_type` | Type d'adaptateur réseau: 
||`0` = Pas d'adaptateur|
||`1` = NAT|
||`2` = Ponté|
||`3` = Interne|
||`4` = Hôte seulement|
||`5` = Générique|
||`6` = Réseau NAT|
| `network_attachement_slot` | Emplacement de la carte dans Virtualbox `(0-3)`|
| `network_bridged_interface` | Si `network_attachement_type` est définie à `2`. Vous devez définir le nom de l'interface à utiliser ici. _Sous Windows: `ipconfig /all` et copiez le champ "description" de la carte concernée_. Si vous définissez la valeur "default" ou vide, la première carte réseau du système d'exploitation sera définie|
| `network_internal_network` | Si `network_attachement_type` est définie à `3`. Définissez le nom du réseau interne via lequel les machines communiquent (inclut également la communication avec l'hôte) |
| `network_host_only_interface` | Si `network_attachement_type` est définie à `4`. Définir la carte à utiliser (commence généralement par "VirtualBox Host-Only Ethernet Adapter"). _Sous Windows: `ipconfig /all` et copiez le champ "description" de la carte concernée_ OU _mettre "" (vide) pour en créer une nouvelle carte_ |
|`network_host_only_interface_enable  _type`| Si `network_attachement_type` est définie à `4` et que `network_host_only_interface` est `vide`. Permet de définir le type de configuration IP de la nouvelle carte créée: |
||`1` = Statique IPv4|
||`2` = Statique IPv6|
||`3` = Auto|
| `network_host_only_interface_static_ip` _(+)_ | Si `network_attachement_type` est définie à `4` et que `network_host_only_interface` est `vide`. Paramètres disponibles: |
|_(+)_ _`_config_ip_address`_| Si `network_host_only_interface_enable_type` est définie sur `1`. Définir l'adresse IPv4 de la carte |
|_(+)_ _`_config_network_mask`_| Si `network_host_only_interface_enable_type` est définie sur `1`. Définir le masque réseau IPv4 |
|_(+)_ _`_config_v6_ip_address`_ | Si `network_host_only_interface_enable_type` est définie sur `2`. Définir l'adresse IPv6 de la carte |
|_(+)_ _`_static_ip_config_v6_network_mask`_ | Si `network_host_only_interface_enable_type` est définie sur `2`. Définir le masque réseau IPv6|
| `network_host_only_interface_dhcp` _(+)_ | Si `network_attachement_type` est définie à `4` et que `network_host_only_interface` est `vide`. |
|_(+)_ _`_enable`_| Activer le DHCP |
|_(+)_ _`_ip_address`_| Adresse IP du DHCP |
|_(+)_ _`_network_mask`_| Masque réseau du DHCP |
|_(+)_ _`_lower_ip_address`_| Adresse distribuée - Début |
|_(+)_ _`_upper_ip_address`_| Adresse distribuée - Fin |
| `network_generic_driver` | Si `network_attachement_type` est définie à `5`. Nom du driver générique utilisé |
| `network_nat_network_name` | Si `network_attachement_type` est définie à `6`. Nom du réseau NAT à utiliser (_trouvable sur Virtualbox > Fichiers > Paramètres... > Réseau_). Si il n'existe pas il sera créé à l'aide du paramètre `network_nat_network` |
| network_nat_network | Adressage réseau pour un réseau nouvellement créé. Exemple: `10.0.8.0/24` |
| },                                                           	|             |
| sdk_virtualbox| {           |
| vbox_sdk| latest,     |
| vbox_url_latest_stable_version| https:\/\/download.virtualbox.org\/virtualbox\/LATEST-STABLE.TXT, 	|
| vbox_url_repo                                                	| https:\/\/download.virtualbox.org\/virtualbox\/                   	|
| }                                                            	|                                                                   	|
| }                                                            	|                                                                   	|