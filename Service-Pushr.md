## Pushr Service

* Running Pushr
```
RAILS_ENV=[environment] bundle exec pushr -c [path_config_pushr] -p [path_pid_pushr] >> [path_log_pushr]
```

* Stop Pushr
```
ps aux | grep -i pushr | awk {'print $2'} | sudo xargs kill -9
```