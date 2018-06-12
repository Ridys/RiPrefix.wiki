### Default config.yml file is:
```yaml
main:
  left-chat-text: "&6["
  right-chat-text: "&6]"
  left-tab-text: "&c["
  right-tab-text: "&c] "
  coloredtags: false
misc:
  min-prefix-length: 3
  max-prefix-length: 16
  ignore-prefixes:
    - Admin
    - Moderator
lang:
  help_title: "Commands Help"
  help_help: "This help page"
  help_clear: "Clear current prefix"
  help_me: "Set prefix for you"
  help_set: "Set prefix for player"
  help_reset: "Reset player prefix"
  help_reload: "Reload RiPrefix config"
  perm: "§cYou don't have permission to use this command."
  corrupted: "§cERROR: Player not found!"
  changed: "§aYour prefix has been successfully changed!"
  deleted: "§dYour prefix has been removed!"
  opchange: "§dPlayer's prefix has been changed!"
  reset: "§aPlayer's prefix has been reset!"
  forbidden: "§cThe prefix contains forbidden words."
  length_check_failed: "§cThe prefix can contain at least 3 characters and not more than 16 characters."
  player_only: "§cOnly players can use this"
version: 3
```
## Main section
![RiPrefix_demo](https://dmitry.win/ridys/riprefix/main.gif)
* **left-chat-text** - adds any additional characters to the prefix **in the chat** on the **left** side of the prefix
* **right-chat-text** - adds any additional characters to the prefix **in the chat** on the **right** side of the prefix
* **left-tab-text** - adds any additional characters to the prefix **in the tab-list** on the **left** side of the prefix
* **right-tab-text** - adds any additional characters to the prefix **in the tab-list** on the **right** side of the prefix
* **coloredtags** - write "true" if plugin ColoredTags is installed. This plugin allows you to set prefixes in tab-list.
## Misc section 
* **min-prefix-length** - the number that specifies the minimum number of characters in the prefix.
* **max-prefix-length** - the number that specifies the maximum number of characters in the prefix.
* **ignore-prefixes** - blacklist of words that will be blocked in prefixes. This type of check works only in the "/rips me" command.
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
* **forbidden** - message, when a player uses banned words in the prefix
* **length_check_failed** - message, when the length of the prefix exceeds the specified values in the config
* **player_only** - message, when the console tries to execute a command that is only available to players
***

**NOTE: Please use §, not & to pick color in message. This will be fixed in the following updates, sorry.**