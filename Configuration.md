### Default config.yml file is:
```yaml
main:
  left-chat-text: "&6["
  right-chat-text: "&6]"
  left-tab-text: "&c["
  right-tab-text: "&c] "
  coloredtags: false
lang:
  help_title: "Commands Help"
  help_help: "This help page"
  help_clear: "Clear current prefix"
  help_me: "Set prefix for you"
  help_set: "Set prefix for player"
  help_reset: "Reset player prefix"
  help_reload: "Reload RiPrefix config"
  perm: "You don't have permission to use this command."
  corrupted: "§cERROR: Player not found!"
  changed: "§aYour prefix has been successfully changed!"
  deleted: "§dYour prefix has been removed!"
  opchange: "§dPlayer's prefix has been changed!"
  reset: "§aPlayer's prefix has been reset!"
version: 1
```
## Main section
![RiPrefix_demo](https://dmitry.win/ridys/riprefix/main.gif)
* **left-chat-text** - adds any additional characters to the prefix **in the chat** on the **left** side of the prefix
* **right-chat-text** - adds any additional characters to the prefix **in the chat** on the **right** side of the prefix
* **left-tab-text** - adds any additional characters to the prefix **in the tab-list** on the **left** side of the prefix
* **right-tab-text** - adds any additional characters to the prefix **in the tab-list** on the **right** side of the prefix
* **coloredtags** - write "true" if plugin ColoredTags is installed. This plugin allows you to set prefixes in tab-list.
## Language section
* **help_title** - header in the help page
* **help_help** - description "/rips" command
* **help_clear** - description "/rips clear" command
* **help_me** - description "/rips me" command
* **help_set** - description "/rips set" command
* **help_reset** - description "/rips reset" command
* **help_reload** - description "/rips reload" command
* **perm** - message, when player do not have permission
* **corrupted** - message, when commands /rips set or /rips reset couldn't find player on server
* **changed** - message, when player successfully writes "/rips me" command
* **deleted** - message, when player repeat "/rips me" command
* **opchange** - message, when console or player successfully writes "/rips set" command
* **reset** - message, when console or player successfully writes "/rips reset" command
***

**NOTE: Please use §, not & to pick color in message. This will be fixed in the following updates, sorry.**