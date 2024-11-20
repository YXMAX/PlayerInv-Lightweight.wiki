## Prefix
```
Prefix: '&f[&eBetterBundle&f] '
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
  ## Large-Vouchers
  large:
    material: PAPER
    enchant-glow: true
    custom-model-data: 0
  ## Medium-Vouchers
  medium:
    material: PAPER
    enchant-glow: true
    custom-model-data: 0
  ## PlaySound when use vouchers
  Sound: true
  Value: UI_TOAST_CHALLENGE_COMPLETE:1:1
  Title: true
  ## Recognize the player
  Set-owner: true
  ## Support outdated-version-vouchers
  Supported-outdated-voucher: false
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

## Upgrade menu
  - Set the sound when upgrade failed or success
```
Upgrade_menu:
  Sound_enabled: true
  Success_value: ENTITY_PLAYER_LEVELUP:1:1.1
  Failed_value: ENTITY_SHULKER_HURT_CLOSED:1:0.9
```

---

## Upgrade mode
  - 2 Options mode: `Normal` `Static`
  - Normal: Use the `VALUE` as the minimum value for upgrading to level 1, and increase each level by 1 point thereafter
  - Static: Each level requires a fixed number of points to upgrade based on the fixed `VALUE`
```
Slot_upgrade:
  Settings:
    Mode: Normal
    Value: 1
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
```













