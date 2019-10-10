# config_vbox.ini
_Allows configuration for a machine deployed under [Virtualbox](https://github.com/frnode/auto-manage-machine/wiki/(EN)-Prerequisites-%7C-Virtualbox)_

## Detailed parameters

| Parameter             | Description                         |
|-----------------------|-------------------------------------|
| **[machine]**         |                                     |
| `memory_balloon_size`   | Memory balloon `(in megabytes)`. See [here](http://www.vfrank.org/2013/09/18/understanding-vmware-ballooning/) |
| `cpu_execution_cap`| Maximum threshold in percentage of processor usage `(0-100)` |
| `ova` | Model file (must be present in the folder `automanagemachine/data/ova`. For example: `Model.ova` |
| `ova_appliance_name`| Name of the model, defined when exporting the `.OVA` model |
| `network_attachement_type` | Type of network adapter: 
||`0` = No adapter |
||`1` = NAT|
||`2` = Bridged |
||`3` = Internal |
||`4` = Host only |
||`5` = Generic |
||`6` = NAT network |
| `network_attachement_slot` |  Location of the card in Virtualbox `(0-3)` |
| `network_bridged_interface` | If `network_attachment_type` is set to `2`. You must define the name of the interface to be used here. _Under Windows: `ipconfig /all` and copy the "description" field of the concerned card_. If you set the value "default" or empty, the first network card of the operating system will be set |
| `network_internal_network` | If `network_attachment_type` is set to `3`. Define the name of the internal network through which the machines communicate (also includes communication with the host) |
| `network_host_only_interface` | If `network_attachment_type` is set to `4`. Define the card to use (usually starts with "VirtualBox Host-Only Ethernet Adapter"). Under Windows: `ipconfig /all` and copy the "description" field of the concerned card_ OR _ _put "" (empty) to create a new card_ |
|`network_host_only_interface_enable  _type`| If `network_attachment_type` is set to `4` and `network_host_only_interface` is `empty`. Allows you to define the IP configuration type of the new card created: |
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
| **[sdk_virtualbox]** | |
| vbox_sdk| Version de Virtualbox a utilisée. Il est possible de définir une version spécifique par exemple: `6.0.12` sinon pour obtenir la dernière version définir la valeur: `latest` |
| vbox_url_latest_stable_version| URL permettant d'obtenir la dernière version de Virtualbox. Il est recommandé de laisser la valeur par défaut: `https://download.virtualbox.org/virtualbox/LATES  T-STABLE.TXT` |
| vbox_url_repo | URL permettant de télécharger le SDK de Virtualbox. Il est recommandé de laisser la valeur par défaut: `https://download.virtualbox.org/virtualbox/`|                                           