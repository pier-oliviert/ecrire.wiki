This tutorial uses ArchLinux x64 on DigitalOcean. While the  VPS provider but make sure you have root access to your instance as you need to have root privilege to install Ecrire. If you follow this tutorial to the letter, it should take you around 45 minutes to 1 hour to get your blog up and running from scratch.

This tutorial assumes that you know how to connect to ssh and gain access to the root user of your server. It also assumes that you can edit file in a shell environment.

## Upgrade the system, install basic packages

Now, before installing packages, you'll want to make sure your system is updated. There's been a modification of ArchLinux's internal system needs [3 steps instead of 1](https://www.archlinux.org/news/binaries-move-to-usrbin-requiring-update-intervention/).

```
# pacman -Syu --ignore filesystem,bash
# pacman -S bash
# pacman -Su
```

If everything has gone smoothly, you should have an updated system ready to host your blog! Next step is to install stuff you will need to host your blog.

```
# pacman -S git ruby postgresql nginx vim
```

## Configure and start postgresql

For ecrire to work, you need to have an instance of postgresql running. To start, you need to create a database cluster.

```
# su - postgres -c "initdb --locale en_US.UTF-8 -D '/var/lib/postgres/data'"
```

Once your cluster is created, it's time to tell systemd to enable postgresql and start it automatically.

```
# systemctl enable postgresql
# systemctl start postgresql
```

Congratulations, You have a database running! There's only one step left: To create a user and a database for ecrire.

```
su - postgres -c 'psql'
postgres=# CREATE DATABASE ecrire_prod;
postgres=# CREATE USER $user_you_want WITH PASSWORD '$user_password';
postgres=# GRANT ALL PRIVILEGES ON DATABASE ecrire_prod to $user_you_want;
postgres=# \q
```

You will have to change `$user_you_want` and `$user_password` with values you want. *You need to write them down as you will need those information later when configuring ecrire*.

## Configure Nginx

For your blog to be seen by the world, you need a server to dispatch request to rails. In this tutorial, Nginx will be the server used. You will have to edit `/etc/nginx/nginx.conf` to have the following settings.

```
worker_processes  1;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    server_names_hash_bucket_size 64;

    sendfile        on;

    keepalive_timeout  65;

    upstream rails {
         server 127.0.0.1:3000 fail_timeout=0;
    }

    server {
        listen	80;
        rewrite ^(.*) http://yourblogdomain.com$1 permanent;
    }

    server {
        listen       80;
        server_name  yourblogdomain.com;

        location / {
                root			/srv/http/ecrire/public;
                proxy_set_header	X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header Host   $http_host;
                proxy_redirect		off;
                proxy_pass		http://rails;
        }

        location ~ ^/(assets)/  {
                root /srv/http/ecrire/public;
                gzip_static on; # to serve pre-gzipped version
                expires max;
                add_header Cache-Control public;
        }
    }
}
```

You will have to replace `yourblogdomain.com` with your domain name. You will have to restart nginx to make the changes effective.

```
# systemctl restart nginx
```

## Create a user

In this scenario, you are going to create a user named `ecrire` belonging to the group *http*.

```
# useradd -m -G http ecrire
```

## Change permission for /srv/http

By default, `/srv/http` belongs to root's group and user. I prefer assigning it to the group `http` and let anyone on the group change the content of the directory.

```
# chgrp -R http /srv/http
# chmod g+w /srv/http
```

## Some $PATH need to be set

One of the thing that might gives you huge headache if you forget to do it. In `/home/ecrire`, you will have to edit `.bashrc` to include the following. **Make sure you log in as ecrire before making those changes**.

```
su - ecrire
vim ~/.bashrc
```

```
PATH="$(ruby -e 'puts Gem.user_dir')/bin:$PATH"
export GEM_HOME=$(ruby -e 'puts Gem.user_dir')
```

Once you have saved the file, reload it by typing `source ~/.bashrc` in your terminal.

