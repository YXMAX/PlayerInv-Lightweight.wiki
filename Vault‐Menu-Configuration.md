# Description
- Main.yml is the main file of MainGUI
- `vault_page_2.yml` `vault_page_3.yml` always similar Main.yml, even check_memu
- Cannot delete and rename
- `title` AND `size` are required
- `vault_set` are slots with vault number 
- `vault_items` cannot delete, only can alter the num
- `items` support customizable
- `custom-model-data` support 1.14+

---

# Menu settings


### Menu title
```
menu_title: 'Main GUI'
```


### Menu size
```
size: 36
```

---

# Functional button settings
  - `vault_items` set the display in different vault status
  - `large_locked` set the display in locked large vault status
  - `large_unlocked` set the display in unlocked large vault status
  - `medium_locked` set the display in locked medium vault status
  - `medium_unlocked` set the display in unlocked medium vault status
  - About item composition, you can check ItemComposition side.
  - `large_vault_set` is used to set the connection between slot and the corresponding ID of a large vault, such as' 3:1', which is the third slot in the menu to set the large-vault[1]
  - `medium_vault_set` is used to set the connection between slot and the corresponding ID of a medium vault, such as' 3:1', which is the third slot in the menu to set the medium-vault[1]
  - Slot settings must not conflict! Please carefully pay attention to the slot positions set.

```
vault_items:

  large_locked:
    //If use CustomHead material:PLAYER_HEAD
    //PLAYER_HEAD only for 1.13+
    //1.12, is SKULL_ITEM
    material: PLAYER_HEAD
    //1.12 need to add item-subid
    item-subid: 3
    head-textures: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6.....
    amount: 1
    enchant-glow: false
    // %vault_num% is using for display vault number
    display-name: '&6Large vault [ &a%vault_num% &6]'
    lore:
      - '&e- &fItems and weapons can be stored'
      - '&e- &fVault sizes: &a54'
      - ''
      - '&e- &cLocked'

  large_unlocked:
    material: WHITE_SHULKER_BOX
    amount: 1
    enchant-glow: false
    display-name: '&6Large vault [ &a%vault_num% &6]'
    lore:
      - '&e- &fItems and weapons can be stored'
      - '&e- &fEmpty slots: &a%remain_slot%&d/&b54'
      - ''
      - '&e- &6Left-Click &8Open-vault'
      - '&e- &dShift+Right-Click &8Alter-attribute'

  medium_locked:
    material: ENDER_CHEST
    amount: 1
    enchant-glow: false
    display-name: '&dMedium vault [ &a%vault_num% &6]'
    lore:
      - '&e- &fItems and weapons can be stored'
      - '&e- &fVault sizes: &a27'
      - ''
      - '&e- &cLocked'

  medium_unlocked:
    material: CHEST
    amount: 1
    enchant-glow: false
    display-name: '&dMedium vault [ &a%vault_num% &d]'
    lore:
      - '&e- &fItems and weapons can be stored'
      - '&e- &fEmpty slots: &a%remain_slot%&d/&b27'
      - ''
      - '&e- &6Left-Click &8Open-vault'
      - '&e- &dShift+Right-Click &8Alter-attribute'
  large_vault_set: ##slot : vault_num
    - '3:1'
    - '4:2'
    - '5:3'
    - '6:4'
    - '7:5'
    - '12:6'
    - '13:7'
    - '14:8'
    - '15:9'
    - '16:10'

  medium_vault_set: ##slot : vault_num
    - '21:1'
    - '22:2'
    - '23:3'
    - '24:4'
    - '25:5'
    - '30:6'
    - '31:7'
    - '32:8'
    - '33:9'
    - '34:10'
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

### Execute Commands
  - Prefix `[console]` to run as console, `[op]` as OP, `[player]` as player
  - No prefix defaults to player
  - `%player%` is replaced with the player name; PAPI variables are supported
```
#Left-click command
command: '[console] give %player% stone 1'
left-click-commands: '[console] give %player% stone 1'

#Right-click command
right-click-commands: '[console] give %player% stone 1'

#Shift+Left-click command
shift-left-click-commands: '[console] give %player% stone 1'

#Shift+Right-click command
shift-right-click-commands: '[console] give %player% stone 1'

#Multiple commands supported
left-click-commands:
  - '[console] give %player% stone 1'
  - '[console] give %player% diamond_sword 1'
