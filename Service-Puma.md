## Puma

* Running Puma
```
bundle exec puma -C [path_config_puma] RAILS_ENV=[environment]
```

* Stop Puma
```
ps aux | grep -i puma | awk {'print $2'} | sudo xargs kill -9
```