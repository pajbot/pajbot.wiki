# **Installation Guide for pajbot - Bot**
The instructions below are tested on **Ubuntu Desktop 14.04.3 LTS** and **pajbot 2.5.1** commit [#997](/pajlada/pajbot/tree/c6df8db733a977bbc281d0e1799e2d7282d531e5)

## 1. Requirements
 * [GIT](#2-install-git)
 * [MySQL 5+](#3-install-mysql-guide) (Tested with 5.6)
 * [Python3](#41-install-python-modules) (Tested with 3.4)
 * [Python3.4-venv](#4-install-python-venv-guide)
 * [Redis](#5-install-redis-quickstart) (Tested with 3.0.7)
 * [PM2](#7-run-the-bot-as-a-pm2-service-optional) (optional)

## 2. Install git
```sh
sudo apt-get install git
```
## 2.1 clone pajbot
```
git clone https://github.com/pajlada/pajbot.git
```
__or__ if you Fork it
```sh
git clone https://github.com/YOUR-USERNAME/pajbot.git
cd pajbot
git remote add upstream https://github.com/pajlada/pajbot.git
```

## 3. Install MySQL [(Guide)](http://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/)
```
sudo apt-get install mysql-server
```
## 3.1 Setup a MySQL user
__3.1.1__ Open up the MySQL Terminal as root by typing<br/>`mysql -u root -p`<br/>
__3.1.2__ In the MySQL terminal, create a database for the bot:<br/>`CREATE DATABASE pajbot CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`<br/>
__3.1.3__ Again in the MySQL terminal, create our user and grant it all privileges on the newly created database:<br/>`GRANT ALL PRIVILEGES ON pajbot.* TO 'pajbot'@'localhost' IDENTIFIED BY 'password';`<br/>
__3.1.4__ Log out from MySQL<br/>`exit`

## 4. Install Python venv [(Guide)](https://docs.python.org/3.4/library/venv.html)
```
sudo apt-get install python3.4-venv python3-dev
```

__4.0.1__ go into the folder where __pajbot__ is<br/>
`cd pajbot`<br/>
__4.0.2__ Install a __virtual environment__ for the folder, we call it  __myvenv__<br/>
`python3 -m venv myvenv`<br/>
__4.0.3__ Start venv<br/>
`source myvenv/bin/activate`<br/>
![myvenv](http://i.imgur.com/YKycqkB.png)<br/>

## 4.1 Install Python Modules
__4.1.1__ Update pip
```sh
pip install pip --upgrade
```
### __4.1.2__ configure __[pip-requirements.txt](/pajlada/pajbot/blob/master/pip-requirements.txt)__
remove the # if you want use the pip module<br/>

### __4.2.2.1__ If you use the __websocket__ (pyopenssl)
```sh
sudo apt-get install libssl-dev libffi-dev
```

### __4.2.2.2__ If you use __pillow__ [(Guide)](http://pillow.readthedocs.org/en/3.0.x/installation.html#linux-installation)<br/>
*for __Ubuntu 14.04 LTS__*<br/>
```bs
sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk
```
*Packages required for thumbnail-generation* (tested on __Debian 8__)  
```bs
sudo apt-get install pkg-config libavcodec-dev libavdevice-dev libavutil-dev libswscale-dev libavresample-dev
```

### __4.2.3__ Now you can install the pip modules<br/>
```sh
pip install -r pip-requirements.txt
```

## 5. Install redis [(Quickstart)](http://redis.io/topics/quickstart)
```sh
sudo add-apt-repository ppa:chris-lea/redis-server
sudo apt-get update
sudo apt-get install redis-server
```
 
## 6. Setup the bot
__6.1__ Create a config file according to the specifications in [[wiki|Config-File]] and save it in the root folder.<br/>
__6.2__ Start the bot by typing `./main.py` in the root folder.<br/>
![main](http://i.imgur.com/elFJd2J.png)<br/>
__6.2.1__ __Important__ you need always __(venv)__ to run the bot or to update pip modules.<br/>
__6.2.1.1__ Start venv `source myvenv/bin/activate`<br/>
![venv-start](http://i.imgur.com/YKycqkB.png)<br/>
__6.2.1.2__ Stop venv`deactivate`<br/>
![venv-end](http://i.imgur.com/pNwMt8e.png)<br/>

## 7. Run the bot as a PM2 service (optional)
__7.1__ Install PM2 `sudo npm install -g pm2`<br/>
__7.2__ Create a PM2 service that runs the bot `pm2 start main.py --name="NAME_OF_BOT" --output="/path/to/output.log" --error="/path/to/error.out" --merge-logs -- --config /path/to/config.ini`

## 8. Install the website
You should install the website to use all features from pajbot. Here is a [[Guide|Installation-Website]]