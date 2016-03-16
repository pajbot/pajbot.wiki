# Installation Guide for pajbot - Website
>The instructions below are tested with **pajbot 2.5.2** (commit [#1016](/pajlada/pajbot/tree/1fae605bf4312dd8414c9b780671b235e0de7152))
> - **Ubuntu 14.04.4 LTS** **no guide for uWSGI and nginx*
> - **Ubuntu 15.10**
> - **Debian 8.3**

## 1. NODE [(Guide)](/nodesource/distributions#installation-instructions)
### Install 
```sh
# Ubuntu 14.04.4 / 15.10, Debian 8.3
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
sudo apt-get install -y nodejs
```
## 2. NPM [(Guide)](https://docs.npmjs.com/getting-started/installing-node#updating-npm)
### Update
Node comes with npm installed so you should have a version of npm.<br/>
However, npm gets updated more frequently than Node does, so you'll want to make sure it's the latest version.
```sh
sudo npm install npm -g
```

## 3. gulp [(Guide)](/gulpjs/gulp/blob/master/docs/getting-started.md#getting-started)
### Install
```sh
sudo npm install --global gulp-cli
```
## 4. RUN NPM
```sh
# in /srv/pajbot
npm install
```
### Semantic Install
![semantic](http://i.imgur.com/Lm5vuGF.png)<br/>
### gulp build
```sh
# in /srv/pajbot
./install/gulpbuild.sh
```

## 5. RUN pajbot - website
Change your config file according to the specifications in [[wiki|Config-File]] and save it.<br/>
```sh
# first make sure venv is activ
source myvenv/bin/activate
# Start the website
./app.py
# or if your config file is in configs/pajbot.ini
./app.py --config configs/pajbot.ini
```

__Important__ you need always __myvenv__ to __run__ the bot or to __update pip__ modules.<br/>
- Start venv `source myvenv/bin/activate`<br/>
![venv-start](http://i.imgur.com/YKycqkB.png)<br/>
- Stop venv `deactivate`<br/>
![venv-end](http://i.imgur.com/pNwMt8e.png)<br/>

## 6. uWSGI [(Guide)](http://uwsgi-docs.readthedocs.org/en/latest/WSGIquickstart.html) (optional)
(This Guide for uWSGI doesn't work for Ubuntu 14.04)
### Install
```sh
# Start myvenv
source myvenv/bin/activate
# Install uWSGI
pip install uwsgi
```
### uWSGI config
- [Example](https://gist.github.com/Nacht123/1b061fe862e72a08ead2#file-pajbot-ini) for /srv/pajbot/__pajbot.ini__
- [Example](https://gist.github.com/Nacht123/1b061fe862e72a08ead2#file-uwsgi-pajbot-service) for /etc/systemd/system/__uwsgi.pajbot.service__

```sh
# Create a uWSGI config file
subl /srv/pajbot/uwsgiconfigs/pajbot.ini
# Create a uwsgi service file
sudo subl /etc/systemd/system/uwsgi.pajbot.service
# Start uWSGI service
sudo systemctl enable uwsgi.pajbot.service
sudo systemctl start uwsgi.pajbot.service
```

## 7. Nginx (optional)
### Install Mainline version 1.9.11 [(Guide)](http://nginx.org/en/linux_packages.html#mainline)
*You can use a different Version, but i tested it with 1.9.11*
```sh
wget http://nginx.org/keys/nginx_signing.key
sudo apt-key add nginx_signing.key
rm nginx_signing.key

# change this file
sudo subl /etc/apt/sources.list
```

>*__for Debian 8.3 Jessie /etc/apt/sources.list file__*<br/>
>deb http://nginx.org/packages/mainline/debian/ jessie nginx<br/>
>deb-src http://nginx.org/packages/mainline/debian/ jessie nginx


>*__for Ubuntu 15.10 Wily /etc/apt/sources.list file__*<br/>
>deb http://nginx.org/packages/mainline/ubuntu/ wily nginx<br/>
>deb-src http://nginx.org/packages/mainline/ubuntu/ wily nginx

```
sudo apt-get update
sudo apt-get install nginx
```

***

### Nginx config [(Guide)](http://nginx.org/en/docs/beginners_guide.html)
You can use this [Example](https://gist.github.com/Nacht123/c0ca93aa57d39cccee43), to run it.<br/>
*Change and update the config for your own domain settings.*

```sh
sudo subl /etc/nginx/conf.d/default.conf
```