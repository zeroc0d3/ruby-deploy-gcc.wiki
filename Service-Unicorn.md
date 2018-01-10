## Unicorn Service

* Running Unicorn
```
bundle exec unicorn -D -c [path_config_unicorn] -E [environment]
```

* Stop Unicorn
```
ps aux | grep -i unicorn | awk {'print $2'} | sudo xargs kill -9
```