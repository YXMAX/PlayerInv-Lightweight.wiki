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

## Bundle settings
```
Bundle:
  Head-textures: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZX...
  Open_message: true
  # Allow bundle (non self bundle) to be placed in bundle
  AllowBundleIn: false
  # Allow bundle to be placed in the helmet slot
  AllowBundlePutInHelmet: false
  Sound:
    Enabled: true
    Value: UI_BUTTON_CLICK:1:1
```

---

## GUI settings
  - Set the message toggle and sound
```
GUI:
  Upgrade_menu:
    Open_message: true
    Sound:
      Enabled: true
      Value: UI_BUTTON_CLICK:1:2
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













