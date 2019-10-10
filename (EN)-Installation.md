# Installation/start procedure
* Clone the repository `git clone https://github.com/frnode/auto-manage-machine.git`
* Check the [Prerequisites](https://github.com/frnode/auto-manage-machine/wiki/(EN)-Prerequisites), those related to your platform

  * [**Virtualbox**](https://github.com/frnode/auto-manage-machine/wiki/(EN)-Prerequisites-%7C-Virtualbox)

* Define the different options in the file `automanagemachine/config/config.ini` then in the file linked to your platform
  
  * [Virtualbox](https://github.com/frnode/auto-manage-machine/wiki/(EN)-Configuration-files-%7C-config_vbox.ini): `automanagemachine/config/config_vbox.ini`

* Start the installation of dependencies according to your environment: 
  * **Windows**: `pip3 install -r requirements_win.txt`
  * **Others**: `pip3 install -r requirements_linux.txt`

* Finally, run the program: `python3 run.py`

***

_Next page : [[Prerequisites|(EN)-Prerequisites]]_