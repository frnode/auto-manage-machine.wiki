Here is the list of prerequisites to work with the virtualization platform **Virtualbox**:

- Download **Virtualbox** in the desired version corresponding to your environment (the minimum recommended version is `6.0.12`): 
  - [Version 6.0.12](https://download.virtualbox.org/virtualbox/6.0.12/)
  - [Latest version](https://www.virtualbox.org/wiki/Downloads)
- **Virtualbox Software Developer Kit (SDK)** (found with the links above): Downloaded and installed automatically by the program.
- **Template of your machine** `.ova` which must be in the folder `automanagemachine/data/ova`. 
  - The **VBoxGuestAdditions** must be installed on the machine. They can be found using the links above (_**VBoxGuestAdditions_VERSION.iso**_).
  
- Finally, you must **define the desired parameters** in `automanagemachine/config/config_vbox.ini` (see [config_vbox.ini](#) for a detailed explanation)

***

_Next page: [[#|##]]_