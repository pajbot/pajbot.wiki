Want to implement custom methods for the bot, but don't want to have to filter them out when committing stuff?
Then userdispatch.py is for you.

userdispatch.py goes into the root folder, so, the same folder where dispatch.py is located.

Example syntax of userdispatch.py:

```python
import logging
import json
from tbutil import time_since
from dispatch import Dispatch

log = logging.getLogger('tyggbot')


class UserDispatch(Dispatch):
    raffle_running = False

    def unbanme(tyggbot, source, message, event, args):
        tyggbot.privmsg('.unban {0}'.format(source.username))

    def gain_banimmunity(tyggbot, source, message, event, args):
        immunity_length = 10
        source.ban_immune = True
        tyggbot.privmsg('.unban {0}'.format(source.username))
        tyggbot.execute_delayed(immunity_length + 2, lambda: source.remove_ban_immunity())
        tyggbot.execute_delayed(immunity_length, tyggbot.say, ('{0}, your ban immunity has faded. Be careful!'.format(source.username), ))
        tyggbot.say('{0}, You are now immune to autobans for {1} seconds.'.format(source.username, immunity_length))

    def raffle(tyggbot, source, message, event, args):
        UserDispatch.raffle_users = []
        UserDispatch.raffle_running = True

        tyggbot.me('A raffle has begun for 100 points. type !join to join the raffle! The raffle will end in 60 seconds')

        tyggbot.execute_delayed(30, tyggbot.say, ('The raffle ends in 30 seconds! Type !join to join the raffle!', ))
        tyggbot.execute_delayed(60, UserDispatch.end_raffle, (tyggbot, source, message, event, args))

    def end_raffle(tyggbot, source, message, event, args):
        if not UserDispatch.raffle_running:
            return False

        winner = random.choice(UserDispatch.raffle_users)

        UserDispatch.raffle_users = []
        UserDispatch.raffle_running = False

        tyggbot.say('The raffle has finished! {0} won 100 points! PogChamp'.format(winner.username))

        winner.points += 100
        winner.needs_sync = True

    def join(tyggbot, source, message, event, args):
        if not UserDispatch.raffle_running:
            return False

        for user in UserDispatch.raffle_users:
            if user == source:
                return False

        UserDispatch.raffle_users.append(source)
```