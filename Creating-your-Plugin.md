## Create Your Plugin

We try our best to simplify module creation.

All you needed is your `<plugin_name>.py` file is in the plugins folder (`anjani_bot/plugins/`).

To add commands/handlers, make sure to import the listener and plugin framework via `from anjani_bot import listener, plugin`

Before you create any function or update handler, create a class that inherits to plugin.Plugin.

After that give that class a class variable named `name` with the plugin name unless the plugin name will be `"Unnamed"`.

*read more about [plugin attributes & method](https://github.com/userbotindo/Anjani/wiki/Plugin-Base).

```python
from anjani_bot import listener, plugin

class ExamplePlugin(plugin.Plugins):
    name = "example-plugin"
```

Then you can add your update handler inside the class

```python
from anjani_bot import listener, plugin

class ExamplePlugin(plugin.Plugins):
    name = "example-plugin"

    @listener.on("hello")
    async def hi(self, message):
        await message.reply_text("Hi there...")
```