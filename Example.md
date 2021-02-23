```python
import asyncio

from anjani_bot import listener, plugin

class PluginClass(plugin.Plugin):
    name = "plugin-name"  # Mandatory variable for bot to identify each Plugins
    helpable = True  # You don't need to add this var if the plugin doesn't have a helper

    # Load database
    async def __on_load__(self):
        self.db = self.bot.get_collection("<COLLECTION_NAME>")
        self.lock = asyncio.Lock()  # This is recommended if you want to update the db
        # for how to use the database refer to `~motor`

    # class function that don't need decorator
    # This sometimes need to simplify your main plugin
    async def hi(self, chat_id):
        data = await self.db.find_one({'some_key': value})  # get database data
        async with self.lock:  # update database data
            await self.chats_db.update_one(
                {'some_key': value},
                {"$set": {'some_key': new_value}}
            )
        # self have the client too!
        await self.bot.client.send_message(
            chat_id=chat_id,
            text=f"Hi again i'm {self.bot.name}",  # self.bot refer to `~Anjani`
        )
        # self.bot.client refer to `~pyrogram.Client`

    @listener.on("hello")
    async def hello(self, message):
        await message.reply_text("Hi...")
        await self.hi(message.chat.id) # refer to hi() class function above

    @listener.on(filters=filters.new_chat_members, group=7, update="message")  # This method called every member joined a group chats
    async def member_joined(self, message):
        await message.reply_text("A new member has joined the chats")

    @listener.on(filters=filters.regex(r"button_(.*?)"), update="callbackquery")  # This method called updates that match te regex
    async def button_callback(self, query):
        await self.bot.client.send_message(query.message.chat.id, "Button Clicked")
```