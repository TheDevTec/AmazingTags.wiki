# Description
This plugin allows you to create tags for players. The player can then choose a tag to which he has permission. Tags are selected from menu that will show after executing command `/tag`.
This plugin is very easy to set up and offers a lot of configurable options. You can easily create a new tag in-game.

> What is tag?

Tag can be a text that appears, for example, before a players's name. Player can select special tag from menu and in Tags.yml you are setting items (that will appear in menu) and tag formats.

</br></br>

### Required

* [TheAPI](https://www.spigotmc.org/resources/%E2%9C%85-theapi-%E2%9C%85-1-7-10-latest.72679/)
* **Optional:**
     * [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) - In our plugin you do not need PlaceholderAPI plugin to use our placeholders, but in other plugins you do need this plugin 😝 
     * [ServerControlReloaded ](https://www.spigotmc.org/resources/%E2%9A%A1-server-control-reloaded-%E2%9A%A1-1-7-10-latest.71147/)- Our plugin that supports HEX and Gradient colors in chat

</br></br>

## Features

* Great colours! You can create a tag with Hex and Gradient colours (Now only for ServerControlReloaded chat)
* Translatable and fully customizable items in GUI
* Customizable messages, commands, and sound when you select a tag
* Customizabĺe tag item in GUI. You can create a custom head or item with a custom name and lore. Or you can just have the default item (Config.yml)
* Plugin supports [HeadDatabase](https://www.spigotmc.org/resources/head-database.14280/) heads!
* Active development

</br></br>

### Commands:
* /Tags Help - Prints these messages
* /Tags - Open GUI
* /Tags Reload - Reload configs
* /Tags Create <name> <format> - Create new tag​

### Permissions:
Main - Can be edited in Config.yml. Default: `amazingtags.command`<br />
Reload - `amazingtags.reload`<br />
Create - `amazingtags.create`<br />
Tag permission - In Config.yml. Default: `amazingtags.tag.%tagname%​`<br />

### Placeholders:
| Placeholder | Description |
| --- | --- |
| `%amazingtags_tag_format%` | Tag's format from Tags.yml |
| `%amazingtags_tag_info` | Tag's information text |
| `%amazingtags_tag_name%` | Tag's name, used path name or special 'name' setting |
| `%amazingtags_tag_status%` | Tag's status |


### Configuration
* [Tag configuration](Tag-configuration)
* [GUI.yml](GUI.yml)
* Config.yml