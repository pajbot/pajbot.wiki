# Installation Guide for Tyggbot - Website
The instructions below are tested on **Ubuntu Desktop 14.04.3 LTS**

> This guide was tested on a new **fresh installed** server, 
don't run any commands on an already running server **if you don't know** what the commands doing!

[Here is a demo link.](https://paj.pajlada.se/)   


### Requirements
 * Tyggbot - [Install first the bot and run it for a first time](https://github.com/pajlada/tyggbot/wiki/Installation-Bot)
 * MySQL 5+ (Tested with 5.6)
 * Python 3 (Tested with 3.4)
 * NPM (Tested with 3.3.6)
 * Node (Tested with 5.0.0)

## Install npm & nodejs-legacy

```bash
sudo apt-get install npm
sudo apt-get install nodejs-legacy
sudo npm install gulp -g
```
_make sure that **semantic.json** doesn't get overwritten_

* 1. `sudo npm install .`

wait until it finished ...


* 2. **Yes**

![yes](http://i.imgur.com/qD31StO.png)


* 3. **Automatic**

![automatic](http://i.imgur.com/DT6JFwP.png)


* 4. **Yes**

![yes](http://i.imgur.com/VlcPonq.png)


* 5. Type **static/** and press enter

![static](http://i.imgur.com/eXqiCcm.png)


**IMPORTANT** check your **semantic.json**, it could be overwritten.

_if it is overwritten, change it back to the github version_

* 6. use this commands and you will not get any errors :+1: 
```bash
sudo npm install gulp -g
sudo npm cache clean -f
sudo npm install -g n
sudo n stable
```

* 7. `cd static`
* 8. `gulp build`

## Set up the website
1. Change your config file according to the specifications in [wiki](https://github.com/pajlada/tyggbot/wiki/Config-File) and save it.
2. Start the website by typing `./app.py` in the root folder.


## Default Bot Links 

**website**

http://localhost:2325/


**clr overlay**

http://localhost:2325/clr/overlay/12345


**web socket**

http://localhost:2330/

wss://localhost:2330/ 