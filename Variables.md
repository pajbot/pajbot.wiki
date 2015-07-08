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

### epm
Short for **emotes per minute**. Returns the average emotes per second (why?) for the given emote.  
Example usage: `$(epm:Kappa)`

### etm
Short for **emotes this minute**. Returns the number of times the given emote has been used this minute.  
Example usage: `$(etm:Kappa)`

### ecount
Short for **emote count**. Returns the total number of times the given emote has been used this bot session (TODO: will be changed from this bot session to all time).  
Example usage: `$(ecount:Kappa)`