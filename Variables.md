# The list below is no longer maintained, check out https://github.com/pajbot/pajbot1-doc/blob/master/variables.txt


Variable syntax:
`$(key:value)`

## Keys
### tb
Short for **tyggbot**. This key is used if you want to access generic methods/varibles from the tyggbot object.  
Valid values:
* status_length
* stream_status
* time_norway
* bot_uptime
+ Any settings (i.e. ban_ascii, broadcaster) 
+ Any extra values inserted by `MessageAction`, like user

### kvi
Short for **key value integer**. Use this key to fetch any value you have stored in `tb_kvidata`.  
Example usage: `$(kvi:num_subs)`

### lasttweet
Get the last tweet that's not a reply or a RT from the twitter username given in the value.  
Example usage: `$(lasttweet:pajlada)`

### etm
Short for **emotes this minute**. Returns the number of times the given emote has been used this minute.  
Example usage: `$(etm:Kappa)` or `$(etm;1)`

### ecount
Short for **emote count**. Returns the total number of times the given emote has been used this bot session.  
Example usage: `$(ecount:Kappa)` or `$(ecount;1)`

### etmrecord
Short for **emotes this minute record**. Returns record of how many times the given emote has been used per minute.  
Example usage: `$(etmrecord:Kappa)` or `$(etmrecord;1)`

### source
Returns some data about the person who wrote the message.  
Example usage: `$(source:option)` with all available **options** listed below:  

Option | Description
------ | -----------
**id**            | The users ID
**username**      | The users username in full lowercase
**username_raw**  | The users username, fully capitalized
**level** | The users bot level
**points** | User points
**num_lines** | How many lines the user has written in chat (could be online lines only, depending on bot settings)
**subscriber** | Returns True if the user is a subscriber to the channel, otherwise False
**last_seen** | Returns a timestamp for when the user was last seen in chat. Last seen is updated when the user types in chat, or when he shows up in the chatters list.
**last_active** | Returns a timestamp for when the user last wrote a message in chat.
**minutes_in_chat_online** | Returns how many minutes the user has spent in chat while the stream was online.
**minutes_in_chat_offline** | Returns how many minutes the user has spent in chat while the stream was offline.
**moderator** | Returns True if the user is a moderator for the channel, otherwise False. Note that this value is only appended to a user once he writes in chat during that bot session, so it's not always accurate.

### user
Returns a value for the user whose username matches the one in the message that triggered the command.  
Example usage: `$(user;1:option)` with all available **options** [above](#source)  

### sourceuser
Returns a value for the user whose username matches the one in the message that triggered the command. If no user with that username is available, instead return data for the user who triggered the command. 
Example usage: `$(sourceuser;1:option)` with all available **options** [above](#source)  

### time
Returns the current time in the given timezone.  
Example usage: `$(time:Europe/Stockholm)`. See available timezones [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)  

### curdeck
Returns data about the current deck.  
Example usage: `$(curdeck:option)` with all available **options** listed below:  

Option | Description
------ | -----------
**id** | ID of the deck
**name** | The name of the deck
**deck_class**  | The deck class
**first_used** | Timestamp of when the deck was created/first used
**last_used** | Timestamp of when the deck was last used
**times_used** | Counter for how many times the deck has been used/switched to.