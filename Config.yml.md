## Prefix
```
Prefix: '&f[&ePlayerInv&f] '
```

---

## Language
  - Filled corresponds to the file name in the 'locale' folder
  - Default 2 languages: `en-US` `zh-CN`
  - Can create files in other languages by oneself
```
Language: en-US
```

---

## Debug mode
  - Only for Developer or BUG attend

```
Debug-mode: false
```

---

## Voucher settings
```
Voucher:
  Enabled: true
  # Lage-Voucher
  large:
    material: PAPER
    # Item is enchant-glowing
    enchant-glow: true
    custom-model-data: 0
  # Medium-Voucher
  medium:
    material: PAPER
    # Item is enchant-glowing
    enchant-glow: true
    custom-model-data: 0
  # Voucher as dropped-item to drop at the player location
  Natural_drop: false
  # Show title when use voucher
  Title: true
  # Voucher recognition player
  Set-owner: true
  Support-outdated-vouchers: false
```

---

## Vault settings
  - Set vault can change name
  - Set vault allowed-action
  - Set the max amount of vault to show
  - If the menu-value to be displayed when setting the menu exceeds this value, it will not be displayed

```
Vault:
  Name_change: true
  Large_amount: 30
  Medium_amount: 30
  Event:
    Place: true
    Pickup: true
```

---


## Sound settings
  - Set plugin sound

```
# Value standard: [Sound-name:Volume:Pitch]
Sound:
  Menu_open:
    Enabled: true
    Value: 'BLOCK_SHULKER_BOX_OPEN:1:1'
  Vault_open:
    Enabled: true
    Value: 'BLOCK_ENDER_CHEST_OPEN:1:1.03'
  Vault_close:
    Enabled: true
    Value: 'BLOCK_ENDER_CHEST_CLOSE:1:1.03'
  Menu_switch:
    Enabled: true
    Value: 'ITEM_BOOK_PAGE_TURN:1:1-2'
  Auto_pickup:
    Enabled: true
    Value: 'ENTITY_EXPERIENCE_ORB_PICKUP:1:1-2'
  Voucher_use:
    Enabled: true
    Value: 'UI_TOAST_CHALLENGE_COMPLETE:1:1'
  Type_chatbar:
    Enabled: true
    Value: 'ENTITY_EXPERIENCE_ORB_PICKUP:1:1'
```

---

## Function toggle
```
Function:
  ## Right-click the enderchest to open main-menu (Permission: playerinv.enderchest.open)
  Enderchest_open: true
```

---

## Auto-pickup
  - Auto pickup items which has specific lore
  - Auto pickup items which is specific material
  - Need permission: playerinv.auto.pickup
  - Players can freely switch on and off this function: /inv pickup toggle  (Precondition: has permission)
  - `material_pickup` -> pickup specific material items, Permission: playerinv.material.pickup (Always need: playerinv.auto.pickup)
  - `detected_material` -> enter what material want to pickup
  - `list_reverse` -> List reverse [When true, it will be the blacklist(Not pickup items which in this list)]
```
Inventory:
  # Vault blacklist
  Blacklist:
    - 'BARRIER'
  # Vault lore blacklist
  Lore_blacklist:
    - '不可放入仓库'
  Auto_pickup:
    enabled: true
    detected_lore:
      - '稀有度'
    material_pickup: true
    list_reverse: false
    detected_material:
      - 'STONE'
```

---

## Run command when get vault
  - When use: /inv vault [give/append]
  - And voucher-use
  - Run these command (Usually used for broadcast)
  - %target% -> Player-Name
  - %vault_num% -> Vault-Number
  - Can execute multiple commands
```
Send-vault:
  Enabled: false
  Command:
    Large-vault:
      - 'broadcast &aCongratulations to player &f%target% &aget a large-vault %vault_num%'
    Medium-vault:
      - 'broadcast &aCongratulations to player &f%target% &aget a medium-vault %vault_num%'
```

---

## Death-store settings
  - If player has permission: playerinv.death.store
  - After the player's death, items will be stored in a large vault
  - By default, it will detect whether the player's world has enabled the GameRule: keepInventory
  - If ignore-keepInventory is true, if item still falls after death,
  - These items will still be stored in the vault
```
Player-death-store:
  Enabled: false
  ignore-keepInventory: false
```

---

## Luckperms-give-permissions
  - If you need to expiry permissions, please enable this option and install LuckPerms
```
Luckperms-give-permissions: false
```

---

## Luckperms-proxy-support
  - Forget it, it is not necessary
```
Luckperms-proxy-support: false
Sync-server:
- global
```

---

## MySQL settings
```
Databases:
  MySQL: false
  host: localhost
  port: 3306
  user: root
  password: root
  database: playerinv
  maxPoolSize: 50
  minIdle: 25
  allowPublicKeyRetrieval: false
  useSSL: false
```













