# Installation Guide for pajbot - Website
The instructions below are tested on **Ubuntu Desktop 14.04.3 LTS** and **pajbot 2.5.1** commit [#997](/pajlada/pajbot/tree/c6df8db733a977bbc281d0e1799e2d7282d531e5)

[(Preview)](https://forsen.tv/) 
## 1. Requirements
 * pajbot - [Install first the bot and run it for a first time](/pajlada/pajbot/wiki/Installation-Bot)
 * Node (Tested with 5.6.0)
 * NPM (Tested with 3.7.2)
 * gulp-cli (Tested with 1.2.1)

## 2. Install NODE [(Guide)](/nodesource/distributions#installation-instructions)
```sh
# Using Ubuntu
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
sudo apt-get install -y nodejs
``` 

## 3. Update NPM [(Guide)](https://docs.npmjs.com/getting-started/installing-node#updating-npm)
Node comes with npm installed so you should have a version of npm.<br/>
However, npm gets updated more frequently than Node does, so you'll want to make sure it's the latest version.
```sh
sudo npm install npm -g
```

## 4. Install gulp [(Guide)](/gulpjs/gulp/blob/master/docs/getting-started.md#getting-started)
```sh
sudo npm install --global gulp-cli
```

## 5. RUN npm
```sh
npm install
```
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
__7.2__ Start __venv__
```sh
source myvenv/bin/activate
```
__7.3__ Start the website by typing<br/>
```sh
./app.py
```
## 8. Default Links 

**website**<br/>
http://localhost:2325/<br/>

**clr overlay**<br/>
http://localhost:2325/clr/overlay/12345<br/>