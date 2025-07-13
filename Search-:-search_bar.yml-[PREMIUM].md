# Description
- this file is the search result nav_bar menu file
- Cannot delete and rename
- `title` AND `size` are required
- `items` support customizable
- `slot` only set in 45-54
- `custom-model-data` support 1.14+

---

# Menu settings


### Menu title
```
menu_title: 'Vault settings'
```


### Menu size
```
size: 36
```

---

# Custom item-component
  - Customizable item is in `items` section


### Item material
```
material: PLAYER_HEAD
```


### Item amount
```
amount: 1
```


### Item slot
  - only can set between 45 and 54
```
slot: 1
```


### Item display-name
```
display-name: '&fPlayerinv'
```


### Item lore
```
lore:
  - '&e- &fThis is Lore'
```


### Head-textures
  - Only work for PLAYER_HEAD (1.13+) || SKULL_ITEM (1.12)
  - 1.12 need to set item-subid:3
```
head-texture: 'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7In...'
```


### Enchant glow
```
enchant-glow: true
```

### Next page
```
next-page: true
```

### Previous page
```
previous-page: true
```

---

# Original file
```
items:
  glass_1:
    material: RED_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 46
    display-name: '&cPrevious'
    previous-page: true
  glass_2:
    material: RED_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 47
    display-name: '&cPrevious'
    previous-page: true
  glass_3:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 48
    display-name: ' '
  glass_4:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 49
    display-name: ' '
  glass_5:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 50
    display-name: ' '
  glass_6:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 51
    display-name: ' '
  glass_7:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 52
    display-name: ' '
  glass_8:
    material: LIME_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 53
    display-name: '&aNext'
    next-page: true
  glass_9:
    material: LIME_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 54
    display-name: '&aNext'
    next-page: true
```
