## Faye Service

* Running Faye
```
RAILS_ENV=[environment] bundle exec rake [path_config_faye] -E [environment] -o 0.0.0.0 -D -P [path_pid_faye]
```

* Stop Faye
```
ps aux | grep -i faye | awk {'print $2'} | sudo xargs kill -9
```