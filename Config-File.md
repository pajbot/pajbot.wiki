Example config file
```ini
[main]
nickname = twitch_username_ ; Your bots twitch username in all lowercase
password = oauth:youroauthkeyhere ; Your bots oauth key (check twitchapps.com/tmi)
streamer = streamer_name ; This will decide what channel your bot joins. In this case, we would join the irc channel #streamer_name
wolfram = qwErTy
safebrowsingapi = qWeRtY

[phrases]
welcome = {nickname} {version} running!
quit = {nickname} {version} shutting down...
new_sub = Welcome to Asgard {username}! aiaKiss aiaL
resub = Welcome back to Asgard {username}! {num_months} months in a row! PogChamp aiaL
nl = {username} has typed {num_lines} messages in this channel!
nl_0 = {username} has not typed any messages in this channel BibleThump
; Above are a bunch of phrases you can customize (TODO: move this to the database instead)

[twitchapi]
client_id = qwerty
oauth = asdf
update_subscribers = 1 ; Whether we should use the above data to refresh the channels subscribers in the tb_user table.

[twitter]
consumer_key = twitter_consumer_key
consumer_secret = qweqweqwe
access_token = werterwtewrt
access_token_secret = sdafdsfsdaf
streaming = 1 ; Whether we should constantly check for new tweets for selected users (right now hardcoded into the bot)

[flags]
silent = 0 ; Stop the bot from sending any messages to the IRC server (in other words, stay quiet)
dev = 1 ; Whether to enable some dev-only functions (such as !eval for users with level 2000 or higher)

[websocket]
enabled = 1 ; Enable the websocket interface (which can't really do much right now)
port = 2330 ; What port the websocket shit should bind to

[sql]
unix_socket = /var/run/mysqld/mysqld.sock
user = db_user
passwd = db_passwd
db = db_db
```