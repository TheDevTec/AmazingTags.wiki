Here you can find default Tags.yml and explanations of some options in the config.


***
### Default Tags.yml (Plugin version [1.1](https://github.com/TheDevTec/AmazingTags/releases/tag/1.1))

<details>
  <summary>Tags.yml</summary>
<br />

```
#    EXAMPLE:
#Tags:
#  example:
#    # Tag format that it will use
#    Tag: "&4&lOwner &8&l|&7"
#    # Information that will appear in GUI. Use %info% for this text to appear.
#    Info: "Owner tag"
#    # You can enable or disable tag
#    Enabled: true
#
#    # This options are not needed. Just if you want something special for one specific tag...
#    Permission: "specialperm.tag.owner"
#    Name will be on material in GUI
#    Name: ""
#    Lore: []
#    Type: "DIAMOND"
#    Head: ""
#    Select:
#      Commands: []
#      Messages: []

Tags:
  Owner:
    Tag: "&4&lOwner &8&l|&7"
    Info: "Owner tag"
    Enabled: true
```

</details>

## Examples:

### Example #1
_This example uses Default tag format from [Config.yml](https://github.com/TheDevTec/AmazingTags/wiki/Config.yml)_
```
Tags:
  Example1:
    Tag: "&4&lOwner &8&l|&7"
    Info: "Owner tag"
```

<img src="https://i.imgur.com/tef0ttR.png" alt="Example2" width="351" height="267">

***

### Example #2
_This example is using more settings. (custom name, material, lore)_

```
Tags:
  Example2:
    Tag: "&6&lCustomTag &8&l|&7"
    Info: "Custom tag"
    Name: "&6&lCustomTag &8&l|&7"
    Lore:
   - "&7This is CustomTag!!!"
    - "&7"
    - "%tag% %player%"
    Type: "DIAMOND"
```

<img src="https://i.imgur.com/DclrYrb.png" alt="Example3" width="354" height="273">

***


### Example #3
_This example is using [head](https://github.com/TheDevTec/AmazingTags/wiki/Head-support) from the [Head Database](https://www.spigotmc.org/resources/head-database.14280/) plugin. More info about heads [here](https://github.com/TheDevTec/AmazingTags/wiki/Head-support)._
```
Tags:
  Example3:
    Tag: "!#12aa00&lAmazing tag!#02bbdc &8&l|&7"
    Info: "Amazing tag"
    Head: "hdb:13476"
```

<img src="https://i.imgur.com/g2CN6ry.png" alt="Example4" width="400" height="270">