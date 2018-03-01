## MongoDB Service

* Running MongoDB
```
sudo mongod --fork --config /etc/mongod.conf --logpath [path_log_mongodb]
```

* Stop MongoDB
```
ps aux | grep -i mongod | awk {'print $2'} | sudo xargs kill -9
```