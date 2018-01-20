## Installation NodeJS

Install NodeJS for Ubuntu version 16.04

### Setup Installation 
* Create script `install_nodejs.sh`

* Add this line:
```
#!/usr/bin/env sh

NVM_VERSION='8.9.4'

##### INSTALL NODEJS #####
curl -sL https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh -o install_nvm.sh

chmod +x install_nvm.sh
bash install_nvm.sh

source $HOME/.profile

nvm install $NVM_VERSION

##### TEST NODEJS #####
node -v
```

* Change executable script
```
chmod +x install_nodejs.sh
```

### Running Installation 
```
sh ./install_nodejs.sh
```