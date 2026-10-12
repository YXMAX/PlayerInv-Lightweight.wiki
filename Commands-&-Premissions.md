# Commands

---

## Basic Commands
  - Command prefix: `/Inv` or `/PlayerInv` or `/Pi` or `/Pinv`

```
/Inv  (or /PlayerInv / /Pi / /Pinv)         || Open the vault main menu
/Inv Help                                    || Show plugin command help
/Inv Open [large/medium] [number]            || Open the large/medium vault with the given number
/Inv Pickup toggle                           || Toggle the auto-pickup-drops feature
/Inv Alter-name [large/medium] [number]      || Rename the specified vault
```

## OP / Console Commands
```
/Inv Check [playerName]                                                         || View the vaults of an online or offline player
/Inv Give [playerName] [large/medium]                                           || Give a player a vault voucher
/Inv Vault give [large/medium] [number] [playerName] [days(optional)]           || Grant a player the vault with the given ID (days requires LuckPerms)
/Inv Vault append [large/medium] [number] [playerName] [days(optional)]         || Append vaults to a player starting from the given count (days requires LuckPerms)
/Inv Reload                                                                     || Reload the plugin
/Inv Open-main [player]                                                         || Open the vault main menu for a player (bypasses permissions)
/Inv Open-vault [player] [large/medium] [number]                                || Open a specific vault for a player (bypasses permissions)
```

---

# Permissions

---

## Basic Player Permissions
```
playerinv.gui.open       || Open the main menu
playerinv.invopen        || Use the /Inv open command
playerinv.pickup.toggle  || Use the auto-pickup toggle command
playerinv.alter.name     || Use /Inv alter-name
```

## Other Permissions
```
playerinv.large.inv.[number]    || Unlock the large vault with the given ID
playerinv.medium.inv.[number]   || Unlock the medium vault with the given ID
playerinv.admin                 || Admin permission
playerinv.check                 || View player vaults
playerinv.reload                || Reload the plugin
playerinv.inv.*                 || Unlock all vaults
playerinv.large.inv.*           || Unlock all large vaults
playerinv.medium.inv.*          || Unlock all medium vaults
playerinv.give                  || Give vault vouchers
playerinv.vault.give            || Use the vault-grant command
playerinv.vault.append          || Use the vault-append command
playerinv.death.store           || Death storage permission
playerinv.command.main.open     || Use the open-main command
playerinv.command.vault.open    || Use the open-vault command
playerinv.blacklist.material.ignore  || Bypass the item material blacklist
playerinv.blacklist.lore.ignore      || Bypass the item lore blacklist
playerinv.enderchest.open            || Right-click an ender chest to open the vault menu
playerinv.auto.pickup                     || Auto-pickup drops permission
playerinv.vault.event.pickup.ignore       || Ignore pickup restrictions in vaults
playerinv.vault.event.place.ignore        || Ignore place restrictions in vaults
```
