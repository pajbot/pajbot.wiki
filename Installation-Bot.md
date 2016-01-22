# **Installation Guide for pajbot - Bot**
The instructions below are tested on **Ubuntu Desktop 14.04.3 LTS** and **pajbot** commit [#890](/pajlada/pajbot/tree/49728f4a692bd43ae687adc1365a6cf0ce17bd4c)

> This guide was tested on a new **fresh installed** server,<br/>
don't run any commands on an already running server **if you don't know** what the commands are doing!

## 1. Requirements
 * [GIT](#2-github)
 * [MySQL 5+](#3-mysql) (Tested with 5.6)
 * [Virtualenv](#4-virtualenv--python)
 * [Python 3](#python-modules) (Tested with 3.4)
 * [PM2](#6-run-the-bot-as-a-pm2-service-optional) (optional)

## 2. Github
### Install git
__2.1__ `sudo apt-get install git`<br/>
### Clone pajbot from github
Open the terminal and go to the __folder__, where you want to install pajbot.<br/>
__2.2__ `git clone https://github.com/pajlada/pajbot.git`<br/><br/>
__or__ if you Fork it<br/><br/>
__2.2__ `git clone https://github.com/YOUR-USERNAME/pajbot.git`<br/>
Add a remote to update pajbot<br/>
__2.2.1__ `cd pajbot`<br/>
__2.2.2__ `git remote add upstream https://github.com/pajlada/pajbot.git`


## 3. MySQL
### Install MySQL
__3.1__ `sudo apt-get install mysql-server`

### Setup a MySQL user
__3.2.1__ Open up the MySQL Terminal as root by typing<br/>`mysql -u root -p`<br/>
__3.2.2__ In the MySQL terminal, create a database for the bot:<br/>`CREATE DATABASE pajbot CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`<br/>
__3.2.3__ Again in the MySQL terminal, create our user and grant it all privileges on the newly created database:<br/>`GRANT ALL PRIVILEGES ON pajbot.* TO 'pajbot'@'localhost' IDENTIFIED BY 'password';`<br/>
__3.2.4__ Log out from MySQL<br/>`exit`

## 4. virtualenv / python
### Install virtualenv
__4.1.1__ Install __virtualenv__ and __python3-dev__<br/>
`sudo apt-get install python-virtualenv python3-dev`<br/>

__4.1.2__ go into the folder where __pajbot__ is<br/>
`cd pajbot`<br/>
__4.1.3__ Install a __virtualenv__ for the folder, we call it  __venv__<br/>
`virtualenv -p /usr/bin/python3.4 venv`<br/>
__4.1.4__ Start venv<br/>
`source venv/bin/activate`<br/>
![venv](http://i.imgur.com/YKycqkB.png)<br/>

### Python Modules
__4.2.1__ Update pip<br/>
`pip install pip --upgrade`<br/>
![pip](http://i.imgur.com/ThPHhVI.png)<br/>

__4.2.2__ Check the version. It should be **8.0.2** for python3.4<br/>
`pip --version`<br/>
![pip-version](http://i.imgur.com/SLUGLWj.png)<br/>

__4.2.3__ configure the file __[pip-requirements.txt](/pajlada/pajbot/blob/master/pip-requirements.txt)__ , remove the # if you want use the pip module<br/>
__EXAMPLE__<br/>
if you want to use the __web python modules__<br/>
>&#35; Required for the basic features of the web interface<br/>
&#35; -r requirements/web.txt

__change__ it to
>&#35; Required for the basic features of the web interface<br/>
-r requirements/web.txt

__4.2.3.1__<br/>
*If you want to use the __websocket__ (pyopenssl) you maybe need to install this*<br/>
`sudo apt-get install libssl-dev libffi-dev`<br/>
![websocket](http://i.imgur.com/zZmH0Ea.png)<br/>
__4.2.3.2__<br/>
*If you want to use __pillow__ you maybe need to install this*
[(pillow guide)](http://pillow.readthedocs.org/en/3.0.x/installation.html#linux-installation) *for __Ubuntu 14.04 LTS__*<br/>
`sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk`<br/>
![websocket](http://i.imgur.com/GnwF0xZ.png)<br/>

__4.2.4__ Now you can install the pip modules<br/>
`pip install -r pip-requirements.txt`<br/>
![pip-requirements](http://i.imgur.com/5NnloYi.png)<br/>
if you install all pip modules, this should show up at the end of the installation.<br/>
![pip-end-install](http://i.imgur.com/VBIM5dC.png)<br/>

## 5. Setup the bot
__5.1__ Create a config file according to the specifications in [[wiki|Config-File]] and save it in the root folder.<br/>
__5.2__ Start the bot by typing `./main.py` in the root folder.<br/>
![main](http://i.imgur.com/elFJd2J.png)<br/>
__5.2.1__ __Important__ you need always __(venv)__ to run the bot or to update pip modules.<br/>
__5.2.1.1__ Start venv<br/>
`source venv/bin/activate`<br/>
![venv-start](http://i.imgur.com/YKycqkB.png)<br/>
__5.2.1.2__ Stop venv<br/>
`deactivate`<br/>
![venv-end](http://i.imgur.com/pNwMt8e.png)<br/>

## 6. Run the bot as a PM2 service (optional)
__6.1__ Install PM2 `sudo npm install -g pm2`<br/>
__6.2__ Create a PM2 service that runs the bot `pm2 start main.py --name="NAME_OF_BOT" --output="/path/to/output.log" --error="/path/to/error.out" --merge-logs -- --config /path/to/config.ini`

## 7. Install the website
You should install the website to use all features from pajbot. Here is a [[Guide|Installation-Website]]