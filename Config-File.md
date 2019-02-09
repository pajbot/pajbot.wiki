**Example config file**

You can find an example in [pajbot/install/config.example.ini](https://github.com/pajlada/pajbot/blob/master/install/config.example.ini)

or here

```ini
[main]
;if you want to use https://github.com/gempir/relaybroker
relay_host = 127.0.0.1:7353
relay_password = test
; Your bots twitch username in all lowercase
nickname = twitch_username_
; Your bots oauth key (check twitchapps.com/tmi)
password = oauth:youroauthkeyhere
; This will decide what channel your bot joins. In this case, we would join the irc channel #streamer_name
streamer = streamer_name
; Default level 2000 User / Admin
admin = pajlada
; database settings
db = mysql+pymysql://pajbot:password@localhost/pajbot?charset=utf8mb4
; central channel, if you run more than one bot and want to use commands at the same time for all bots.
control_hub = centralized_irc_channel_for_all_bots

; wolfram API key
wolfram = qwErTy
; wolfram location (optional)
wolfram_location = The Netherlands

; google safebrowsing api
safebrowsingapi = qWeRtY
add_self_as_whisper_account = 1
timezone = Europe/Stockholm
trusted_mods = 1

[web]
; Enter the domain where the site will reside. Example: 192.168.178.60 or forsen.tv
domain = 192.168.178.60
; Freely capitalized/spelled name of the streamer. Example: PajladA
streamer_name = Nacht123
; What optional modules should be enabled (just for the website) XXX should be reworked
modules = linefarming, duels, pleblist
clr_widget_id = 12345
deck_tab_images = 1

[streamtip]
client_id = abc
client_secret = def
redirect_uri = https://your.website.com/api/v1/streamtip/oauth

[webtwitchapi]
; The Client ID and Client Secret for your Twitch Developer Application
; Link to create a new Twitch Developer Application: https://secure.twitch.tv/kraken/oauth2/clients/new
client_id = qwerty
client_secret = asdf
; redirect_uri = http://localhost/login/authorized
; the redirect_uri is optional, but might need to be set explicitly if you're hosting without a proper webserver.

[twitchapi]
client_id = qwerty
oauth = asdf
; Whether we should use the above data to refresh the channels subscribers in the tb_user table.
update_subscribers = 0

[twitter]
consumer_key = twitter_consumer_key
consumer_secret = qweqweqwe
access_token = werterwtewrt
access_token_secret = sdafdsfsdaf
; Whether we should constantly check for new tweets for selected users
streaming = 1

[flags]
; Stop the bot from sending any messages to the IRC server (in other words, stay quiet)
silent = 0
; Whether to enable some dev-only functions (such as !eval for users with level 2000 or higher)
dev = 1

[websocket]
; Enable the websocket
enabled = 1
; Websocket port
port = 2330
; use ssl or not for websockets
ssl = 0
; if you use ssl, (change the path)
crt_path = /etc/nginx/ssl/nginx.crt
key_path = /etc/nginx/ssl/nginx.key

[youtube]
developer_key = abc

[sock]
sock_file = /tmp/pajbot.sock
```

### WebSocket
Header section: `[websocket]`  
Available options:
* **enabled** 1 or 0 (1 = on, 0 = off (DEFAULT)). **required**
* **port** port number to host the websocket connection on. needs to be different per bot. **required**
* **host** what host string any web pages should use to connect. (i.e. `wss://forsen.tv:2329`) remember to match ws and wss with your ssl flag (or if you proxy through ssl)
* **ssl** 1 or 0 (1 = on, 0 = off (DEFAULT)). 
* **key_path** absolute file path to where your private key is located (i.e. `/etc/letsencrypt/live/forsen.tv/privkey.pem`) **required for ssl support**
* **crt_path** absolute file path to where your certificate file exists (i.e. `/etc/letsencrypt/live/forsen.tv/fullchain.pem`) **required for ssl support**

#### Example setup when proxying through secure nginx
```ini
[websocket]
enabled = 1
port = 2337
host = wss://nymn.pajbot.com/clrsocket
```
nginx file
```nginx
location /clrsocket {
    proxy_pass http://127.0.0.1:2337;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
}
```

#### Example setup when running a super basic secure setup
```ini
[websocket]
enabled = 1
port = 2329
host = wss://forsen.tv:2329
ssl = 1
key_path = /etc/letsencrypt/live/forsen.tv/privkey.pem
crt_path = /etc/letsencrypt/live/forsen.tv/fullchain.pem
```