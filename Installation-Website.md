# **Installation Guide for pajbot**
>The instructions below are tested with **pajbot 2.5.2** (commit [#1016](/pajlada/pajbot/tree/1fae605bf4312dd8414c9b780671b235e0de7152))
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
| [[gulp|Installation-Website#3-gulp-guide]]  | __Yes__ | CLI 1.2.1 |
| [MySQL](#3-mysql-guide) | __Yes__ | 5.6 |
| [[nginx|Installation-Website#7-nginx-optional]] | No | 1.9.11 |
| [[Node|Installation-Website#1-node-guide]]  | __Yes__ | 5.6.0 | 
| [[NPM|Installation-Website#2-npm-guide]]  | __Yes__ | 3.7.2 | 
| [PM2](#7-pm2-guide-optional)  | No | 1.0.1 | 
| [Python](#4-python-requirements) | __Yes__ | 3.4 |
| [Redis](#5-redis-server-quickstart) | __Yes__ | Ubuntu 3.0.7<br/>Debian 2.8.17 |
| [[uWSGI|Installation-Website#6-uwsgi-guide-optional]] | No | 2.0.12 |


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
### Login to MySQL
```sh
# Open the MySQL Terminal as root by typing
mysql -u root -p
```
### Create a MySQL Database
```sh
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
# Ubuntu 14.04 / 15.10 and Debian 8
# General dependencies
sudo apt-get install python-dev pkg-config

# Library components
sudo apt-get install \
    libavformat-dev libavcodec-dev libavdevice-dev \
    libavutil-dev libswscale-dev libavresample-dev
```

***

## 4.2 Install a __virtual environment__
```sh
# in /srv/pajbot
pyvenv-3.4 myvenv
```
### configure __[pip-requirements.txt](/pajlada/pajbot/blob/master/pip-requirements.txt)__
remove the # if you want use the pip module<br/>

```sh
# Start venv
source myvenv/bin/activate
# update pip (optional)
pip install pip --upgrade
# install all moduels
pip install -r pip-requirements.txt
```

## 5. Redis-server [(Quickstart)](http://redis.io/topics/quickstart)
### Install
```sh
# Ubuntu (to get the latest stable version)
sudo add-apt-repository ppa:chris-lea/redis-server
sudo apt-get update

# Ubuntu 14.04 / 15.10 and Debian 8
sudo apt-get install redis-server
```
 
## 6. RUN pajbot
__6.1__ Create a config file according to the specifications in [[wiki|Config-File]] and save it in __configs/pajbot.ini__<br/>
```sh
# first make sure venv is activ
source myvenv/bin/activate
# Start the bot
./main.py
```

__Important__ you need always __myvenv__ to __run__ the bot or to __update pip__ modules.<br/>
- Start venv `source myvenv/bin/activate`<br/>
![venv-start](http://i.imgur.com/YKycqkB.png)<br/>
- Stop venv `deactivate`<br/>
![venv-end](http://i.imgur.com/pNwMt8e.png)<br/>

## 7. PM2 [(Guide)](/Unitech/pm2) (optional)
First install [[Node|Installation-Website#1-node-guide]] and [[NPM|Installation-Website#2-npm-guide]]
```bash
# Install PM2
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

pm2 start main.py --name="pajbot" --force --output="/var/log/pajbot/pajbot.log" \
    --error="/var/log/pajbot/pajbot.err" --merge-logs -- --config configs/pajbot.ini
```

## 8. Install the website
You should install the website to use all features from pajbot.<br/>
Follow this [[Guide|Installation-Website]]