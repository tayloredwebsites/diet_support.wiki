
# Developer Installation Instructions

## Installation of rails basically following the standard gorails.com instructions specifically for Ubuntu 22.04

see: [gorails instructions for Ubuntu 22.04 desktop](https://gorails.com/setup/ubuntu/22.04)


### First, install various libraries needed for setup

    sudo -i
    apt-get update
    apt-get install git-core zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev
    exit

### Next, install asdf to manage both ruby and node versions

    git clone https://github.com/excid3/asdf.git ~/.asdf
    echo '. "$HOME/.asdf/asdf.sh"' >> ~/.bashrc
    echo '. "$HOME/.asdf/completions/asdf.bash"' >> ~/.bashrc
    echo 'legacy_version_file = yes' >> ~/.asdfrc
    echo 'export EDITOR="code --wait"' >> ~/.bashrc
    exec $SHELL
    cat ~/.asdfrc
      # it should show: legacy_version_file = yes
    asdf --version
      # it should show: v0.14.0-23f4ce5
    asdf plugin add ruby
    asdf plugin add nodejs
    asdf install ruby 3.3.0
    asdf global ruby 3.3.0
    which ruby
      # it should show: ~/.asdf/shims/ruby

############################################################
# update ruby gems
~$ gem update --system
  Ruby Interactive (ri) documentation was installed. ri is kind of like man 
  pages for Ruby libraries. You may access it like this:
    ri Classname
    ri Classname.class_method
    ri Classname#instance_method

############################################################
# install node 
~$ asdf install nodejs 20.11.0
~$ asdf global nodejs 20.11.0
~$ which node
  /home/dave/.asdf/shims/node
~$ node -v
  v20.11.0
~$ npm install -g yarn
  npm notice New minor version of npm available! 10.2.4 -> 10.5.0
  npm notice Changelog: https://github.com/npm/cli/releases/tag/v10.5.0
  npm notice Run npm install -g npm@10.5.0 to update!

############################################################
# Install npm
~$ npm install -g npm@10.5.0

############################################################
# make sure we have git installed (comes with Ubuntu?)
~$ git --version
  git version 2.34.1

############################################################
# set up global setting for git, including the log-list alias
~$ git config --global user.name "Dave Taylor"
~$ git config --global user.email tayloredwebsites@me.com
~$ git config --global core.editor vi
~$ git config --global alias.log-list 'log --date=iso --graph --pretty=tformat:"%ad, %h, %s" -n 10 --date=local'
~$ git config --global --list
  user.name=Dave Taylor
  user.email=tayloredwebsites@me.com
  core.editor=vi
  alias.log-list=log --date=iso --graph --pretty=tformat:"%ad, %h, %s" -n 10 --date=local

############################################################
# create a public/private key pair (to securely communicate with github), if not there already
~$ ls -al ~/.ssh
  total 10
  drwx------  2 dave dave  2 Mar 27 19:18 .
  drwxr-x--- 26 dave dave 38 Mar 31 16:11 ..
~$ ssh-keygen -t ed25519 -C "tayloredwebsites@me.com"
  Generating public/private ed25519 key pair.
  Enter file in which to save the key (/home/dave/.ssh/id_ed25519): 
~$ cat ~/.ssh/id_ed25519.pub
https://github.com/settings/keys
  # give a title
  # enter the public key just listed

############################################################
# attach your computer's public key to my github account
~$ ssh -T git@github.com
  The authenticity of host 'github.com (140.82.114.4)' can't be established.
  ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
  This key is not known by any other names
  Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
  Warning: Permanently added 'github.com' (ED25519) to the list of known hosts.
  Hi tayloredwebsites! You've successfully authenticated, but GitHub does not provide shell access.

############################################################
# install the version of rails needed for the project
~$ gem install rails -v 7.1.3
~$ rails -v
  Rails 7.1.3

############################################################
# install postgresql and the dev library
~$ sudo apt install postgresql libpq-dev

############################################################
# make sure the postgresql service is running and enabled
~$ systemctl status postgresql

############################################################
# Create super user (name) in postgres to match my username
~$ sudo -u postgres createuser dave -s
  could not change directory to "/home/dave": Permission denied

############################################################
# confirm we can open up psql for the postgres system database as my user (with no errors)
~$ psql postgres

############################################################
# set up the development database and the user who will be the owner of the database.
# Note: we are using a password of password, since the development environment is not exposed to the internet.
create database glycemic_development;
  CREATE DATABASE
create user glycemic_development with encrypted password 'password';
  CREATE ROLE
alter user glycemic_development CREATEDB;
  ALTER ROLE
alter database glycemic_development owner to glycemic_development;
  ALTER DATABASE

############################################################
# set up test database and the user who will be the owner of the database.
# Note: we are using a password of password, since the test environment is not exposed to the internet.
create database glycemic_test;
  CREATE DATABASE
create user glycemic_test with encrypted password 'password';
  CREATE ROLE
alter user glycemic_test CREATEDB;
  ALTER ROLE
alter database glycemic_test owner to glycemic_test;
  ALTER DATABASE

############################################################
# confirm databases set up properly, with the owner of the databases matches the database name (by convention):
=# \list
                                             List of databases
         Name         |        Owner         | Encoding |   Collate   |    Ctype    |   Access privileges   
----------------------+----------------------+----------+-------------+-------------+-----------------------
 glycemic_development | glycemic_development | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 glycemic_test        | glycemic_test        | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 postgres             | postgres             | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 template0            | postgres             | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
                      |                      |          |             |             | postgres=CTc/postgres
 template1            | postgres             | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
                      |                      |          |             |             | postgres=CTc/postgres
(5 rows)

# exit psql
\q

############################################################
# install ruby needed for DietSupport (originally glycemic)
$ asdf install ruby 3.1.3
  ...
  ==> Installed ruby-3.1.3 to /home/dave/.asdf/installs/ruby/3.1.3
  asdf: Warn: You have configured asdf to preserve downloaded files (with always_keep_download=yes or --keep-download). But
  asdf: Warn: the current plugin (ruby) does not support that. Downloaded files will not be preserved.

############################################################
# install the gems needed for DietSupport
$ bundle install
  Bundler 2.3.26 is running, but your lockfile was generated with 2.4.3. Installing Bundler 2.4.3 and restarting using that version.
  ...
  Bundle complete! 27 Gemfile dependencies, 102 gems now installed.
  Use `bundle info [gemname]` to see where a bundled gem is installed.
  Post-install message from rubyzip:
  RubyZip 3.0 is coming!
  **********************
  The public API of some Rubyzip classes has been modernized to use named
  parameters for optional arguments. Please check your usage of the
  following classes:
    * `Zip::File`
    * `Zip::Entry`
    * `Zip::InputStream`
    * `Zip::OutputStream`
  Please ensure that your Gemfiles and .gemspecs are suitably restrictive
  to avoid an unexpected breakage when 3.0 is released (e.g. ~> 2.3.0).
  See https://github.com/rubyzip/rubyzip for details. The Changelog also
  lists other enhancements and bugfixes that have been implemented since
  version 2.3.0.


############################################################
# TODO: update rubyzip version requirements to:
#  gem 'rubyzip', '~>2.3.0'


############################################################
# let rails create and populate databases
bin/rails db:reset
  Dropped database 'glycemic_development'
    (13.9ms)  DROP DATABASE IF EXISTS "glycemic_test"
  Dropped database 'glycemic_test'
    (39.4ms)  CREATE DATABASE "glycemic_development" ENCODING = 'unicode'
  Created database 'glycemic_development'
    (34.1ms)  CREATE DATABASE "glycemic_test" ENCODING = 'unicode'
  Created database 'glycemic_test'

############################################################
# confirm migrations are up to date:
bin/rails db:migrate:status
  ...
  Status   Migration ID    Migration Name
  --------------------------------------------------
    up     20230422165418  Start over

############################################################
# run tests
bin/rails test test
  (changed _url to _path throughout the app)


############################################################
# rebuild app from csv files.




