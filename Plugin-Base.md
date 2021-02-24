## Attributes

Every plugin takes two variables named `name` and `helpable`. Define this variable on the plugin class.

* `name` (`str`) - This variable is to give your plugin name (Mandatory variable).

* `helpable` (`bool`) - Define this variable and set it to `True` if the plugin has a helper(documentation) to the /help command.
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

* The `__on_load__()` (coroutine) function is called when the plugin loaded on the startup. This method only takes the class instance. You can use this to load the database collection on the plugin. This method is mainly used to fetch any MongoDB Database collection.

```python
class Example(plugin.Plugin):
    async def __on_load__(self):
        self.DB = self.bot.get_collection("USER_DB")
```

*  The `__migrate__()` (coroutine) function is used for migrating chats - when a chat is upgraded to a supergroup, the ID changes, so it is necessary to migrate it in the DB. This method takes 3 parameters instance of the class, the old chat id, and the new chat id.

```python
class Example(plugin.Plugin):
    async def __migrate__(self, old_chat_id, new_chat_id):
        await self.DB.update_one(
            {'chat_id': old_chat_id},
            {"$set": {'chat_id': new_chat_id}}
        )
```
