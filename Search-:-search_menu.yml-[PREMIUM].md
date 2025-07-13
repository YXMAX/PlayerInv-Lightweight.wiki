# Description
- this file is the pre-search menu which set search name or lore
- Cannot delete and rename
- `title` AND `size` are required
- `vault_slots` are slots
- `vault_items` cannot delete, only can alter the num
- `items` support customizable
- `custom-model-data` support 1.14+

---

# Menu settings


### Menu title
```
menu_title: 'Search menu'
```


### Menu size
```
size: 27
```

---

# Functional button settings
  - `vault_items` set the display in different vault status
  - `name_active` set the display of the name button status when active
  - `lore_active` set the display of the lore button status when active
  - `name_inactive` set the display of the name button status when inactive
  - `lore_inactive` set the display of the lore button status when inactive
  - About item composition, you can check ItemComposition side.
  - `name_button_slot` is used to set which slots to display search name button
  - `lore_button_slot` is used to set which slots to display search lore button
  - Slot settings must not conflict! Please carefully pay attention to the slot positions set.

```
vault_items:
  name_active:
    material: NAME_TAG
    amount: 1
    enchant-glow: true
    display-name: '&6Search item-name'
    lore:
      - '&e- &fEnable to search item-name'
      - '&e- &fSupport vanilla item name'
      - '&e- &fMatching: Fuzzy'
      - ''
      - '&e- &fStatus: &aEnabled'
  lore_active:
    material: ITEM_FRAME
    amount: 1
    enchant-glow: true
    display-name: '&dSearch lore'
    lore:
      - '&e- &fEnable to search specific lore'
      - '&e- &fIt will get if contains the tag'
      - '&e- &fMatching: Fuzzy'
      - ''
      - '&e- &fStatus: &aEnabled'
  name_inactive:
    material: NAME_TAG
    amount: 1
    enchant-glow: false
    display-name: '&6Search item-name'
    lore:
      - '&e- &fEnable to search item-name'
      - '&e- &fSupport vanilla item name'
      - '&e- &fMatching: Fuzzy'
      - ''
      - '&e- &fStatus: &cDisabled'
  lore_inactive:
    material: ITEM_FRAME
    amount: 1
    enchant-glow: false
    display-name: '&dSearch lore'
    lore:
      - '&e- &fEnable to search specific lore'
      - '&e- &fIt will get if contains the tag'
      - '&e- &fMatching: Fuzzy'
      - ''
      - '&e- &fStatus: &cDisabled'
  name_button_slot: 12
  lore_button_slot: 13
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

### Close menu
```
close-menu: true
```

### Run search
  - set to true, when click the button, you will run: enter a tag in chatbar, and get the search result
```
search-button: true
```

---

# Original file
```
menu_title: 'Search menu'
size: 27
vault_items:
  name_active:
    material: NAME_TAG
    amount: 1
    enchant-glow: true
    display-name: '&6Search item-name'
    lore:
      - '&e- &fEnable to search item-name'
      - '&e- &fSupport vanilla item name'
      - '&e- &fMatching: Fuzzy'
      - ''
      - '&e- &fStatus: &aEnabled'
  lore_active:
    material: ITEM_FRAME
    amount: 1
    enchant-glow: true
    display-name: '&dSearch lore'
    lore:
      - '&e- &fEnable to search specific lore'
      - '&e- &fIt will get if contains the tag'
      - '&e- &fMatching: Fuzzy'
      - ''
      - '&e- &fStatus: &aEnabled'
  name_inactive:
    material: NAME_TAG
    amount: 1
    enchant-glow: false
    display-name: '&6Search item-name'
    lore:
      - '&e- &fEnable to search item-name'
      - '&e- &fSupport vanilla item name'
      - '&e- &fMatching: Fuzzy'
      - ''
      - '&e- &fStatus: &cDisabled'
  lore_inactive:
    material: ITEM_FRAME
    amount: 1
    enchant-glow: false
    display-name: '&dSearch lore'
    lore:
      - '&e- &fEnable to search specific lore'
      - '&e- &fIt will get if contains the tag'
      - '&e- &fMatching: Fuzzy'
      - ''
      - '&e- &fStatus: &cDisabled'
  name_button_slot: 12
  lore_button_slot: 13
items:
  glass_1:
    material: YELLOW_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 5
    display-name: ' '
  glass_2:
    material: YELLOW_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 14
    display-name: ' '
  glass_3:
    material: YELLOW_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 23
    display-name: ' '
  glass_4:
    material: DIAMOND_PICKAXE
    amount: 1
    enchant-glow: false
    slot: 16
    display-name: '&aRun search'
    lore:
      - '&e- &fEnter a tag to search'
      - '&e- &fWhich contains the tag will be get'
      - ''
      - '&e- &aClick to enter'
    search-button: true
```
