## Deployment Process

### Running Deployment
* - [X] Clone Repository to Unix DateTime Release Folder
* - [X] Checkout Branch
* - [X] Install Bundle  (gem install bundler)
* - [X] Install Package (bundle install)
* - [X] Remove Shared Folders
* - [X] Remove Shared Files
* - [X] Create Symlink Shared Folders
* - [X] Create Symlink Shared Files
* - [X] Compile Assets 
* - [ ] Install NPM [**optional**]
* - [X] Migrate Database
* - [X] Seed Database
* - [X] Create Symlink Release -> Current
* - [X] Service Up Server (Faye Restart, MongoDB Restart, Pushr Restart, Redis Restart, Sidekiq Restart & Puma/Unicorn Restart)
* **FINISH**
    
### Deployment Rollback 
On failed deploy:
* Remove Unix DateTime Release Folder
* Migration Rollback
* Do not run service "server_up"