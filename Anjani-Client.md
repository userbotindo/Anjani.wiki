`~anjani_bot.Anjani`

Anjani client, the main thing to run everything.


`Objects:`

* **client** ([~pyrogram.Client](https://docs.pyrogram.org/api/client#pyrogram.Client)) - Pyrogram Client, the main means for interacting with Telegram.

* **identifier** (`int`) - Unique identifier for this bot.

* **name** (`str`) - bot’s name.

* **staff** (`dict`) - All bot staff's dict. e.g.: `dict("owner": 123456, 'dev': [132435, 234556], 'sudo': [271293232])`.

* **staff_id** (List of `int`) - All bot staff's user_id list.

* **uptime** (`str`) - Bot's uptime.

* **username** (`str`) - Bot’s username.

* **plugins** (List of `~anjani_bot.plugin.Plugins`) - List of all loaded plugins.

* **http** ([~aiohttp.ClientSession](https://docs.aiohttp.org/en/stable/client_reference.html#aiohttp.ClientSession)) - The aiohttp object for creating client sessions and making requests.

* **loop** ([~asyncio.AbstractEventLoop](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.AbstractEventLoop)) - Abstract base class for asyncio-compliant event loops.


# Must Read!
## Using HTTP Request

Anjani has already set up and provide [Aiohttp Client](https://docs.aiohttp.org/en/stable/client_reference.html#aiohttp.ClientSession) when the bot initialized. simply use it by `~Anjani.http`. Here are the example of HTTP request:

```python
async with self.bot.http.get('https://httpbin.org/json') as r:  # self.bot here is `~Anjani`
    res = await r.json()  # returns dict
    await message.reply_text(res['slideshow']['author'])
```
### Note

- If you wan't to use aiohttp request use it from `~Anjani.http`, **DON'T CREATE A NEW SESSION** since it will close the session that already initialized and bring you to a `RuntimeError` because the session has closed.

- Using [requests](https://requests.readthedocs.io/en/master/) and [urllib](https://docs.python.org/3/library/urllib.html) is **NOT RECOMENDED** since it is blocking.

    In asynchronous programming, blocking is all functions that are not `await`, but not all blocking forms are bad when it isn't blocking function excessively. Using blocking calls is inevitable, but if you block for too long then your bot will freeze since it has not stopped the function’s execution at that point to do other things.
