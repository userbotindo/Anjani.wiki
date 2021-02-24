## Updates
Updates are events that happen to the bot account (incoming messages, new member join, bot button clicked, etc) which notify about a changed stage. All these updates are handled by registering a handler for specific updates.


## Register a Handler
To add a handler to a function is by using `listener.on()` decorator. The decorators are registering a callback function to handle the updates. all you need to do is adding the decorators on top of your function.


## Decorators

`@anjani_bot.listener.on`

Decorator for handling updates.

`Parameters:`

* cmd (`str` | List of `str`, optional) - Pass one or more commands to trigger your function (triggered by `/cmd`).

* filters ([filters](https://docs.pyrogram.org/api/filters.html#module-pyrogram.filters), optional) – Pass one or more filters to allow only a subset of messages to be passed in your function.

* admin_only (`bool`, optional) - Pass True if the command only used by admins (bot staff included). The bot needs to be an admin as well. These parameters also mean that the command won't run in private (PMs).

* can_change_info (`bool`, optional) - check if user and bot can change the chat title, photo, and other settings. default `False`.

* can_delete (`bool`, optional) - check if user and bot can delete messages of other users.

* can_restrict (`bool`, optional) - check if user and bot can restrict, ban or unban chat members.

* can_invite_users (`bool`, optional) - check if user and bot are allowed to invite new users to the chat.

* can_pin (`bool`, optional) - check if user and bot are allowed to pin messages.

* can_promote (`bool`, optional) - check if user and bot can add a new administrator.

* staff_only (`bool` | `str`, optional) - Pass True if the command is only used by all staff or pass the rank string if the command is only available for those rank (eg: "owner" or "dev"). 

* update (`str`, optional) - Pass one of the update handler types to allow only a subset of updates that pass to your function. Default `"command"`
    * Option is:
        * `"command"` -> [Anjani.Client.on_command](https://github.com/userbotindo/Anjani/blob/newBase/anjani_bot/core/client.py#L64)
        * `"message"` -> [Anjani.Client.on_message](https://github.com/userbotindo/Anjani/blob/newBase/anjani_bot/core/client.py#L90)
        * `"callbackquery"` -> [Anjani.Client.on_callback_query](https://github.com/userbotindo/Anjani/blob/newBase/anjani_bot/core/client.py#L115)


# Things to Remember!

Unlike Pyrogram decorators, Anjani decorators return two positional arguments `The Plugin class instance` and ([Message](https://docs.pyrogram.org/api/types/Message#pyrogram.types.Message) or [CallbackQuery](https://docs.pyrogram.org/api/types/CallbackQuery#pyrogram.types.CallbackQuery)) based on the update. 


* If you want to use the client `~pyrogram.Client` method you can use the modified `client` attribute on the `Plugin class instance`as shown below.

```python
from anjani_bot import listener, plugin

class ExamplePlugin(plugin.Plugin):
    name = "example-plugin"

    @listener.on("hello")
    async def test(self, message):
        await self.bot.client.send_message(message.chat.id, "Hii...")
        # `self.bot.client` == `~pyrogram.Client`
        # This method is strongly recomended than importing the client itself.
```

* And if you want to use Anjani `~Anjani` method or attributes you can access it via `Plugin class instance` as shown below.

```python
from anjani_bot import listener, plugin

class ExamplePlugin(plugin.Plugin):
    name = "example-plugin"

    @listener.on("uptime")
    async def test(self, message):
        await message.reply_text(self.bot.uptime)  # uptime attributes of Anjani object
        # `self.bot` == `~Anjani`
```