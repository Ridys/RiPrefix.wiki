### Default config.yml file is:
```yaml
main:
  mode: 0
  coloredtags: false
lang:
  help_title: "Commands Help"
  help_help: "This help page"
  help_me: "Set prefix for you"
  help_set: "Set prefix for player"
  help_reset: "Reset player prefix"
  help_reload: "Reload RiPrefix config"
  perm: "You don't have permission to use this command."
  corrupted: "The mode of the plugin is not correct. Check the configuration."
  changed: "§aYour prefix has been successfully changed!"
  deleted: "§dYour prefix has been removed!"
  opchange: "§dPlayer's prefix has been changed!"
  reset: "§aPlayer's prefix has been reset!"
```
## Main section
* **mode** - choose your permissions plugin. Currently supported: PermissionsEx (**0**) and GroupManager (**1**).
* **coloredtags** - write "true" if plugin ColoredTags is installed
## Language section
* **help_title** - header in the help page
* **help_help** - description "/rips" command
* **help_me** - description "/rips me" command
* **help_set** - description "/rips set" command
* **help_reset** - description "/rips reset" command
* **help_reload** - description "/rips reload" command
* **perm** - message, when player do not have permission
* **corrupted** - message, when "mode" in configuration selected incorrect
* **changed** - message, when player successfully writes "/rips me" command
* **deleted** - message, when player repeat "/rips me" command
* **opchange** - message, when console or player successfully writes "/rips set" command
* **reset** - message, when console or player successfully writes "/rips reset" command
***

**NOTE: Please use §, not & to pick color in message. This will be fixed in the following updates, sorry.**