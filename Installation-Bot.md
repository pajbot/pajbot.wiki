# **Installation Guide for pajbot - Bot**
The instructions below are tested on **Ubuntu Desktop 14.04.3 LTS** and **pajbot** commit [#702](/pajlada/pajbot/tree/cf18be62a3f2b9d38d5cb9e597dcdf031e3c13f4)  

> This guide was tested on a new **fresh installed** server, 

> don't run any commands on an already running server **if you don't know** what the commands doing!

### Requirements
 * [GIT](#install-git)
 * [MySQL 5+](#install-mysql) (Tested with 5.6)
 * [Python 3](#install-pip3) (Tested with 3.4)
 * PM2 (optional)
 * Virtualenv (optional)

### Install git
```bash
sudo apt-get install git
```

Open the terminal and go to the folder, where you want to install pajbot.
```bash
git clone https://github.com/pajlada/pajbot.git
```


### Install mysql
```bash
sudo apt-get install mysql-server
```

### Install pip3
Download the install file for pip with wget
```bash
wget https://bootstrap.pypa.io/get-pip.py
sudo python3 get-pip.py
sudo python get-pip.py -I
```

Check the versions. It should be **7.1.2**, if not try again!
```bash
pip3 --version
pip --version
```
![pip](http://i.imgur.com/lREK1ua.png)

_if yes, you can delete the get-pip.py file now_


### Install all required python modules

Run this before
```bash
sudo apt-get install python3-dev
```

Open the terminal and go to the root folder.

> configure the file __[pip-requirements.txt](/pajlada/pajbot/blob/master/pip-requirements.txt)__


*If you want to use the __websocket__ (pyopenssl) you maybe need to install this*
```bash
sudo apt-get install libssl-dev
sudo apt-get install libffi-dev
```

*If you want to use __pillow__ you maybe need to install this*
[(pillow guide)](http://pillow.readthedocs.org/en/3.0.x/installation.html#linux-installation)

*for __Ubuntu 14.04 LTS__*

```bash
sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk
```


Now you can install the pip3 modules
```bash
sudo pip3 install -r pip-requirements.txt -I
```

### Set up a MySQL user
1. Open up the MySQL Terminal as root by typing<br/>`mysql -u root -p`
2. In the MySQL terminal, create a database for the bot:<br/>`CREATE DATABASE pajbot CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`
3. Again in the MySQL terminal, create our user and grant it all privileges on the newly created database:<br/>`GRANT ALL PRIVILEGES ON pajbot.* TO 'pajbot'@'localhost' IDENTIFIED BY 'password';`
4. `exit`

### Set up the bot
1. Create a config file according to the specifications in [[wiki|Config-File]] and save it somewhere.
2. Start the bot by typing `./main.py` in the root folder.

### Run the bot as a PM2 service (optional)
1. Install PM2 `sudo npm install -g pm2`
2. Create a PM2 service that runs the bot `pm2 start main.py --name="NAME_OF_BOT" --output="/path/to/output.log" --error="/path/to/error.out" --merge-logs -- --config /path/to/config.ini`

### Run inside a virtual environment
Installing [virtualenv](https://virtualenv.readthedocs.org/en/latest/) and creating one before installing python packages can prevent version conflicts if you have other Python projects. 