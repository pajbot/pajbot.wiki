# **Installation Guide for pajbot**
>The instructions below are tested with **pajbot 2.7.4** (commit [#1387](/pajlada/pajbot/tree/2220298035946812d164fdc0b163d721b545631d))
> - **Ubuntu 14.04.4 LTS** **no guide for uWSGI and nginx*
> - **Ubuntu 15.10**
> - **Debian 8.3**

### __Default-Guide Setup__
*(make sure to change them, if you use a different setup)*
> - Log Folder = /var/log/pajbot
> - Project config = /srv/pajbot/configs/pajbot.ini
> - Project Folder = /srv/pajbot
> - OS group = www-data
> - OS user = ubuntu
> - Text-Editor = subl

### Requirements
| pajbot | Required | Tested Version |
| ---------- | :------: | :------: |
| [GIT](#2-git) | __Yes__ | 2.5.0 |
| [gulp](#9-gulp-guide)  | __Yes__ | CLI 1.2.1 |
| [MySQL](#3-mysql-guide) | __Yes__ | 5.6 |
| [nginx](#14-nginx-optional) | No | 1.9.14 |
| [Node](#7-node-guide)  | __Yes__ | 5.10.1 | 
| [NPM](#8-npm-guide)  | __Yes__ | 3.8.6 | 
| [PM2](#12-pm2-guide-optional)  | No | 1.1.1 | 
| [Python](#4-python-requirements) | __Yes__ | 3.4 |
| [Redis](#5-redis-server-quickstart) | __Yes__ | 3.0.7 |
| [uWSGI](#13-uwsgi-guide-optional) | No | 2.0.12 |

If you stuck at some point,
checkout this [**video**](https://youtu.be/BJmr1ETRA60).


## 1. Create a Project Folder
```sh
# Debian (Allow the user ubuntu, to execute sudo)
su
adduser ubuntu sudo
exit

# You maybe need to restart Debian
```

```sh
# create a folder for pajbot in /srv/
sudo mkdir /srv/pajbot
sudo chown ubuntu:www-data /srv/pajbot
cd /srv/pajbot
```

## 2. GIT
```sh
# Install git
sudo apt-get install git
```
### clone pajbot
```sh
# in /srv/pajbot
git clone https://github.com/pajlada/pajbot.git .
```
__or__ if you Fork it
```sh
# in /srv/pajbot
git clone https://github.com/YOUR-USERNAME/pajbot.git .
git remote add upstream https://github.com/pajlada/pajbot.git
```

## 3. MySQL [(Guide)](http://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/)
### Install MySQL
```sh
sudo apt-get install mysql-server
```
### Login to MySQL & Create a MySQL Database
```sh
mysql -u root -p

CREATE DATABASE pajbot CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON pajbot.* TO 'pajbot'@'localhost' IDENTIFIED BY 'password';

exit
```

## 4. Python Requirements
### __4.1.1__ For Python venv [(Guide)](https://docs.python.org/3.4/library/venv.html)
```
sudo apt-get install python3.4-venv python3-dev
```
### __4.1.2__ For __cryptography__ module [(Guide)](https://cryptography.io/en/latest/installation/#building-cryptography-on-linux)
```sh
sudo apt-get install build-essential libssl-dev libffi-dev python-dev
```

### __4.1.3__ For __pillow__ module [(Guide)](http://pillow.readthedocs.org/en/3.0.x/installation.html#linux-installation)
```bash
# Ubuntu 14.04 LTS, Ubuntu 15.10, Debian 8
sudo apt-get install libtiff5-dev zlib1g-dev \
    libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev \
    python-tk python3-tk
```
<b>and</b>
```sh
# Ubuntu 14.04 LTS, Ubuntu 15.10,
sudo apt-get install libjpeg8-dev 
# Debian 8
sudo apt-get install libjpeg62-turbo-dev
```

### __4.1.4__ For __PyAV__ module [(Guide)](http://mikeboers.github.io/PyAV/installation.html#installation)
*Packages required for thumbnail-generation*
```sh
sudo apt-get install \
    libavformat-dev libavcodec-dev libavdevice-dev \
    libavutil-dev libswscale-dev libavresample-dev \
    libavformat-dev
```

***

## 4.2 Install a __virtual environment__
_remove the # if you want to use the pip module_
### configure __[pip-requirements.txt](/pajlada/pajbot/blob/master/pip-requirements.txt)__

```sh
# in /srv/pajbot
./install/venvinstall.sh
```

## 5. Redis-server [(Quickstart)](http://redis.io/topics/quickstart)
### Debian 8 Jessie [(Guide)](https://www.dotdeb.org/instructions/)
```sh
# add these two lines to your /etc/apt/sources.list file
deb http://packages.dotdeb.org jessie all
deb-src http://packages.dotdeb.org jessie all

wget https://www.dotdeb.org/dotdeb.gpg
sudo apt-key add dotdeb.gpg

sudo apt-get update
sudo apt-get install redis-server
```
### Ubuntu 15.10
```sh
sudo add-apt-repository ppa:chris-lea/redis-server
sudo apt-get update
sudo apt-get install redis-server
```

## 6. RUN pajbot - Bot
__6.1__ Create a config file according to the specifications in [[wiki|Config-File]] and save it in __configs/pajbot.ini__<br/>
```sh
# Start myvenv
source myvenv/bin/activate
# Start the bot
./main.py
# or if your config file is in configs/pajbot.ini
./main.py --config configs/pajbot.ini
```

## 7. NODE [(Guide)](/nodesource/distributions#installation-instructions)
### Install 
```sh
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
sudo apt-get install -y nodejs
```
## 8. NPM [(Guide)](https://docs.npmjs.com/getting-started/installing-node#updating-npm)
### Update
Node comes with npm installed so you should have a version of npm.<br/>
However, npm gets updated more frequently than Node does, so you'll want to make sure it's the latest version.
```sh
sudo npm install npm -g
```

## 9. gulp [(Guide)](/gulpjs/gulp/blob/master/docs/getting-started.md#getting-started)
### Install
```sh
sudo npm install --global gulp-cli
```
## 10. RUN NPM
```sh
# in /srv/pajbot
npm install
```
### Semantic Install
![semantic](http://i.imgur.com/Lm5vuGF.png)<br/>
### gulp build
```sh
# in /srv/pajbot
./install/gulpbuild.sh
```

## 11. RUN pajbot - website
```sh
# Start myvenv
source myvenv/bin/activate
# Start the website
./app.py
# or if your config file is in configs/pajbot.ini
./app.py --config configs/pajbot.ini
```

## 12. PM2 [(Guide)](/Unitech/pm2) (optional)
### Install
```bash
sudo npm install pm2 -g
```
### Create a log folder
```sh
sudo mkdir /var/log/pajbot
sudo chown ubuntu:www-data /var/log/pajbot
```
### Run PM2
```sh
# Start myvenv
source myvenv/bin/activate

./startbot.sh pajbot
```

## 13. uWSGI [(Guide)](http://uwsgi-docs.readthedocs.org/en/latest/WSGIquickstart.html) (optional)
(This Guide for uWSGI doesn't work for Ubuntu 14.04)
### Install
```sh
# Start myvenv
source myvenv/bin/activate
# Install uWSGI
pip install uwsgi
```
### uWSGI config
- [Example](https://gist.github.com/Nacht123/1b061fe862e72a08ead2#file-pajbot-ini) for /srv/pajbot/__pajbot.ini__
- [Example](https://gist.github.com/Nacht123/1b061fe862e72a08ead2#file-uwsgi-pajbot-service) for /etc/systemd/system/__uwsgi.pajbot.service__

```sh
# Create a uWSGI config file
subl /srv/pajbot/uwsgiconfigs/pajbot.ini
# Create a uwsgi service file
sudo subl /etc/systemd/system/uwsgi.pajbot.service
# Start uWSGI service
sudo systemctl enable uwsgi.pajbot.service
sudo systemctl start uwsgi.pajbot.service
```

## 14. Nginx (optional)
### Install Mainline version 1.9.14 [(Guide)](http://nginx.org/en/linux_packages.html#mainline)
*You can use a different Version, but i tested it with 1.9.14*
```sh
wget http://nginx.org/keys/nginx_signing.key
sudo apt-key add nginx_signing.key
rm nginx_signing.key

# change this file
sudo subl /etc/apt/sources.list
```

>*__for Debian 8.4 Jessie /etc/apt/sources.list file__*<br/>
>deb http://nginx.org/packages/mainline/debian/ jessie nginx<br/>
>deb-src http://nginx.org/packages/mainline/debian/ jessie nginx


>*__for Ubuntu 15.10 Wily /etc/apt/sources.list file__*<br/>
>deb http://nginx.org/packages/mainline/ubuntu/ wily nginx<br/>
>deb-src http://nginx.org/packages/mainline/ubuntu/ wily nginx

```
sudo apt-get update
sudo apt-get install nginx
```

***

### Nginx config [(Guide)](http://nginx.org/en/docs/beginners_guide.html)
You can use this [Example](https://gist.github.com/Nacht123/c0ca93aa57d39cccee43), to run it.<br/>
*Change and update the config for your own domain settings.*

```sh
sudo subl /etc/nginx/conf.d/default.conf
```
<hr/>
## 15. GO (optional)
### Ubuntu [(Guide)](/golang/go/wiki/Ubuntu)
```sh
sudo add-apt-repository ppa:ubuntu-lxc/lxd-stable
sudo apt-get update
sudo apt-get install golang
```
### Debian
```sh
sudo apt-get install golang
```
<hr/>
### 
```sh
mkdir $HOME/go
export GOPATH=$HOME/go
```
## 16. Relaybroker (optional)

```sh
# in /srv
git clone https://github.com/gempir/relaybroker.git
cd relaybroker/
```

### configure `config.example` and rename it to `config.go`

```sh
go get
go build
```

### configure your `config` file from pajbot
```ini
[main]
;if you want to use https://github.com/gempir/relaybroker
relay_host = 127.0.0.1:7353
relay_password = test
```

### Start Relaybroker
```sh
./relaybroker
# If you use PM2
pm2 start ./relaybroker --output="/var/log/pajbot/relaybroker.log" --error="/var/log/pajbot/relaybroker.err"
```