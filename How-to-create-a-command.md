So you want to add a cool new command? Great! Here's some stuff you'll need to know.

### Deku's Command Standard (DCS)
All of Deku's commands should look the same. This means:
* Command files should export an class extending the main Command class, the exported class should have an method called `run`, that takes `message, args, commandLang, databases and lang` respectively as arguments.
* Everything should be inside embeds.
* Commands should have a variable called `name` defined in the constructor.
* Embeds should be created using `client.getDekuEmbed(message)`
* Hardcoded strings should be translatable and written in english first. This means that you should add the strings to `./translation/en_US.json` inside the `commands` object. Then you'll use `commandLang.<string_name>` for strings.
* If the command makes an API request, you should `channel.startTyping()` when the request is made and `channel.stopTyping()` before the command reply is sent.

#### Deku Command Example

```js
const Command = require('../structures/command.js');

module.exports = class Ping extends Command {

  constructor(client) {
    super(client);

    this.name    = "ping";                           // Command name
    this.aliases = ["pang", "peng", "pong", "pung"]; // Command aliases
  }

  run(message, args, commandLang, databases, lang) { // Run method
    const embed = this.client.getDekuEmbed(message); // Create a Deku Embed
    embed.setDescription(':ping_pong: `...`');
    message.channel.send({embed}).then((newMessage) => {
        embed.setDescription(`:ping_pong: \`${(newMessage.createdAt - message.createdAt)}ms\``)
        newMessage.edit({embed});
    });
  }

  canRun(message, args) {                            // canRun method (only takes message and args as arguments),
                                                     // if the command has no restrictions, you can omit this method.
    return message.guild ? true : false;             // The command will be ignored if it's not executed in a guild.
  }

}
```