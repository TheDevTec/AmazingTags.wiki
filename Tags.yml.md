# Tags.yml
> And everything related to this file

<details>
  <summary>Tags.yml file</summary>
<br />

```yml
#### EXAMPLE
#tags:
#  example:
#    # The format you want the tag to have
#    tag: "&4&lOwner &8&l|&7"
#    # Information that will appear instead of %tag_info% in gui
#    info: "Owner tag"
#    enabled: true # ALL TAGS WITHOUT THIS SETTING ARE ENABLED
#
#    # These options are not needed. For example if you want something special for one specific tag
#    permission: "specialperm.tag.owner"
#    # Special Name, used instead of path name. 
#    # Example: official name is superTag05 but you don't want player to see this. So you can use this.
#    name: "SuperExample"
#
#    # Special actions when tag is selected
#    select:
#      commands: []
#      messages: []
#    
#    # You can find all item options here: https://github.com/TheDevTec/TheAPI/wiki/ItemMaker
#    item:
#      type: "DIAMOND" # YOU ALWAYS NEED TYPE IF YOU WANT TO CHANGE SOMETHING (just name or lore).
#      # displayName will be on material in GUI
#      displayName: "&7&l» %tag_name%"
#      lore: []
#      # If you want to have HEAD as item, you need to set type to "PLAYER_HEAD"¨
#      # and use these settings:
#      head: 
#        type: ""
#        owner: ""

tags:
  default:
    tag: "&7&lPlayer &8&l|&7"
    info: "Default tag"
    enabled: true # ALL tags enabled unless specified otherwise

#categories:
#  test:
#    # Add here all the tags you want to put in the category
#    content:
#    - "Owner"
#    - "quest_2"
#
#    ## Special option:
#    # This option can show special group of tags, ALL or PERM
#    #   ALL - will show all tags
#    #   PERM - just tags that player can use (if player can see tag and can't use it, it won't show in this category)
#    special: "ALL"
#    ## Permissions:
#    # Special permission to OPEN this category in menu (not needed)
#    permission: ""
#    # Special permission to SEE this category in menu (not needed) (menu could look bit ugly)
#    see_permission:
#    ## Item options:
#    # All item settings here: https://github.com/TheDevTec/TheAPI/wiki/ItemMaker
#    item:
#      type: "PAPER"
#      displayName: "Test category"
#      lore:
#      - "amazing category, CLICK!!"
#      # If slot is -1, GUI will automatically add items in order (like tags)
#      slot: 5
```

</details>

## Tag settings

There is no need to use all available settings. The only think you need to set is tag's format.
```yml
tags:
  default:
    tag: "THIS"
```
All other settings are completely optional. But this page is going to show you some examples. You can create 

### Example 1
> We're starting slowly
<!-- ![obrazek](https://github.com/TheDevTec/AmazingTags/assets/57571924/4cae2533-704b-4afc-a1f3-af2790eee770) -->
```yml
tags:
  default:
    tag: "&7&lPlayer &8&l|&7"
    info: "Default tag"
    enabled: true # ALL tags enabled unless specified otherwise
```
What is info? As you can see in GUI.yml. In default item's lore is something like `%tag_info%`. So the text you write under the path `info` is gona replace placeholder `%tag_info%`. In menu this is gona look like this:

<img src="https://github.com/TheDevTec/AmazingTags/assets/57571924/4cae2533-704b-4afc-a1f3-af2790eee770" alt="Example 1 image" width="351" height="267">


### Example 2
> Some special commands and messages? What?
```yml
tags:
  example:
    tag: "&eExample tag &8&l|&7"
    select:
      commands:
      - "say Selected Exampe tag"
      messages:
      - "Custom message! You selected Eample tag!! Wooo!!"
```
Yes. You can add special commands and messages. These are executed after selecting the tag.

<img src="https://github.com/TheDevTec/AmazingTags/assets/57571924/a526a8d8-bbe6-494e-b2e0-ac5a76444c38" alt="Example 2 image" width="351" height="267">



***

<!-- Older versions and examples -->

## Older versions

<details>

<summary> Version 1.1</summary>

> Link to downloable file: [here](https://github.com/TheDevTec/AmazingTags/releases/tag/1.1)

### Default Tags.yml (Plugin version [1.1](https://github.com/TheDevTec/AmazingTags/releases/tag/1.1))

<details>
  <summary>Tags.yml file</summary>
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


</details>