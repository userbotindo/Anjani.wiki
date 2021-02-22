## Database
Anjani uses MongoDB with [Motor](https://motor.readthedocs.io/en/stable/index.html) an asynchronous Python driver for MongoDB.

***

## Fetching The Database

`~Anjani.get_collection()`

Get collection from the database.

`Parameters:`

* **name** (`str`) - Collection name to fetch.


## Example

```python
from anjani_bot import listener, plugin

class TestDB(plugin.Plugin):
    name = "test-db"

    # It's recomended to load DataBase on __on_load__
    # this method executed when the plugin is loaded
    async def __on_load__(self):
        self.db_collection = self.bot.get_collection("<COLLECTION_NAME>")


   async def get_data(self, value) -> dict:
        data = await self.db_collection.find_one({'some_key': value})
        return data

```

