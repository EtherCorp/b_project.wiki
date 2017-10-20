# Development environment

In order to develop correctly and make teamworking easier, we use a specific enviroment, under a Debian based OS, like Ubuntu or Elementary OS. If you want to contribute, please follow these instructions.

## To be installed 

 + API
   - A Ruby Version Manager (i.e. RVM)
   - Ruby 2.4.2 
   - Differents Ruby gems 
   - A relational database (PosgreSQL)
   - A NoSQL database (MongoDB)

## API

You can follow [these](https://gorails.com/setup/ubuntu/16.04) instructions, but beware with Ruby version (2.4.2). Or you can follow this wiki.

### RVM install

Please visit [link](https://rvm.io/) for download and install correctly. 

Usually, the next command execution is required to use RVM propertly:

```shell
source ~/.rvm/scripts/rvm
```

### Ruby installation

We use Ruby 2.4.2 (actually the lastest stable release), to guarantee a large support time. With rmv, we can use those commands:

```shell
rvm install 2.4.2
rvm use 2.4.2
```

### Rails and gems installation

We use the lastest rails version (5.1.4) and bundler

```shell
gem install bundler
gem install rails -v 5.1.4
```

### Postgres installation

```shell
sudo sh -c "echo 'deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main' > /etc/apt/sources.list.d/pgdg.list"
wget --quiet -O - http://apt.postgresql.org/pub/repos/apt/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install postgresql-common
sudo apt-get install postgresql-9.5 libpq-dev
```

After that, create a postgres user (replace *USERNAME* with your username)

```shell
sudo -u postgres createuser USERNAME -s
psql -u USERNAME --password postgres
Password for USERNAME: 
ALTER USER postgres WITH PASSWORD 'postgres';
```
[Here](https://www.digitalocean.com/community/tutorials/como-instalar-y-utilizar-postgresql-en-ubuntu-16-04-es) and [here](https://l.facebook.com/l.php?u=https%3A%2F%2Fgorails.com%2Fsetup%2Fubuntu%2F17.04%23postgresql&h=ATM2BRxlnjNBQDUiLEsuRQMJa4aAEy1J6ANxTn2vlqvUlQmHuVbD211fS-aGY2CdK6YYYEQyFd5Lt2fxn-CJzPV5pjRUbhyHAolIXHQzGB-YpLQTMGlGVSwU0ISZdTBHEjc) you can find aditional info about Postgres installation and configuration.

### MongoDB Installation

We use version 3.4.9. You can follow [this](https://docs.mongodb.com/manual/administration/install-on-linux/) to install MongoDB, or follow the next instructions:

```shell
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6

echo "deb [ arch=amd64,arm64 ] http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list

sudo apt-get update
sudo apt-get install -y mongodb-org
```

To test your installation run the next commands, when done, check the file in /var/log/mongodb/mongod.log, it should write "[initandlisten] waiting for connections on port <port>". By default <port> should be 27017

```shell
sudo service mongodb start
sudo service mongodb stop
sudo service mongodb restart
```

To run mongo on the console use (runing each command on a different terminal)

```shell
mongod
mongo 
```

To install the mongoid gem you need to run bundle install (specified on "Running the project" section). That gem will allow you to connect the Rails project with the MongoDB. For mor information about Mongoid follow [this](https://docs.mongodb.com/mongoid/master/) link.

### Running the project

#### Gems required

After cloning the project repository, you firstly require download the installed gems. This can take a few minutes.

```shell
bundle install
```

#### Database set up

Firstly, you need use .default files as templates, and make the `config/cable.yml`, `config/database.yml` and `config/secrets.yml`

Next, you must create a new secret_key (just for security), with shell command:

`rake secret`

Then paste the key in the archive `config/secrets.yml` (replace the key from `development: secret_key_base:`)

After that, set up database and migrations

```shell
rake db:create
rake db:migrate
```

[Here](https://gist.github.com/stevenyap/7038932) you can find more information about rake db commands.

