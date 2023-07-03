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

For this example I'm going to use tags that we created in [`Editing Tag item options`](./Tag-item-options) example.


```yml
categories:
  prefixy:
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
      - "&7Zde naleznete tagy související s RPG"
      - "&7Tyto tagy se dají získat pouze na RPG serveru"
      slot: 22
    special: "ALL"
  all:
    content: [] 
    item:
      displayName: "#898ec6&l» &7All tags"
      type: "YELLOW_STAINED_GLASS_PANE"
      lore:
      - "&7"
      - "&7Zde naleznete všechny tagy"
      slot: 24
    special: "ALL"
```