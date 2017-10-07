So you want to add a cool new command? Great! Here's some stuff you'll need to know.

### Deku's Command Standard (DCS)
All of Deku's commands should look the same. This means:
* Command files should have an exported method called `run`, that takes `message, lang and databases` respectively as arguments.
* Everything should be inside embeds
* Commands should have a constant called `cmdName` (Doesn't need to be exporteD)
* Embeds should be created using `utils.generateDekuDiv(message)`
* Hardcoded strings should be translatable and written in english first. This means that you should add the strings to `./translation/en_US.json` inside the `commands` object. Then you'll use `lang.commands[cmdName].<string_name>` for strings.
* If the command makes an API request, you should `channel.startTyping()` when the request is made and `channel.stopTyping()` before the command reply is sent.
