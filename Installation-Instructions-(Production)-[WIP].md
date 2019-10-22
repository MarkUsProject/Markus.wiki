The following are instructions to set up a production server for MarkUs. Note that these instructions assuming that you are setting up MarkUs on a new server without any dependencies pre-installed.

The following steps are for installation on a machine running Ubuntu 18.04, some changes may be required if installing on other operating systems.

## Server Setup Steps (should be run as superuser):

```bash
sudo su
```

##### 1. create a user to run the MarkUs server and setup .ssh files

```bash
adduser markusserver
```

- in this installation script we have chosen to create a user named `markusserver` but you can choose any name you wish.

##### 2. install (most) package dependencies

```bash
apt-get update
apt-get install build-essential \
				libv8-dev \
				ruby-svn \
				ghostscript \
				imagemagick \
				libmagickwand-dev \
				redis-server \
				cmake \
				libssh2-1-dev \
				libaprutil1-dev \
				swig \
				graphviz \
				git \
				postgresql \
				postgresql-client \
				postgresql-contrib \
				libpq-dev \
				apache2 \
				ruby2.5 \
				ruby2.5-dev
```

##### 3. install bundler

```bash
gem update --system
update-alternatives --config ruby
update-alternatives --config gem
gem install bundler
```

##### 4. install [node](https://nodejs.org)

```bash
curl -sL https://deb.nodesource.com/setup_9.x | bash -
apt-get install nodejs
```

##### 5. install [yarn](https://yarnpkg.com)

```bash
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | tee /etc/apt/sources.list.d/yarn.list
apt-get update && apt-get install yarn
```

##### 6. install [python3.7](https://www.python.org)

```bash
add-apt-repository ppa:deadsnakes/ppa
apt-get update
apt-get install python3.7 python3-pip python3.7-venv
```

##### 7. configure imagemagick policy file to read PDFs

```bash
sed -ri 's/(rights=")none("\s+pattern="PDF")/\1read\2/' /etc/ImageMagick-6/policy.xml
```

##### 8. configure local timezone settings (replace with your timezone as needed)

```bash
rm -f /etc/localtime
ln -s /usr/share/zoneinfo/US/Eastern /etc/localtime
```

##### 9. setup the postgres database

- open the file at `/etc/postgresql/10/main/pg_hba.conf` and replace the line:

```
local 	all		all		peer
```

with

```
local 	all		all		md5
```

- choose a strong password for your server user and remember it for later
- as the `postgres` user run the following (replace `'password'` with your chosen password):

```bash
sudo -u postgres psql -U postgres -d postgres -c "create role markus createdb login password 'password';"
```

- restart the postgres service

```bash
/etc/init.d/postgresql restart
```

## MarkUs Instance Installation Steps (should be run as the markusserver user)

```bash
sudo su markusserver
```

The steps below describe how to install a single MarkUs instance (for one course). If installing multiple instance, please note that each instance will require it's own database and own relative url root (see steps below for details).

##### 1. download MarkUs source code from git

Right now, the current production branch is 1.8.0:

```bash
git clone --single-branch --branch 1.8.0 https://github.com/MarkUsProject/Markus.git
```

##### 2. change directory to the Markus code root directory

```bash
cd Markus
```

##### 3. create python virtual environment and download required packages

```bash
python3.7 -m venv lib/scanner/venv
source lib/scanner/venv/bin/activate
pip install -r lib/scanner/requirements.txt
deactivate
```

##### 4. store postgres password in database.yml file

```bash
cp config/database.yml.postgresql config/database.yml

```

