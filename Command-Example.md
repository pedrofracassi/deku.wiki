Here's a simple ping command:
```js
const Command = require('../structures/command.js');

module.exports = class Ping extends Command {

  constructor(client) {
    super(client);

    // Command name. Shouldn't have spaces or uppercase letters.
    this.name = "ping";

    // Command aliases, a.k.a. other ways to run this command.
    this.aliases = ["pang", "peng", "pong", "pung"];
  }

  // The main command method. All of your command logic goes here.
  // Make sure to follow Deku's Command Standard.
  run(message, args, commandLang, databases, lang) {
    const embed = this.client.getDekuEmbed(message); // Create a Deku Embed
    embed.setDescription(':ping_pong: `...`');
    message.channel.send({embed}).then((newMessage) => {
        embed.setDescription(`:ping_pong: \`${(newMessage.createdAt - message.createdAt)}ms\``)
        newMessage.edit({embed});
    });
  }

  // The canRun method is useful for commands that have restrictions (e.g. only work in guilds).
  // If your command has no restrictions, you can just ommit this method.
  canRun(message, args) {
    return message.guild ? true : false;
  }

}
```