## Logrotate

Log rotation for development/staging and production

## Development / Staging
* Configuration logrotate for development/staging
```
#/etc/logrotate.conf

/home/zeroc0d3/zeroc0d3-deploy/shared/log/*.log {
  size 1024k
  daily
  missingok
  rotate 7
  compress
  delaycompress
  notifempty
  copytruncate
  maxage 60
}
```

## Production
* Configuration logrotate for production
```
#/etc/logrotate.conf

/home/deploy/rb_deploy/shared/log/*.log {
  size 1024k
  daily
  missingok
  rotate 7
  compress
  delaycompress
  notifempty
  copytruncate
  maxage 60
}
```

## Running / Activate Logrotate
```
sudo /usr/sbin/logrotate /etc/logrotate.conf
```