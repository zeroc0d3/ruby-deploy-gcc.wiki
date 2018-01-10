## Puma Service

* Running Puma
```
bundle exec puma -C [path_config_puma] RAILS_ENV=[environment]
```

* Stop Puma
```
ps aux | grep -i puma | awk {'print $2'} | sudo xargs kill -9
```

* Script `puma_start.sh` (Development / Staging Environment)
```
#!/usr/bin/env sh

ENV='staging'

BUNDLE=`which bundle`
PWD_PUMA=`which puma`

if [ "$ENV" = "production" ]
then
  PWD_ROOT='/home/deploy/rb_deploy/current'
  CFG_PUMA='/home/deploy/rb_deploy/current/config/puma/production.rb'
else
  PWD_ROOT='/home/zeroc0d3/zeroc0d3-deploy/current'
  CFG_PUMA='/home/zeroc0d3/zeroc0d3-deploy/current/config/puma/staging.rb'
fi

cd $PWD_ROOT
RAILS_ENV=$ENV $BUNDLE exec $PWD_PUMA -C $CFG_PUMA $PWD_ROOT/config.ru
```

* Script `puma_start.sh` (Production Environment)
```
#!/usr/bin/env sh

ENV='production'

BUNDLE=`which bundle`
PWD_PUMA=`which puma`

if [ "$ENV" = "production" ]
then
  PWD_ROOT='/home/deploy/rb_deploy/current'
  CFG_PUMA='/home/deploy/rb_deploy/current/config/puma/production.rb'
else
  PWD_ROOT='/home/zeroc0d3/zeroc0d3-deploy/current'
  CFG_PUMA='/home/zeroc0d3/zeroc0d3-deploy/current/config/puma/staging.rb'
fi

cd $PWD_ROOT
RAILS_ENV=$ENV $BUNDLE exec $PWD_PUMA -C $CFG_PUMA $PWD_ROOT/config.ru
```
* Running Puma with Script 
```
./puma_start.sh
```