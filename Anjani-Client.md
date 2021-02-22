`~anjani_bot.Anjani`

Anjani client, the main thing to run everything.


`Parameters:`

* **client** ([~pyrogram.Client](https://docs.pyrogram.org/api/client#pyrogram.Client)) - Pyrogram Client, the main means for interacting with Telegram.

* **identifier** (`int`) - Unique identifier for this bot.

* **name** (`str`) - bot’s name.

* **staff** (`dict`) - All bot staff's dict. e.g.: `dict("owner": 123456, 'dev': [132435, 234556], 'sudo': [271293232])`.

* **staff_id** (List of `int`) - All bot staff's user_id list.

* **uptime** (`str`) - Bot's uptime.

* **username** (`str`) - Bot’s username.

* **loaded** (list of `str`) - List of loaded plugin `name` strings.

* **plugins** (List of `~anjani_bot.plugin.Plugins`) - List of all loaded plugins.

* **helpable** (List of `~anjani_bot.plugin.Plugins`) - List of all loaded plugins that have a help.

* **http** ([~aiohttp.ClientSession](https://docs.aiohttp.org/en/stable/client_reference.html#aiohttp.ClientSession)) - The aiohttp object for creating client sessions and making requests.

* **loop** ([~asyncio.AbstractEventLoop](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.AbstractEventLoop)) - Abstract base class for asyncio-compliant event loops.
