## Installation PostgreSQL

Install PostgreSQL for Ubuntu version 16.04

### Setup Installation 
* Create script `install_postgresql.sh`

* Add this line:
```
#!/usr/bin/env sh

PSQL_VERSION='9.6'

##### STOP POSTGRESQL SERVICE (if exist) #####
ps aux | grep -i postgresql | awk {'print $2'} | sudo xargs kill -9

##### REMOVE OLD SOURCE LIST POSGRESQL #####
sudo rm -f /etc/apt/sources.list.d/pgdg.list

##### INSTALL POSTGRESQL #####
echo "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main" | sudo tee /etc/apt/sources.list.d/pgdg.list
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \
  sudo apt-key add -
  
sudo apt-get -y update
sudo apt-get -y install postgresql-$PSQL_VERSION postgresql-client-$PSQL_VERSION postgresql-contrib-$PSQL_VERSION

##### START POSTGRESQL SERVICE #####
sudo /etc/init.d/postgresql restart
# sudo service postgresql restart 
```

* Change executable script
```
chmod +x install_postgresql.sh
```

### Running Installation 
```
sh ./install_postgresql.sh
```

### ITE-Taxi Configuration
```
sudo -i -u postgres
createdb ite_taxi
psql

CREATE USER deploy WITH PASSWORD 'qwerty_654123';
ALTER USER deploy PASSWORD 'qwerty_654123';
ALTER DATABASE ite_taxi OWNER TO deploy;
ALTER ROLE deploy SUPERUSER;
ALTER ROLE deploy REPLICATION;
ALTER ROLE deploy CREATEDB;
ALTER ROLE deploy CREATEROLE;

\du  # view roles
\l   # view tables
```

### Notes:
* Change default PostgreSQL to `5433`
```
sudo nano /etc/postgresql/9.6/main/postgresql.conf
---
port = 5433  # (change requires restart)
```
```
sudo service postgresql restart

## or ##
## sudo /etc/init.d/postgresql restart
```