- edit the config/database.yml file so that the `production` block looks like the example below except with `[password]` replaced with the password for the markus postgres user you set in the [postgres step above](#9-setup-the-postgres-database) and that `[database_name]` is replaced with a unique database name. 

```yml
production:
  adapter: postgresql
  encoding: unicode
  database: [database_name]
  username: markus
  password: [password]
```

- since this file now contains a password it is highly recommended that you change the permissions on this file to:

```bash
chmod u=rw,g=,o= config/database.yml
```

##### 5. Set a unique relative url root for this MarkUs instance

- in this example, we will use the relative url root `/csc108` as an example
- edit the `config/environments/production.rb` file and uncomment the line that contains:

```ruby
  # config.action_controller.relative_url_root = '/instance0'
```

and set it to our chosen relative url root

```ruby
  config.action_controller.relative_url_root = '/csc108'
```

Remember this relative url root for later.

At this point you may want to change some of the other settings in this file. Each configurable setting is documented in this file. 

If you are running multiple MarkUs instances on the same machine, we also recommend making sure that all queue names are unique to each instance. For example, all setting in this file that contain `QUEUE` in their name should be updated so that two instances do not send background jobs to the same queues. By default, all background jobs are sent to a queue named `CSC108`.

_IMPORTANT_: 

MarkUs relies on external user authentication. Please read the documentation above the `VALIDATE_FILE` and `VALIDATE_IP` configuration options in the `config/environments/production.rb` and specify a path to your own script to perform validations for user access. 

##### 6. Install gems and yarn packages

```bash
bundle config libv8 -- --with-system-v8
bundle config github.https true
bundle install --deployment --without development test offline mysql sqlite
yarn install
```

##### 7. Precompile the rails static assets

Note that you should replace `/csc108` with the relative url root you chose in [step 5](#5-set-a-unique-relative-url-root-for-this-markus-instance)

```bash
RAILS_RELATIVE_URL_ROOT=/csc108 RAILS_ENV=production bundle exec rails assets:precompile
mkdir public/javascripts
RAILS_RELATIVE_URL_ROOT=/csc108 RAILS_ENV=production bundle exec rails i18n:js:export
```

##### 8. Set up Apache server

MarkUs shouldn't require any special Apache server setup and how to set up an Apache server is beyond the scope of these instructions.

Here is an example of how you might want to set the `ProxyPass` and `ProxyPassReverse` settings for a MarkUs instance running with a relative url root of `/csc108` and on port `5000`:

```
ProxyPass /csc108 http://localhost:5000/csc108
ProxyPassReverse /csc108 http://localhost:5000/csc108
```

## Autotester Installation Steps

The MarkUs autotester should be run either on a different server than the MarkUs web server.

We recommend that this server also be running Ubuntu 18.04

##### 1. download MarkUs autotester source code from git

Right now, the current production branch is 1.8.0:

```bash
git clone --single-branch --branch 1.8.0 https://github.com/MarkUsProject/markus-autotesting.git
```

##### 2. edit the configuration file 

Edit the configuration file `markus-autotesting/server/config.py`. Most options you can leave as their defaults but it is recommended to change the following settings:

- `WORKSPACE_DIR` : Change this to an absolute path to an empty directory somewhere on the server. This directory will be used as a workspace and will contain all files associated with the autotester. 
- `SERVER_USER` : The name of a user that will be responsible for running the autotester server code. This user does not need to exist just yet since they will be created in a subsequent step.
- `WORKER_USERS` : A string representing the names of users who will be responsible for running the test code itself. These users do not need to exist just yet since they will be created in a subsequent step. The number of users specified here indicates the number of tests that the autotester can run in parallel. 


##### 3. install the autotester (should be run as a user with sudo permissions)

```bash
sudo apt-get upgrade
sudo add-apt-repository ppa:deadsnakes/ppa  # we require python 3.7
./markus-autotesting/server/bin/install.sh
```

##### 4. install the testers you intend to use

For a full list of available testers see the MarkUs autotesting [README](https://github.com/MarkUsProject/markus-autotesting/blob/master/README.md)

Each tester you would like to use should be installed at this point. For example, if you would like to install the `custom`, `java` and `python` testers you would run:

```bash
./markus-autotesting/testers/testers/custom/bin/install.sh
./markus-autotesting/testers/testers/java/bin/install.sh
./markus-autotesting/testers/testers/py/bin/install.sh
```

##### 5. connect MarkUs to the autotester

All of the instructions below assume that the user running MarkUs is named `markusserver` and the user running the autotester server code (the one specified as the `SERVER_USER` config option above) is named `autotestserver` and that the hostname of the server hosting the autotesting code is `autotest.markus.example.edu`. 

Of course, adjust the instructions below to accomodate the actual user names and hostname that you will be using. 

- make sure that the `markusserver` user can ssh to the server hosting the autotester as the `autotestserver` user by sharing `markusserver`'s public key (see [the tutorial here](https://linuxize.com/post/how-to-set-up-ssh-keys-on-ubuntu-1804/) if you are unsure how to do this)

- make sure that the `markusserver` user can rsync to the the server hosting the autotester. This may require some firewall adjustments.

- on the MarkUs web server edit the `config/environments/production.rb` (see above) to set the following variables:

```
...
AUTOTEST_SERVER_HOST = 'autotest.markus.example.edu'
AUTOTEST_SERVER_USERNAME = 'autotestserver'
...
```
