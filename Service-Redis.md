## Redis Service

* Running Redis
```
redis-server --daemonize yes
```

* Stop Redis
```
ps aux | grep -i redis-server | awk {'print $2'} | sudo xargs kill -9
```