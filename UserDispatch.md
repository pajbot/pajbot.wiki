Want to implement custom methods for the bot,<br/>
but don't want to have to filter them out when committing stuff?

Then userdispatch.py is for you.
<hr/>

**userdispatch.py** goes into the **pajbot/** folder, the **same folder** where **dispatch.py** is located.

**Example** syntax of userdispatch.py:

```python
import logging

from numpy import random

from pajbot.dispatch import Dispatch

log = logging.getLogger(__name__)


class UserDispatch(Dispatch):
    def unbanme(bot, source, message, event, args):
        """ !add funccommand unbanme unbanme """
        bot.privmsg('.unban {0}'.format(source.username))
        bot.whisper(source.username, 'You have been unbanned.')

    def gain_banimmunity(bot, source, message, event, args):
        """ !add funccommand immunity gain_banimmunity """
        immunity_length = 10
        bot.ban_immune = True
        bot.privmsg('.unban {0}'.format(source.username))
        bot.execute_delayed(immunity_length + 2, lambda: source.remove_ban_immunity())
        bot.execute_delayed(immunity_length, bot.say, ('{0}, your ban immunity has faded. Be careful!'.format(source.username), ))
        bot.say('{0}, You are now immune to autobans for {1} seconds.'.format(source.username, immunity_length))

    def eightball(bot, source, message, event, args):
        """ !add funccommand 8ball eightball """
        if message and len(message) > 0:
            phrases = [
                '69% for sure',
                'are you kidding?!',
                'ask again',
            ]
            phrase = random.choice(phrases)
            bot.say('Volcania Magic 8-ball says... {0}'.format(phrase))
        else:
            bot.say('Volcania Consult the magic 8-Ball about the future: !8ball <question>')
```