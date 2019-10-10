# Procédure d'installation/lancement
* Cloner le dépôt `git clone https://github.com/frnode/auto-manage-machine.git`
* Vérifier les [pré-requis](https://github.com/frnode/auto-manage-machine/wiki/(FR)-Pr%C3%A9-requis), puis ceux liés à votre plateforme

  * [**Virtualbox**](https://github.com/frnode/auto-manage-machine/wiki/(FR)-Pr%C3%A9-requis-%7C-Virtualbox)
  * [AWS](#): Non implémenté

* Définissez les différentes options dans le fichier `automanagemachine/config/config.ini` puis de le fichier lié à votre plateforme
  
  * [Virtualbox](https://github.com/frnode/auto-manage-machine/wiki/(FR)-Fichiers-de-configuration-%7C-config_vbox.ini): `automanagemachine/config/config_vbox.ini`
  * [AWS](#): Non implémenté

* Lancer l'installation des dépendances selon votre environnement: 
  * **Windows**: `pip3 install -r requirements_win.txt`
  * **Autres**: `pip3 install -r requirements_linux.txt`

* Pour finir, lancer le programme: `python3 run.py`

***

_Page suivante : [[Pré-requis|(FR)-Pré-requis]]_