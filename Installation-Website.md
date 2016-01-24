# Installation Guide for pajbot - Website
The instructions below are tested on **Ubuntu Desktop 14.04.3 LTS** and **pajbot** commit [#890](/pajlada/pajbot/tree/49728f4a692bd43ae687adc1365a6cf0ce17bd4c)

> This guide was tested on a new **fresh installed** server, 
don't run any commands on an already running server **if you don't know** what the commands doing!

[Here is a demo link.](https://paj.pajlada.se/)   

## 1. Requirements
 * pajbot - [Install first the bot and run it for a first time](/pajlada/pajbot/wiki/Installation-Bot)
 * NPM (Tested with 3.3.12)
 * Node (Tested with 5.4.1)

## 2. Install npm
`sudo apt-get install npm`<br/>
![npm-node](http://i.imgur.com/0S2e41K.png)

## 3. Install node **stable**
__3.1__ `sudo npm install -g n`<br/>
![gninstall](http://i.imgur.com/YjC2YqJ.png)<br/>

__3.2__ `sudo n stable`<br/>
![nstable](http://i.imgur.com/ag7CGsN.png)<br/>

__3.2.1__ check your version `node --version`<br/>
![nodev](http://i.imgur.com/a6zY9tX.png)<br/>

## 4. Install gulp as a global command
__4.4__ `sudo npm install -g gulp`<br/>
![gulp-global](http://i.imgur.com/mpN3dJ2.png)<br/>

## 5. RUN npm
__5.1__ `npm install`<br/>
wait until it finished ...<br/>

__5.1.1__ Semantic Install - Use __Express__<br/>
![express](http://i.imgur.com/ZyRHxJs.png)<br/>

__5.1.2__ Projekt folder? __Yes__<br/>
![yes](http://i.imgur.com/wmX9h9y.png)<br/>

__5.1.3__ Folder = `static/`<br/>
![static](http://i.imgur.com/GiqxrYJ.png)<br/>

__5.1.4__ Press __ENTER__<br/>
![enter](http://i.imgur.com/WomwWGR.png)<br/>

__5.1.5__ __NO__<br/>
![express](http://i.imgur.com/L9vaHj3.png)<br/>

__5.1.6__ __NO__<br/>
![no](http://i.imgur.com/sLbtNyz.png)<br/>

__5.1.7__ Folder = `semantic/`<br/>
![folder](http://i.imgur.com/KVxTUcT.png)<br/>

## 6. gulp build
__6.1__ `cd static/`<br/>
![static](http://i.imgur.com/Hm9XcCc.png)<br/>

__6.1.1__ `gulp build`<br/>
![gulpbuild](http://i.imgur.com/pdqmbfU.png)<br/>

__6.2__ go back to the root folder with `cd ../`<br/>
![static](http://i.imgur.com/qM34oil.png)<br/>

__6.2.1__  `gulp build`<br/>
![gulpbuild](http://i.imgur.com/im78Fbc.png)<br/>

__6.2.2__ `gulp minify`<br/>
![gulpminify](http://i.imgur.com/nbkIYBq.png)<br/>

## 7. Setup the website
__7.1__ Change your config file according to the specifications in [wiki](/pajlada/pajbot/wiki/Config-File) and save it.<br/>
__7.2__ Start __venv__ with `source venv/bin/activate`<br/>
__7.3__ Start the website by typing `./app.py`<br/>

## 8. Default Bot Links 

**website**<br/>
http://localhost:2325/<br/>

**clr overlay**<br/>
http://localhost:2325/clr/overlay/12345<br/>

**web socket**<br/>
http://localhost:2330/<br/>
wss://localhost:2330/ 