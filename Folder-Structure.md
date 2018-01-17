## Folder Structure

After successfully deploy, your application would be look's like:

### Development / Staging
```
.
├── current -> /home/zeroc0d3/zeroc0d3-deploy/release/201711031754_1509706492
├── afterinstall.sh
├── CHANGELOG
├── LICENSE
├── make-rb_deploy
├── preinstall.sh
├── puma_start.sh
├── puma_stop.sh
├── rb_deploy
├── rb_deploy.c
├── README.md
├── VERSION
├── release
│   ├── 201711031439_1509694746
│   ├── 201711031445_1509695138
│   └── 201711031754_1509706492
│       ├── config
│       │   ├── application.yml -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/database.yml
│       │   ├── database.yml -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/database.yml
│       │   ├── mongoid.yml -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/mongoid.yml
│       │   ├── pushr-staging.yml -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/pushr-staging.yml
│       │   ├── pushr-production.yml -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/pushr-production.yml
│       │   ├── secrets.yml -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/secrets.yml
│       │   ├── sidekiq.yml -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/sidekiq.yml
│       │   ├── puma 
│       │   │   ├── staging.rb -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/puma/staging.rb
│       │   │   └── production.rb -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/puma/production.rb
│       │   └── unicorn 
│       │       ├── staging.rb -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/unicorn/staging.rb
│       │       └── production.rb -> /home/zeroc0d3/zeroc0d3-deploy/shared/config/unicorn/production.rb
│       ├── log -> /home/zeroc0d3/zeroc0d3-deploy/shared/log
│       ├── public
│       │   ├── assets -> /home/zeroc0d3/zeroc0d3-deploy/shared/public/assets
│       │   ├── system -> /home/zeroc0d3/zeroc0d3-deploy/shared/public/system
│       │   └── uploads -> /home/zeroc0d3/zeroc0d3-deploy/shared/public/uploads
│       ├── tmp 
│       │   ├── cache -> /home/zeroc0d3/zeroc0d3-deploy/shared/tmp/cache
│       │   ├── pids -> /home/zeroc0d3/zeroc0d3-deploy/shared/tmp/pids
│       │   └── sockets -> /home/zeroc0d3/zeroc0d3-deploy/shared/tmp/sockets
│       ├── vendor
│       │   └── bundle -> /home/zeroc0d3/zeroc0d3-deploy/shared/vendor/bundle
│       ├── faye.ru -> /home/zeroc0d3/zeroc0d3-deploy/shared/faye.ru
│       └── .env -> /home/zeroc0d3/zeroc0d3-deploy/shared/.env
└── shared
    ├── config
    │   ├── application.yml
    │   ├── database.yml
    │   ├── mongoid.yml
    │   ├── pushr-staging.yml
    │   ├── pushr-production.yml
    │   ├── secrets.yml
    │   ├── sidekiq.yml
    │   ├── puma
    │   │   ├── staging.rb
    │   │   └── production.rb
    │   └── unicorn
    │       ├── staging.rb
    │       └── production.rb
    ├── log
    ├── public
    │   ├── assets
    │   ├── system
    │   └── uploads
    ├── tmp
    │   ├── cache
    │   ├── pids
    │   └── sockets
    ├── vendor
    │   └── bundle
    ├── faye.ru
    └── .env
```

### Production
```
.
├── current -> /home/deploy/rb_deploy/release/201711031754_1509706492
├── afterinstall.sh
├── CHANGELOG
├── LICENSE
├── make-rb_deploy
├── preinstall.sh
├── puma_start.sh
├── puma_stop.sh
├── rb_deploy
├── rb_deploy.c
├── README.md
├── VERSION
├── release
│   ├── 201711031439_1509694746
│   ├── 201711031445_1509695138
│   └── 201711031754_1509706492
│       ├── config
│       │   ├── application.yml -> /home/deploy/rb_deploy/shared/config/database.yml
│       │   ├── database.yml -> /home/deploy/rb_deploy/shared/config/database.yml
│       │   ├── mongoid.yml -> /home/deploy/rb_deploy/shared/config/mongoid.yml
│       │   ├── pushr-staging.yml -> /home/deploy/rb_deploy/shared/config/pushr-staging.yml
│       │   ├── pushr-production.yml -> /home/deploy/rb_deploy/shared/config/pushr-production.yml
│       │   ├── secrets.yml -> /home/deploy/rb_deploy/shared/config/secrets.yml
│       │   ├── sidekiq.yml -> /home/deploy/rb_deploy/shared/config/sidekiq.yml
│       │   ├── puma 
│       │   │   ├── staging.rb -> /home/deploy/rb_deploy/shared/config/puma/staging.rb
│       │   │   └── production.rb -> /home/deploy/rb_deploy/shared/config/puma/production.rb
│       │   └── unicorn 
│       │       ├── staging.rb -> /home/deploy/rb_deploy/shared/config/unicorn/staging.rb
│       │       └── production.rb -> /home/deploy/rb_deploy/shared/config/unicorn/production.rb
│       ├── log -> /home/deploy/rb_deploy/shared/log
│       ├── public
│       │   ├── assets -> /home/deploy/rb_deploy/shared/public/assets
│       │   ├── system -> /home/deploy/rb_deploy/shared/public/system
│       │   └── uploads -> /home/deploy/rb_deploy/shared/public/uploads
│       ├── tmp 
│       │   ├── cache -> /home/deploy/rb_deploy/shared/tmp/cache
│       │   ├── pids -> /home/deploy/rb_deploy/shared/tmp/pids
│       │   └── sockets -> /home/deploy/rb_deploy/shared/tmp/sockets
│       ├── vendor
│       │   └── bundle -> /home/deploy/rb_deploy/shared/vendor/bundle
│       ├── faye.ru -> /home/deploy/rb_deploy/shared/faye.ru
│       └── .env -> /home/deploy/rb_deploy/shared/.env
└── shared
    ├── config
    │   ├── application.yml
    │   ├── database.yml
    │   ├── mongoid.yml
    │   ├── pushr-staging.yml
    │   ├── pushr-production.yml
    │   ├── secrets.yml
    │   ├── sidekiq.yml
    │   ├── puma
    │   │   ├── staging.rb
    │   │   └── production.rb
    │   └── unicorn
    │       ├── staging.rb
    │       └── production.rb
    ├── log
    ├── public
    │   ├── assets
    │   ├── system
    │   └── uploads
    ├── tmp
    │   ├── cache
    │   ├── pids
    │   └── sockets
    ├── vendor
    │   └── bundle
    ├── faye.ru
    └── .env
```