```

### Close menu
```
close-menu: true
```


### Open other menu
  - need to fill the menu file name （not include .yml）
```
open-menu: vault_page_2
```

---

# Original file
```
######################################################
###
### As the Main menu of plugin, this menu cannot delete and alter the file name
### vault_items is the important vault display, vault_set is the important vault set with slots
### vault_items's information cannot delete, it will send error
### you can change material, amount, lore or display-name even custom-model-data
### items's column can customize any items but cannot add command currently
### menu_title and size are must exist!
### you can add some new menu file in vault_menu folder, if you need open that menu
### just add open-menu: (file-name) with a item to open new menu.
###
### menu has two language: Chinese-Simplified and English
### if you just reload, it cannot change menu language.
### if you need another language file, please change the plugin config
### and delete two menu folder(vault_menu and check_menu) to summon new menu file.
### custom-model-data only support upper version 1.14
### if you need item-id lower 1.13 version, add item-subid: [num] to items
###
### If the server is 1.12 and a custom head needs to be used
### Please set material to SKULL_ITEM
### And add [item-subid: 3] to ensure the use of Steve's head
### And add head-textures: Base64Code..
######################################################
menu_title: 'Vault main GUI'
size: 36
vault_items:
  large_locked:
    material: BLACK_SHULKER_BOX
    amount: 1
    enchant-glow: false
    display-name: '&6Large Vault [ &a%vault_num% &6]'
    lore:
      - '&e- &fItems and weapons can be stored'
      - '&e- &fVault sizes: &a54'
      - ''
      - '&e- &cLocked'
    custom-model-data: '0'
  large_unlocked:
    material: WHITE_SHULKER_BOX
    amount: 1
    enchant-glow: false
    display-name: '&6Large Vault [ &a%vault_num% &6]'
    lore:
      - '&e- &fItems and weapons can be stored'
      - '&e- &fEmpty slots: &a%remain_slot%&d/&b54'
      - ''
      - '&e- &6Left-Click &8Open-vault'
      - '&e- &dShift+Right-Click &8Alter-attribute'
  medium_locked:
    material: ENDER_CHEST
    amount: 1
    enchant-glow: false
    display-name: '&dMedium Vault [ &a%vault_num% &d]'
    lore:
      - '&e- &fItems and weapons can be stored'
      - '&e- &fVault sizes: &a27'
      - ''
      - '&e- &cLocked'
  medium_unlocked:
    material: CHEST
    amount: 1
    enchant-glow: false
    display-name: '&dMedium Vault [ &a%vault_num% &d]'
    lore:
      - '&e- &fItems and weapons can be stored'
      - '&e- &fEmpty slots: &a%remain_slot%&d/&b27'
      - ''
      - '&e- &6Left-Click &8Open-vault'
      - '&e- &dShift+Right-Click &8Alter-attribute'
  large_vault_set: #Slot : Vault_number ,must have ' ' to warp, if not, it will not enable
    - '3:1'
    - '4:2'
    - '5:3'
    - '6:4'
    - '7:5'
    - '12:6'
    - '13:7'
    - '14:8'
    - '15:9'
    - '16:10'
  medium_vault_set: #Slot : Vault_number must have ' ' to warp, if not, it will not enable
    - '21:1'
    - '22:2'
    - '23:3'
    - '24:4'
    - '25:5'
    - '30:6'
    - '31:7'
    - '32:8'
    - '33:9'
    - '34:10'
items:
  glass_1:
    material: PINK_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 1
    display-name: '&dItem Search'
    custom-model-data: '0'
    open-summarize: true
    lore:
      - '&e- &fThe plugin will track the items in your vaults'
      - '&e- &fYou can type a tag to search everything you want'
  glass_2:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 10
    display-name: ' '
  glass_3:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 19
    display-name: ' '
  glass_4:
    material: RED_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 28
    display-name: '&cClose menu'
    close-menu: true
  glass_5:
    material: ORANGE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 9
    display-name: '&eShared vault'
    open-share: true
    custom-model-data: '0'
    lore:
      - '&e- &fUse shared vault by other players'
      - '&e- &fExchange items in shared vault between your friends!'
  glass_6:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 18
    display-name: ' '
  glass_7:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 27
    display-name: ' '
  glass_8:
    material: LIME_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 36
    display-name: '&aNext page'
    open-menu: vault_page_2
```
