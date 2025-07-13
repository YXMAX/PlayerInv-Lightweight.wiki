# Description
- this file is the share-vault set member menu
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
menu_title: 'Vault settings'
```


### Menu size
```
size: 36
```

---

# Functional button settings
  - `vault_items` set the display in different vault status
  - `vault_member` set the display of the member in vault
  - About item composition, you can check ItemComposition side.
  - `slot_set` is used to set which slots to display member
  - Slot settings must not conflict! Please carefully pay attention to the slot positions set.

```
vault_items:
  vault_member:
    display-name: '  &6%vault_member%'
    lore:
      - '&e- &fVault permission: %vault_permission%'
      - ''
      - '&e- &aLeft-Click &7Alter permission'
      - '&e- &dShift + Right-Click &7Remove member'
  slot_set:
    - 11
    - 12
    - 13
    - 14
    - 15
    - 16
    - 17
    - 20
    - 21
    - 22
    - 23
    - 24
    - 25
    - 26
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

### Run command
  - Add `command: ` to run command
  - Only can run a command
  - Prefix: `[console]`, `[op]`, `[player]`
  - Default prefix is run by player
  - `%player%` replace to `Player-Name`
  - PlaceholderAPI supported
```
command: [console] give %player% stone 1
```

### Previous menu
```
previous-menu: true
```

### Remove vault
  - set to true, when click the button, you will open the confirm menu to confirm the vault-remove
```
remove-vault: true
```

---

# Original file
```
menu_title: 'Vault settings'
size: 36
vault_items:
  vault_member:
    display-name: '  &6%vault_member%'
    lore:
      - '&e- &fVault permission: %vault_permission%'
      - ''
      - '&e- &aLeft-Click &7Alter permission'
      - '&e- &dShift + Right-Click &7Remove member'
  slot_set:
    - 11
    - 12
    - 13
    - 14
    - 15
    - 16
    - 17
    - 20
    - 21
    - 22
    - 23
    - 24
    - 25
    - 26
items:
  invite_player:
    material: ORANGE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 1
    display-name: '&aInvite players to join the vault'
    invite-player: true
  remove_vault:
    material: RED_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 10
    display-name: '&cRemove vault'
    remove-vault: true
  glass_3:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 19
    display-name: ' '
  return_main:
    material: LIME_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 28
    display-name: '&aPrevious menu'
    previous-menu: true
```
