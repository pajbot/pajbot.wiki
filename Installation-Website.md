# Installation Guide for pajbot - Website
The instructions below are tested on **Ubuntu Desktop 14.04.3 LTS** and **pajbot** commit [#702](/pajlada/pajbot/tree/cf18be62a3f2b9d38d5cb9e597dcdf031e3c13f4)  

> This guide was tested on a new **fresh installed** server, 
don't run any commands on an already running server **if you don't know** what the commands doing!

[Here is a demo link.](https://paj.pajlada.se/)   


### Requirements
 * pajbot - [Install first the bot and run it for a first time](https://github.com/pajlada/pajbot/wiki/Installation-Bot)
 * MySQL 5+ (Tested with 5.6)
 * Python 3 (Tested with 3.4)
 * NPM (Tested with 3.3.6)
 * Node (Tested with 5.0.0)

## Install npm & nodejs-legacy

```bash
sudo apt-get install npm
sudo apt-get install nodejs-legacy
```
_make sure that **semantic.json** doesn't get overwritten_

* 1. `npm install`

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

go back to the root folder with
* 9. `cd ../`

run gulp build there too
* 10. `gulp build`

![static](http://i.imgur.com/3FigTZv.png)

You need this if you get an error where *base.min.css* is missing
* 10.1 `gulp minify`

*if you maybe get an error with node-sass, try this*

`npm install -g node-sass`

`npm rebuild`
## Set up the website
1. Change your config file according to the specifications in [wiki](https://github.com/pajlada/pajbot/wiki/Config-File) and save it.
2. Start the website by typing `./app.py` in the root folder.


## Default Bot Links 

**website**

http://localhost:2325/


**clr overlay**

http://localhost:2325/clr/overlay/12345


**web socket**

http://localhost:2330/

wss://localhost:2330/ 