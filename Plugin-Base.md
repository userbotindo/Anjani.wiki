## Attributes

Every plugin takes two variables named `name` and `helpable`. Define this variable on the plugin class.

* **name** (`str`) - This variable is to give your plugin name (Mandatory variable).

* **helpable** (`bool`) - Define this variable and set it to `True` if the plugin has a helper(documentation) to the /help command.
If this `True` you need to add the helper string on the [Localized String File](https://github.com/userbotindo/Anjani/wiki/String-Translation#localized-strings) with `{name}-help` and `{name}-button` as the keys.

The plugin variable will be like below.
```python
from anjani_bot import plugin

class MiscPlugin(plugin.Plugin):
     name = "Misc"
     helpable = True  # You don't need to add this variable, if you don't want to create plugin-help.
```
And based on the above variable so the keys you need to put on the Localized strings file e.g.:`en.yaml` is 

```yaml
misc-button : Misc
misc-help : |
  An "odds and ends" module for small, simple commands which don't really fit anywhere.\n
  **Commands:**
  /<some commands> : <usage>
```


## Method

* `__on_load__(self)` 

This `coroutine` function is called when the plugin loaded on the startup. This method only takes the class instance. You can use this to load the database collection on the plugin. This method is mainly used to fetch any MongoDB Database collection.

```python
class Example(plugin.Plugin):
    async def __on_load__(self):
        self.DB = self.bot.get_collection("USER_DB")
        self.lock = asyncio.Lock()  # Synchronization primitives to lock threading on db update
```


* `__migrate__(self, old_chat_id, new_chat_id)`

This `coroutine` function is used for migrating chats - when a chat is upgraded to a supergroup, the ID changes, so it is necessary to migrate it in the DB. This method takes 3 parameters instance of the class, the old chat id, and the new chat id.

**Parameters:**

- **old_chat_id** (`int`) - Old chat id before migrating.
- **new_chat_id** (`int`) - New chat id after migrated.


```python
class Example(plugin.Plugin):
    async def __migrate__(self, old_chat_id, new_chat_id):
        await self.DB.update_one(
            {'chat_id': old_chat_id},
            {"$set": {'chat_id': new_chat_id}}
        )
```

* `__backup__(self, chat_id, data=None)`

This `coroutine` function called when an admin of a chat executing both `/backup` or `/restore` commands. This function **should have two conditions**, when `data` is passed and not passed(`None`). When `data` passed it means that it will insert the data to the database, data is a dict with the `plugin name` as a key. When `data` is not passed it means it want to request the data of the chat and you **must return it as a `dict`**.

**Parameters:**

- **chat_id** (`int`) - Chat id of the backup requested.
- **data** (`Optional[dict]`) - Whether the function want to backup or restore. Contain a representation of the chat data as dictionary and `plugin.name` as the key.

**Raises:**

- **BackupError** - Invalid returns data type.

```python
class Example(plugin.Plugin):
    async def __backup__(self, chat_id, data: dict = None) -> Union[None, dict]:
        if data and data.get(self.name):  # if data passed and plugin data exist (want to restore chat data)
            async with self.lock:
                await self.database.update_one(  # insert data to database
                    {'chat_id': chat_id},
                    {"$set": data[self.name]},  # chat data saved on plugin.name keys
                    upsert=True
                )
        elif not data:  # if data not passed (want to backup chat data)
            return await self.database.find_one(  # returns the data from database
                {'chat_id': chat_id},
                {'_id': False}  # remove the '_id' keys (mongodb default ObjectId)
            )

```
