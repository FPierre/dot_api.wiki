# OS

Ubuntu Desktop 14.04 LTS

[Download here](http://www.ubuntu.com/download/desktop)

# Packages

```bash
$ sudo add-apt-repository ppa:git-core/ppa
$ sudo apt-get update
$ sudo apt-get install git openssh curl emacs24 mariadb-server libmysqlclient-dev nodejs nginx php5-fpm php5-mysql phpmyadmin
```

During the PhpMyAdmin installation process, some information will be prompted. Hit TAB to bypass web server choice.


Install imagemagick (avatar generation)

sudo apt-get install imagemagick -y

# Git

Configure:

```bash
$ git config --global user.name "FPierre"
$ git config --global user.email "pflauder@gmail.com"
```

Create RSA key to work with Github:

```bash
$ ssh-keygen -t rsa -b 4096 -C "pflauder@gmail.com"
$ cat ~/.ssh/id_rsa.pub
```

Copy and paste the result [here](https://github.com/settings/ssh)

# Web settings

Change user:group of web folder (created by Apache during PhpMyAdmin installation):

```bash
$ sudo chown pierre:pierre /var/www
```

# PHP Processor

```bash
$ sudo nano /etc/php5/fpm/php.ini
```

Configure:

```ini
// /etc/php5/fpm/php.ini

// ...

cgi.fix_pathinfo=0

// ...
```

# PhpMyAdmin and Nginx

```bash
$ sudo ln -s /usr/share/phpmyadmin /var/www/html
$ sudo php5enmod mcrypt
$ sudo service php5-fpm restart
```

Update the default vHost in this folder:

```bash
$ sudo nano /etc/nginx/sites-available/default
```

```bash
# /etc/nginx/sites-available/default

# ...

root /var/www/html;
index index.php index.html index.htm;

# ...

location ~ \.php$ {
  #  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  #  # NOTE: You should have "cgi.fix_pathinfo = 0;" in php.ini
  # 
  #  # With php5-cgi alone:
  #  fastcgi_pass 127.0.0.1:9000;
  #  # With php5-fpm:
  fastcgi_pass unix:/var/run/php5-fpm.sock;
  fastcgi_index index.php;
  include fastcgi_params;
}

# ...
}
```

```bash
$ sudo service nginx restart
```

It's possible to access to the PhpMyAdmin login page at: http://<domain_name>/phpmyadmin/index.php

# Ruby on Rails

Install RVM:

```bash
$ command curl -sSL https://rvm.io/mpapis.asc | gpg --import -
$ \curl -sSL https://get.rvm.io | bash -s stable --ruby=2.3.0
$ source ~/.rvm/scripts/rvm
$ rvm use --default 2.3.0
```

Clone Ruby on Rails application into:

```bash
$ cd var/www
$ git clone git@github.com:<username>/<repository_name>.git
```

Bundler is require to use Gemfiles in Ruby on Rails:

```bash
$ gem install bundler
```

Before install gems of the cloned project, install the following package used by the gem rmagick: 

```bash
$ sudo apt-get install libmagickwand-dev
```

The following gem is compiled before `bundle install` command:

```bash
$ gem install mysql2 -v '0.4.3'
```

Install the gems of the cloned project (depending on the Gemfile, it may take some time):

```bash
$ bundle install
```

# Nginx

Désactive server_tokens dans /etc/nginx/nginx.conf (affichage de la version de Nginx):   
# server_tokens off;

[Tutorial](http://ruby-journal.com/how-to-setup-rails-app-with-puma-and-nginx/)

TODO : conf. définitive du vHost

mkdir /var/www/dot_api/tmp/sockets
mkdir /var/www/dot_api/tmp/pids
touch /var/www/dot_api/tmp/sockets/puma.sock
touch /var/www/dot_api/tmp/pids/puma.pid

```bash
upstream dot_api_puma {
  // server unix:///tmp/dot_api.sock;
  server unix:///var/www/dot_api/tmp/sockets/puma.sock;
}

server {
  listen 80;
  server_name dot-api.fpierre.ovh;
  root /var/www/dot_api/public;

  access_log /var/log/nginx/dot_api.access.log;
  error_log /var/log/nginx/dot_api.error.log info;

#  location ^~ /assets/ {
#    gzip_static on;
#    expires max;
#    add_header Cache-Control public;
#  }

  try_files $uri/index.html $uri @dot_api_puma;

  location @dot_api_puma {
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_redirect off;

    proxy_pass http://dot_api_puma;
  }

  # location / {
  #   proxy_pass http://puma;
  #   proxy_set_header Host $host;
  #   proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  # }

  #error_page 500 502 503 504 /500.html;
  #client_max_body_size 10M;
  #keepalive_timeout 10;
}
```


TODO : déplacer le socket dans le projet ?

```bash
$ touch /tmp/kyu_api.sock
$ sudo chown pierre:pierre /tmp/kyu_api.sock
```

Dans le répertoire racine du projet:

```bash
$ bundle exec puma -e production -b unix:///tmp/kyu_api.sock
```





Tutorial : [lien](http://luugiathuy.com/2014/11/setup-nginx-puma-on-ubuntu/)

Lancer Puma en daemon :

```bash
$ cd /var/www/dot_api
$ bundle exec puma -e production -d -b unix:///tmp/dot_api.sock
```

Vérifier que Puma tourne :

```bash
$ ps -aux | grep puma
```

Stopper Puma :

```bash
$ kill -s SIGTERM `cat /tmp/puma.pid`
```

# Sidekiq

https://www.digitalocean.com/community/tutorials/how-to-configure-a-redis-cluster-on-ubuntu-14-04

```bash
$ bundle exec sidekiq
```