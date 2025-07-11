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

# Check Update
  - Check plugin has new update
  - Source from SpigotMC

```
check-update: true
```

---

# MythicMobs Loot-Compatible [PREMIUM]
  - Set the MM's mob Drops send to the vault

```
# MythicMobs-Drops
Mythicmobs_loot:
  # Permission is required to send to the vault (If true, loot will drop at the mob location when player doesn't have permission)
  Need_permission: true
  # The item continue to drop when the MM's mob is killed by other mobs
  Always_drop: true
  # Use ActionBar to show the notice
  Action_bar: true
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

## Vault amount
  - Set the large/medium vault amount
```
Vault:
  ## Large vault
  Large_amount: 30
  ## Medium vault
  Medium_amount: 30
```

---

## Keys command
  - Set whether players can use commands:/inv keys toggle switch F key to open the MainGUI function
```
OpenToggle: true
```

---

## Sound settings
  - Set the sound when players open the MainGUI/Vault
```
GUI:
  Sound_value: UI_BUTTON_CLICK:1:2
  Vault_open: ENTITY_EXPERIENCE_ORB_PICKUP:0.8:1.1
```

---

## Keys F settings
  - KeysOpen:true , Players can open the MainGUI by pressing the F key
  - KeysOpen:false , This feature cannot be used with the command 'keys toggle' and is also disabled
  - Need-sneaking:true , Need to Shift+F to open
```
KeysOpen: true
Need-sneaking: true
```

---

## Open MainGUI message
  - Send message when opening the MainGUI
```
OpenGUIMessage: true
```

---

## Item blacklist
  - Adding item materials or Lores to BlackList, Can prohibit certain items from entering the vault
```
Inventory:
  Blacklist:
    - 'BARRIER'
  Lore_blacklist:
    - '不可放入仓库'
```

---

## Auto-return settings
  - Enabled:true, Players can control whether to automatically return to the MainGUI through /inv return toggle
  - Enabled:false, This feature will be disabled (instructions will also be disabled)
```
Return-to-main:
  Enabled: true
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
  - Before using this option, Luckperms give permissions needs to be set to true
  - Only applicable to multi server proxy scenarios such as BungeCord or Velocity
  - Not applicable to single server
  - If a single server is enabled, it will not be able to give permissions through vouchers and commands
  - Sync server: Fill in the name of the sub server that needs to be synchronized (the sub server name defined within the BC or Velocity)
```
Luckperms-proxy-support: false
Sync-server:
- lobby
- sc
- zy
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
  database: betterbundle
  allowPublicKeyRetrieval: false
  useSSL: false
```













