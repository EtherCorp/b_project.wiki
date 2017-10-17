# Development environment

In order to develop correctly and make teamworking easier, we use a specific enviroment, under a Debian based OS, like Ubuntu or Elementary OS. If you want to contribute, please follow these instructions.

## To be installed 

 + API
   - A Ruby Version Manager (i.e. RVM)
   - Ruby 2.4.2 
   - Differents Ruby gems 
   - A relational database (PosgreSQL)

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

