## Installation MySQL

Install MySQL for Ubuntu version 16.04

### Setup Installation 
* Create script `install_sqlite3.sh`

* Add this line:
```
#!/usr/bin/env sh

sudo apt-get -y update
sudo apt-get -y install sqlite3
```

* Change executable script
```
chmod +x install_sqlite3.sh
```

### Running Installation 
```
sh ./install_sqlite3.sh
```
