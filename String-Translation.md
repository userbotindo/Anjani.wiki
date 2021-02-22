## Localized strings

As Anjani supports multi-language, localized string placed on `anjani_bot/core/language/` with a `.yml` file.


## Use Localized Strings

`~Anjani.text()`:

Parse the string with the user language setting. Return English string in case other language doesn't have the string requested.

`Parameters:`

* **chat_id** (`int`) - Id of the sender if in PM's or chat_id to fetch the user language setting.

* **name** (`str`) - String name(key) to parse.

* ***args** (`any`, Optional) - One or more values that should be formatted and inserted in the string. The value should be in order based on the language string placeholder.

* **noformat** (`bool`, Optional) - If exist and True, the text returned will not be formatted (if you don't want to insert any value to the placeholders). Default to False.

* ****kwargs** (`any`, Optional) - One or more keyword values that should be formatted and inserted in the string. Based on the keyword placeholder on the language strings.


## Example

Bellow is the string on the `en.yaml` file.
```yaml
test-string : Good {} my name is {my_name}.
```

To parse the string, is to call the text method in this case via `self.bot.text()`.

```python
@listener.on("test")
async def testing(self, message):
    text = await self.bot.text(message.chat.id, "test-string", "morning", my_name="Anjani")
    await message.reply_text(text)
    # Message replied here will be "Good morning my name is Anjani."
```