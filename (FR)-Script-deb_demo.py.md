## Presentation
The script **deb_demo.py** is an example of what can be automated after the machine is created, in our case it allows the following actions (under Debian9):
* Install `python3-pip`
  * Install the following Python packages: `wget` `ifaddr` `ifaddr`
* Create a user
* Configure the SSH server
  * Download and authorize an SSH key
* Install `apache2`
  * Create a web space and domain linked to the user

## Configuration
To configure the script, simply set the following values (found at the beginning of the file):


Variable | Description |
| ------------- | ------------- |
| `URL_SSH_PUB_KEY` | URL of the SSH key to authorize |
| `SSH_USER` | User name to create |
| `DOMAIN` | Domain name to be created |