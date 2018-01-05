## Deploy-Preinstall

Preinstall script will be running before Web Server service running

### Development / Staging 
```
#!/usr/bin/env sh

# ========== PREINSTALLATION SCRIPTS ========== # 
#  Do Not Remove This File !                    #
#  This is customize script before server up    # 
# ============================================= #

ENV='staging'
BUNDLE=`which bundle`

if [ "$ENV" = "production" ]
then
  PWD='/home/deploy/rb_deploy/current'
else
  PWD='/home/zeroc0d3/zeroc0d3-deploy/current'
fi

cd $PWD
$BUNDLE install --binstubs
```

### Production 
```
#!/usr/bin/env sh

# ========== PREINSTALLATION SCRIPTS ========== # 
#  Do Not Remove This File !                    #
#  This is customize script before server up    # 
# ============================================= #

ENV='production'
BUNDLE=`which bundle`

if [ "$ENV" = "production" ]
then
  PWD='/home/deploy/rb_deploy/current'
else
  PWD='/home/zeroc0d3/zeroc0d3-deploy/current'
fi

cd $PWD
$BUNDLE install --binstubs
```