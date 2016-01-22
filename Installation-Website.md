# Installation Guide for pajbot - Website
The instructions below are tested on **Ubuntu Desktop 14.04.3 LTS** and **pajbot** commit [#890](/pajlada/pajbot/tree/49728f4a692bd43ae687adc1365a6cf0ce17bd4c)

> This guide was tested on a new **fresh installed** server, 
don't run any commands on an already running server **if you don't know** what the commands doing!

[Here is a demo link.](https://paj.pajlada.se/)   

## 1. Requirements
 * pajbot - [Install first the bot and run it for a first time](https://github.com/pajlada/pajbot/wiki/Installation-Bot)
 * NPM (Tested with 3.3.6)
 * Node (Tested with 5.4.1)

## 2. Install nodejs & npm
`sudo apt-get install nodejs-legacy npm`<br/>
![npm-node](http://i.imgur.com/gyq5KMq.png)

## 3. RUN npm
__3.1__ `npm install`<br/>
wait until it finished ...<br/>

__3.1.1__ Semantic Install - Use __Express__<br/>
![express](http://i.imgur.com/ZyRHxJs.png)<br/>

__3.1.2__ Projekt folder? __Yes__<br/>
![yes](http://i.imgur.com/wmX9h9y.png)<br/>

__3.1.3__ Folder = `static/`<br/>
![static](http://i.imgur.com/GiqxrYJ.png)<br/>

__3.1.4__ Press __ENTER__<br/>
![enter](http://i.imgur.com/WomwWGR.png)<br/>

__3.1.5__ __NO__<br/>
![express](http://i.imgur.com/L9vaHj3.png)<br/>

__3.1.6__ __NO__<br/>
![no](http://i.imgur.com/sLbtNyz.png)<br/>

__3.1.3__ Folder = `semantic/`<br/>
![folder](http://i.imgur.com/KVxTUcT.png)<br/>

## 4. gulp build
__4.1__ `sudo npm cache clean -f`<br/>
![cacheclean](http://i.imgur.com/r75HKSA.png)<br/>

__4.2__ `sudo npm install -g n`<br/>
![gninstall](http://i.imgur.com/YjC2YqJ.png)<br/>

__4.3__ `sudo n stable`<br/>
![nstable](http://i.imgur.com/ag7CGsN.png)<br/>

__4.3.1__ `node -v`<br/>
![nodev](http://i.imgur.com/a6zY9tX.png)<br/>

__4.4__ `sudo npm install -g gulp`<br/>

__4.5__ `sudo npm rebuild node-sass`<br/>
![node-sass](http://i.imgur.com/mAIJ3i7.png)<br/>

__4.6__ `cd static/`<br/>
![static](http://i.imgur.com/Hm9XcCc.png)<br/>

__4.6.1__ `gulp build`<br/>
![gulpbuild](http://i.imgur.com/pdqmbfU.png)<br/>

__4.7__ go back to the root folder with `cd ../`<br/>
![static](http://i.imgur.com/qM34oil.png)<br/>

__4.7.1__  `gulp build`<br/>
![gulpbuild](http://i.imgur.com/im78Fbc.png)<br/>

__4.7.2__ `gulp minify`<br/>
![gulpminify](http://i.imgur.com/nbkIYBq.png)<br/>



## 5. Setup the website
__5.1__ Change your config file according to the specifications in [wiki](/pajlada/pajbot/wiki/Config-File) and save it.<br/>
__5.2__ Start __venv__ with `source venv/bin/activate`<br/>
__5.3__ Start the website by typing `./app.py`<br/>


## 6. Default Bot Links 

**website**<br/>
http://localhost:2325/<br/>

**clr overlay**<br/>
http://localhost:2325/clr/overlay/12345<br/>

**web socket**<br/>
http://localhost:2330/<br/>
wss://localhost:2330/ 