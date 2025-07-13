# Description
- this file is the share-menu main menu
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
menu_title: 'Main GUI'
```


### Menu size
```
size: 36
```

---

# Functional button settings
  - `vault_items` set the display in different vault status
  - `share_vault_owner` set the display of the vault status if is the owner
  - `share_vault_member` set the display of the vault status if is member
  - About item composition, you can check ItemComposition side.
  - `vault_slots` is used to set which slots to display vault
  - Slot settings must not conflict! Please carefully pay attention to the slot positions set.

```
vault_items:
  share_vault_owner:
    material: WHITE_SHULKER_BOX
    amount: 1
    enchant-glow: true
    display-name: '&6Shared Vault [ &a%vault_num% &6]'
    lore:
      - '&e- &fMember amount: &a%vault_member_amount%'
      - '&e- &fMember list: &7%vault_member%'
      - ''
      - '&e- &aLeft-Click &8Open shared vault'
      - '&e- &dRight-Click &8VaultMember settings'
    custom-model-data: '0'
  share_vault_member:
    material: ORANGE_SHULKER_BOX
    amount: 1
    enchant-glow: false
    display-name: "&f&n%vault_player%&6 's Shared Vault [ &a%vault_num% &6]"
    lore:
      - '&e- &fMember amount: &a%vault_member_amount%'
      - '&e- &fMember list: &7%vault_member%'
      - '&e- &fYour permission: %vault_permission%'
      - ''
      - '&e- &aLeft-Click &8Open shared vault'
    custom-model-data: '0'
  vault_slots:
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

### Close menu
```
close-menu: true
```

### Create share-vault
  - set to true, when click the button, you will open the confirm menu to confirm the vault-create
```
open-vault-create: true
```

---

# Original file
```
menu_title: 'Shared vault'
size: 36
vault_items:
  share_vault_owner:
    material: WHITE_SHULKER_BOX
    amount: 1
    enchant-glow: true
    display-name: '&6Shared Vault [ &a%vault_num% &6]'
    lore:
      - '&e- &fMember amount: &a%vault_member_amount%'
      - '&e- &fMember list: &7%vault_member%'
      - ''
      - '&e- &aLeft-Click &8Open shared vault'
      - '&e- &dRight-Click &8VaultMember settings'
    custom-model-data: '0'
  share_vault_member:
    material: ORANGE_SHULKER_BOX
    amount: 1
    enchant-glow: false
    display-name: "&f&n%vault_player%&6 's Shared Vault [ &a%vault_num% &6]"
    lore:
      - '&e- &fMember amount: &a%vault_member_amount%'
      - '&e- &fMember list: &7%vault_member%'
      - '&e- &fYour permission: %vault_permission%'
      - ''
      - '&e- &aLeft-Click &8Open shared vault'
    custom-model-data: '0'
  vault_slots:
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
  create_vault:
    material: LIME_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 1
    display-name: '&aCreate a shared vault'
    custom-model-data: '0'
    open-vault-create: true
    lore:
      - '&e- &fCreate your own shared vault'
      - '&e- &fInvite players to use the shared vault'
      - '&e- &fManaged access permissions for all vault members'
      - '&e- &fDifferent permissions access different slots in the vault'
      - '&e- &fYour points: &a%playerinv_point%'
  glass_1:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 10
    display-name: ' '
  glass_2:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 19
    display-name: ' '
  return_main:
    material: ORANGE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 28
    display-name: '&ePrevious menu'
    previous-menu: true
  vault_introduce:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 9
    display-name: '&aShared vault notice'
    custom-model-data: '0'
    lore:
      - '&e- &fMembers of the shared vault'
      - '&e- &fhave four types of permissions:'
      - '&e- &cLOW &aMEDIUM &bHIGH &dMAX'
      - '&e- &fLOW permission can only access'
      - '&e- &fthe first line of the shared vault, and so on.'
      - '&e- &fSlot positions without corresponding permissions'
      - '&e- &fwill be blocked and cannot be placed.'
      - '&e- &fMember permissions can only be adjusted by the vault owner.'
  close_menu:
    material: RED_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 36
    display-name: '&cClose menu'
    close-menu: true
```
