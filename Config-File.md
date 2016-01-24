**Example config file**

You can find an example in [pajbot/install/config.example.ini](https://github.com/pajlada/pajbot/blob/master/install/config.example.ini)

or here

```ini
[main]
; Your bots twitch username in all lowercase
nickname = twitch_username_
; Your bots oauth key (check twitchapps.com/tmi)
password = oauth:youroauthkeyhere
; This will decide what channel your bot joins. In this case, we would join the irc channel #streamer_name
streamer = streamer_name
; Default level 2000 User / Admin
admin = pajlada
; database settings
db = mysql+pymysql://username:password@localhost/dbname?charset=utf8mb4
; central channel, if you run more than one bot and want to use commands at the same time for all bots.
control_hub = centralized_irc_channel_for_all_bots
; wolfram api
wolfram = qwErTy
; google safebrowsing api
safebrowsingapi = qWeRtY
add_self_as_whisper_account = 1
timezone = Europe/Stockholm
trusted_mods = 1

[web]
; Enter the domain where the site will reside. Example: tyggbot.pajlada.se
domain = localhost:2325
; Freely capitalized/spelled name of the streamer. Example: PajladA
streamer_name = PajladA
; What optional modules should be enabled ( linefarming, duels etc.)
modules = linefarming
clr_widget_id = 12345
deck_tab_images = 1

[streamtip]
client_id = abc
client_secret = def
redirect_uri = https://your.website.com/api/v1/streamtip/oauth

[phrases]
welcome = {nickname} {version} running!
quit = {nickname} {version} shutting down...
new_sub = Thanks for subscribing {username}!
resub = Thanks for resubscribing {username}! {num_months} months in a row! PogChamp
nl = {username} has typed {num_lines} messages in this channel!
nl_0 = {username} has not typed any messages in this channel BibleThump
; Above are a bunch of phrases you can customize (TODO: move this to the database instead)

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
; Enable the websocket interface (which can't really do much right now)
enabled = 0
; What port the websocket shit should bind to
port = 2330
; use ssl or not for websockets
ssl = 0
; if you use ssl, (change the path)
crt_path = /etc/nginx/ssl/nginx.crt
key_path = /etc/nginx/ssl/nginx.key

[youtube]
developer_key = abc

[sock]
; you need this to use the admin interface on the website, (change the path)
sock_file = /tmp/pajbot.sock
```