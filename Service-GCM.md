## Google Cloud Messaging (GCM) Service

* Running GCM
```
bundle exec push [environment] -p [path_pid_gcm] >> [path_log_gcm]
```

* Stop GCM
```
ps aux | grep -i push | awk {'print $2'} | sudo xargs kill -9
```