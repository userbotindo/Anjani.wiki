`~anjani_bot.Anjani`

**Anjani** Abstract Class, the main thing to run everything.


`Members:`

* **client** ([~pyrogram.Client](https://docs.pyrogram.org/api/client#pyrogram.Client)) - Pyrogram Client, the main means for interacting with Telegram.

* **uid** (`int`) - Unique identifier for this bot.

* **user** ([~pyrogram.types.User](https://docs.pyrogram.org/api/types/User#pyrogram.types.User)) - A `~pyrogram.types.User` object for the bot.

* **staff** (Set of `int`) - Set of bot staff's user id.

* **plugins** (Dict of `~anjani_bot.plugin.Plugins`) - Mapping of all loaded plugins.

* **http** ([~aiohttp.ClientSession](https://docs.aiohttp.org/en/stable/client_reference.html#aiohttp.ClientSession)) - aiohttp client sessions for making HTTP requests.

* **loop** ([~asyncio.AbstractEventLoop](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.AbstractEventLoop)) - Abstract base class for asyncio-compliant event loops.


# Must Read!
## Using HTTP Request

Anjani has already set up and provide [aiohttp Client](https://docs.aiohttp.org/en/stable/client_reference.html#aiohttp.ClientSession) when the bot initialized. simply use it by `~Anjani.http`. Here are the example of HTTP request:

```python
async with self.bot.http.get("https://httpbin.org/json") as r:  # self.bot here is `~Anjani`
    res = await r.json()  # returns dict
    await message.reply_text(res["slideshow"]["author"])
```
### Note

- If you wan't to use aiohttp request use it from `~Anjani.http`, **DON'T CREATE A NEW SESSION** since it will close the session that already initialized and bring you to a `RuntimeError` because the session has closed.

- Using [requests](https://requests.readthedocs.io/en/master/) and [urllib](https://docs.python.org/3/library/urllib.html) is **NOT RECOMENDED** because in case the request takes to long it will block the event loop.

    In asynchronous programming, blocking is all functions that are not `await`, but not all blocking forms are bad when it isn't blocking function excessively. Using blocking calls is inevitable, but if you block for too long then your bot will freeze since it has not stopped the function’s execution at that point to do other things.
