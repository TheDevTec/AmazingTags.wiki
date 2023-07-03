> Setting up `categories`


<details>
  <summary>All options</summary>

```yml
#categories:
#  test:
#    # Add here all the tags you want to put in the category
#    content:
#    - "Owner"
#    - "quest_2"
#
#    ## Special option
#    # This option can show special group of tags, ALL or PERM
#    #   ALL - will show all tags
#    #   PERM - just tags that player can use (if player can see tag and can't use it, it won't show in this category)
#    special: "ALL"
#
#    ## Permissions:
#    # Special permission to OPEN this category in menu (not needed)
#    permission: ""
#    # Special permission to SEE this category in menu (not needed) (menu could look bit ugly)
#    see_permission: ""
#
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

There is no need to use all available settings. The only think you need to set is item and content.

```yml
categories:
  test:
    content:
    - "Owner"
    - "quest_2"
    item:
      type: "PAPER"
      displayName: "Test category"
      lore:
      - "amazing category, CLICK!!"
      slot: 5
```

All other settings are completely optional. But this page is going to show you some examples anyway.

### But first something about `special`!
> What is that? Where do I find that?

```yml
categories:
  test:
    content: []
    special: "THIS" # THIS!!
    item:
      type: ""
      displayName: ""
      lore: []
      slot: 5
```

#### Options

| `special` | Meaning |
| --- | --- |
| ALL | Will show all tags. Does not depend on permission |
| PERM | Just tags that player can use (if player can see tag and can't use it, it won't show in this category) |

> How about some combinations?

| `special` | `content` | Meaning |
| --- | --- | --- |
| ALL | [] _that means empty_ | Will show all tags |
| ALL | not empty | Will show all tags from `content` list |
| PERM | [] | Will show all tags that player can use |
| PERM | not empty | Will show all tags from `content` list that player can use |


***


## Example

For this example I'm going to use tags that we created in [`Setting up Tags`](./Setting-up-Tags) example.

<details>
  <summary>Tags that we created.</summary>

```yml
tags:
  default:
    tag: "&7&lPlayer &8&l|&7"
    info: "Default tag"
    enabled: true # ALL tags enabled unless specified otherwise
  example:
    tag: "&eExample tag &8&l|&7"
    select:
      commands:
      - "say Selected Exampe tag"
      messages:
      - "Custom message! You selected Eample tag!! Wooo!!"
  superSteve:
    tag: "&c&lSuper&f&lSteve &7&l|"
    name: "Super Steve" # "Super Steve" looks better than "superSteve" right? :D
    item:
      type: "PLAYER_HEAD"
      head:
        type: "VALUES"
        owner: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTlmNGQ4YjlkZjJmOGMzZjBhYTNlNDAwOTFmNzhmZTc3OTc4Y2FkY2IwMGFjMmY0OWU4ZTIxNWI4NTIwMzZlNSJ9fX0="
  devtec:
    tag: "!#15de95&lDevTec!#12f3e6 &7&l|"
    item:
      type: "EMERALD"
  custom:
    tag: "&2&lTotalyCustom &7&l|"
    info: "Fully modified tag!"
    name: "Modify? Not modify!"
    item:
      type: "SUNFLOWER"
      displayName: "&4&l» %tag_format% &4&l«"
      lore:
      - "&7Format: &f%tag_format%"
      - "&7Info:"
      - "  &7• &f%tag_info%"
      - "  &7• %tag_status%"
      - ""
      - "%tag_format% &7%player%"
```

</details>

So we are going to create something like this:

```yml
categories:
  ranks:
    content:
    - "default"
    - "devtec"
    item:
      displayName: "#898ec6&l» &7Admin ranks"
      type: "ORANGE_STAINED_GLASS_PANE"
      lore:
      - "&7"
      - "&7Hee you can find all admin ranks"
      slot: 20
    special: "ALL"
  rpg:
    content:
    - "example"
    - "superSteve"
    - "custom"
    item:
      displayName: "#898ec6&l» &7RPG tags"
      type: "LIME_STAINED_GLASS_PANE"
      lore:
      - "&7"
      - "&7Here you can find all RPG tags"
      slot: 22
    special: "ALL"
  all:
    content: [] 
    item:
      displayName: "#898ec6&l» &7All tags"
      type: "YELLOW_STAINED_GLASS_PANE"
      lore:
      - "&7"
      - "&7Here you can find everything"
      slot: 24
    special: "ALL"
```

After `/Tags` command we will see this:

<img src="https://github.com/TheDevTec/AmazingTags/assets/57571924/47f33da0-65c7-406c-af32-968be56e40b8" alt="Menu image" width="348" height="253">

Three items in menu. Three categories. After clicking on one of them, a menu with individual tags will open.
