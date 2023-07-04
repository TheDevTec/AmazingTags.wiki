> Here you can find the default GUI.yml.

Here you can find default GUI.yml file and all default settings.
<details>
  <summary>GUI.yml</summary>

```yml
gui:
  title: "!#8602e1&lAmazing!#c148f3!#c148f3&lTags!#f74c34"
  categoryTitle: "!#c148f3&lTags!#f74c34 &7&l- &3%category%"
  
  items:
    preview:
      type: "PLAYER_HEAD"
      displayName: "&5&lSelected tag:"
      lore:
      - "&7Selected: %tag_name%"
      - "&7Tag: %tag_format%"
      - "&7"
      - "&7Rright click to reset tag"
      head:
        type: "PLAYER"
        owner: "%player%"
    default:
      type: "NAME_TAG"
      displayName: "&5&l» &7%tag_name%"
      lore:
      - "&7Info: &f%tag_info%"
      - "&7Tag: &f%tag_format%"
      - ""
      - "%tag_format% &7%player%"
      - ""
      - "%tag_status%"
    next:
      displayName: "&cNext"
      type: "PLAYER_HEAD"
      head:
        type: "VALUES"
        owner: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNmZmNTVmMWIzMmMzNDM1YWMxYWIzZTVlNTM1YzUwYjUyNzI4NWRhNzE2ZTU0ZmU3MDFjOWI1OTM1MmFmYzFjIn19fQ=="
      lore: []
    previous:
      displayName: "&cPrevious"
      type: "PLAYER_HEAD"
      head:
        type: "VALUES"
        owner: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjc2OGVkYzI4ODUzYzQyNDRkYmM2ZWViNjNiZDQ5ZWQ1NjhjYTIyYTg1MmEwYTU3OGIyZjJmOWZhYmU3MCJ9fX0="
      lore: []
```

</details>

### Titles `title` and `categoryTitle`

These titles are displayed when the menu is opened. `categoryTitle` is only used in category menu ([creating categories](./Creating-categories))

```yml
gui:
  title: "!#8602e1&lAmazing!#c148f3!#c148f3&lTags!#f74c34"
  categoryTitle: "!#c148f3&lTags!#f74c34 &7&l- &3%category%"
```








***

## Older versions

<details>
  <summary>Version 1.1</summary>

**We recomend updating plugin to more recent version!**

> Link to downloable jar file: [here](https://github.com/TheDevTec/AmazingTags/releases/tag/1.1)


### Default GUI.yml

<details>
  <summary>GUI.yml</summary>

```yml
GUI:
  # Title of AmazingTags GUI -> /tags
  Title: "!#8602e1&lAmazing!#c148f3!#c148f3&lTags!#f74c34"
  
  Items:
    Preview:
      Name: "&5&lSelected tag:"
      Lore:
      - "&7Selected: %tagname%"
      - "&7Tag: %tag%"
      - "&7"
      - "&7Rright click to reset tag"
      PlayerHead: true
      # Type: ""
      # Head: ""
    Next:
      Name: "&cNext"
      Head: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNmZmNTVmMWIzMmMzNDM1YWMxYWIzZTVlNTM1YzUwYjUyNzI4NWRhNzE2ZTU0ZmU3MDFjOWI1OTM1MmFmYzFjIn19fQ=="
      Lore: []
    Previous:
      Name: "&cPrevious"
      Head: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjc2OGVkYzI4ODUzYzQyNDRkYmM2ZWViNjNiZDQ5ZWQ1NjhjYTIyYTg1MmEwYTU3OGIyZjJmOWZhYmU3MCJ9fX0="
      Lore: []
```

</details>

## Preview item:
This item servers as an informational item (in GUI). You can see what is your selected tag and you can reset your tag to default tag (default tag can be edited in [Config.yml](https://github.com/TheDevTec/AmazingTags/wiki/Config.yml)) <br />
This plugin supports [Heads](https://github.com/TheDevTec/AmazingTags/wiki/Head-support)!<br />
```yml
  Items:
    Preview:
      Name: "&5&lSelected tag:"
      Lore:
      - "&7Selected: %tagname%"
      - "&7Tag: %tag%"
      - "&7"
      - "&7Rright click to reset tag"
      PlayerHead: true
      # Type: ""
      # Head: "" # Head support: https://github.com/TheDevTec/AmazingTags/wiki/Head-support
```

## Next & Previous items
You can use Head of Material!
```yml
  Items:
    Next:
      Name: "&cNext"
      # Type: "STONE"
      Head: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNmZmNTVmMWIzMmMzNDM1YWMxYWIzZTVlNTM1YzUwYjUyNzI4NWRhNzE2ZTU0ZmU3MDFjOWI1OTM1MmFmYzFjIn19fQ=="
      Lore: []
    Previous:
      Name: "&cPrevious"
      # Type: "STONE"
      Head: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjc2OGVkYzI4ODUzYzQyNDRkYmM2ZWViNjNiZDQ5ZWQ1NjhjYTIyYTg1MmEwYTU3OGIyZjJmOWZhYmU3MCJ9fX0="
      Lore: []
```

</details>