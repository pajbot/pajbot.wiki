# **Installation Guide for Tyggbot - Bot**
The instructions below are tested on **Ubuntu Desktop 14.04.3 LTS** 
> This guide was tested on a new **fresh installed** server, 
don't run any commands on an already running server **if you don't know** what the commands doing!

### Requirements
 * GIT
 * MySQL 5+ (Tested with 5.6)
 * Python 3 (Tested with 3.4)
 * PM2 (optional)
 * virtualenv (optional)

### Install git
```bash
sudo apt-get install git
```

Open the terminal and go to the folder, where you want to install tyggbot.
```bash
git clone https://github.com/pajlada/tyggbot.git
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

_if you want to install the websocket (pyopenssl), you need this._
```bash
sudo apt-get install libssl-dev
sudo apt-get install libffi-dev
```

Open the terminal and go to the root folder.
```bash
sudo pip3 install -r pip-requirements.txt -I
```

### Set up a MySQL user
1. Open up the MySQL Terminal as root by typing<br/>`mysql -u root -p`
2. In the MySQL terminal, create a database for the bot:<br/>`CREATE DATABASE tyggbot CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`
3. Again in the MySQL terminal, create our user and grant it all privileges on the newly created database:<br/>`GRANT ALL PRIVILEGES ON tyggbot.* TO 'tyggbot'@'localhost' IDENTIFIED BY 'password';`
4. `exit`

### Set up the bot
1. Create a config file according to the specifications in [wiki](https://github.com/pajlada/tyggbot/wiki/Config-File) and save it somewhere.
2. Start the bot by typing `./main.py` in the root folder.

### Run the bot as a PM2 service (optional)
1. Install PM2 `sudo npm install -g pm2`
2. Create a PM2 service that runs the bot `pm2 start main.py --name="NAME_OF_BOT" --output="/path/to/output.log" --error="/path/to/error.out" --merge-logs -- --config /path/to/config.ini`

### Run inside a virtual environment
Installing [virtualenv](https://virtualenv.readthedocs.org/en/latest/) and creating one before installing python packages can prevent version conflicts if you have other Python projects. 