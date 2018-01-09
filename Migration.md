## Migration Database

1. Migration database & seed
```ruby
## Rails < 5.0
bundle exec bin/rake db:migrate db:seed RAILS_ENV=[environment]
## Rails >= 5.0
bundle exec bin/rails db:migrate db:seed RAILS_ENV=[environment]
```
  * Optional: RAILS_ENV (test, development, staging, production)
  * For **production** environment use addtional command: 
```ruby
DISABLE_DATABASE_ENVIRONMENT_CHECK=1
``` 

2. For specific seed class
```ruby
## Rails < 5.0
bundle exec bin/rake db:seed SEED_FILES=[class_name] RAILS_ENV=[environment]
## Rails >= 5.0
bundle exec bin/rails db:seed SEED_FILES=[class_name] RAILS_ENV=[environment]
```

### Note
* Use option `--trace` for debug