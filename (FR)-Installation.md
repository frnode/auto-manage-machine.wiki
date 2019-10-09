# Procédure d'installation/lancement
* Cloner le dépôt `git clone https://github.com/frnode/auto-manage-machine.git`
* Vérifier les [pré-requis](https://github.com/frnode/auto-manage-machine#requirements), puis ceux liés à votre plateforme

  * [Virtualbox](#): 
  * [AWS](#): Non implémenté

* Définissez les différentes options dans le fichier `config/config.ini` puis de le fichier lié à votre plateforme
  
  * [Virtualbox](#): `config/config_vbox.ini`
  * [AWS](#): Non implémenté

* Pour finir, lancer le programme à l'aide de la commande suivante: `python3 automanagemachine/run.py`