This tells the system where to find gems' executable (bundle, rails, etc.) and also tell rubygems where to install the gems. By default rubygems are installed globally. Using this setting make sure that every user have their own gems installed which makes it easier to have many different version of the same gem depending on your need. You never know!

Ecrire runs on bundler as its dependency manager, it also needs thin as the production server.

```
$ gem install bundler thin
```

## Clone ecrire to /srv/http/ecrire

You will now clone ecrire as the user `ecrire`. 

```
$ cd /srv/http
$ git clone https://github.com/pothibo/ecrire.git
```

Now you will install all dependency this project has.

```
$ cd /srv/http/ecrire
$ bundle install
```

## Create local settings

You will find a file `config/settings.yml` with plenty of default settings in it. You'll have to create a new file named `config/settings.local.yml` which will contain private information about your blog that you want to keep private (like your database user and password for example).

Basically, `settings.local.yml` is used to overwrite value found in `settings.yml`. Here's how yours should look like.

```
production:
  secret_key_base: "Very long string with plenty of symbols to make sure no one can figure out what it is. If they do, they will be able to log themselves in as anyone on your blog!"
  
  database:
    username: "Your database name you set earlier"
    password: "user's password"
    name: "ecrire_prod"
  
  s3:
    bucket: "Your bucket name. Necessary if you want to use pictures in your posts."
    access_key: "You access key"
    secret_key: "Your secret key"
```

Now that you have entered your personal settings, your blog should be able to run and nginx should be able to dispatch the request properly. 

## Initialize your database

Rails need to migrate all the models to the database. Easy enough, this is done like this.

```
$ RAILS_ENV=production bundle exec rake db:migrate
```

## Compile assets

Ecrire comes with a lot of CSS and Javascript that aren't minified. It's also spread across many files. While it's useful to have those files spread out like that, it can slow down the browsing experience for the user. It can also consume more bandwidth than necessary.

For this reason, you compile the assets so ecrire will only send 1 CSS and 1 Javascript file per request.

```
$ RAILS_ENV=production bundle exec rake assets:precompile
```

You specify the `RAILS_ENV` because you want to make sure everything is compiled against production's settings.

You should now be able to start your blog by typing `bundle exec rails server`. Yet, there's still some things that needs to be taken care of before you can start writing.

## Automatic service launch with systemd

You don't want to restart your server manually when there's an outage. You want ecrire to launch automatically when the network is up on your machine. To do that, you will create a unit service for systemd. You will need to be `root` to create and start that service.

Create a new file `ecrire.service` in `/etc/systemd/system/` and use this template to create your file.

```
[Unit]                                                                                                                                                                                                                                                                                                                                                             
Description=yourblogdomain.com Thin instance
After=syslog.target network.target

[Service]
Type=simple
User=ecrire
Group=http
WorkingDirectory=/srv/http/ecrire
Environment="RAILS_ENV=production"
ExecStart=/home/ecrire/.gem/ruby/2.x.y/bin/thin start

[Install]
WantedBy=multi-user.target
```
You will have to change `/home/ecrire/.gem/ruby/2.x.y/bin/thin` to where your `thin` installation is located. 
To know where it is, you can type `which thin`.

Once this file is saved you can start your service.

```
# systemctl start ecrire
```

Systemd should say that your service is running. You now have a blog! One last step: to create a administrator for you to log in and create posts.

## Create a user

To create a user, you will have to be logged as the user `ecrire`. You can log back in to that user by typing `su - ecrire` in your shell.

Now let's create a user:

```
$ cd /srv/http/ecrire
$ RAILS_ENV=production bundle exec rails console
irb(main):001:0> User.create(email: "your@email.com", password: "yourcomplexpassword")
irb(main):002:0> exit
```

## You're done!

Phewww! Your blog should now be reachable through your browser and if you press `CTRL-L` in your browser, the admin login should appear. Entering you credentials should let you in the administration panel.

Have fun writing!