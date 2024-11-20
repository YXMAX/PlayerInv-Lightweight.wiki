# Commands

---

## Basic commands
  - Prefix: /Inv OR /PlayerInv
  - If /Inv is conflict, Use /PlayerInv

```
/PlayerInv OR /Inv                    || Open main GUI
/Inv Help                             || Shop plugin help
/Inv Open [large/medium] [Number]     || Open the number of vault
/Inv Keys Toggle                      || Toggle keys F function
/Inv Return toggle                    || Toggle auto-return MainGUI function
```

## OP/Console commands
```
/Inv Check [Player]                                                       || Check online/offline player vault
/Inv Give [Player] [large/medium]                                         || Give player a vouchers
/Inv Vault give [large/medium] [Num] [Player] [Days(Optional)]            || Add a large/small vault for players [(Days) need Luckperms]
/Inv Vault append [large/medium] [Num] [Player] [Days(Optional)]          || Append add a number of large/small vault for players [(Days) need Luckperms]
/Inv Reload                                                               || Reload plugin
```

---

# Permissions

---

## Default permissions
```
playerinv.gui.open      || Open the MainGUI
playerinv.keys.toggle   || Use /Inv keys toggle
playerinv.invopen       || Use /Inv open
playerinv.return.toggle || Use /Inv return toggle
```

## Other permissions
```
playerinv.large.inv.[Num]   || Unlock the medium vault corresponding to the [Number]
playerinv.medium.inv.[Num]  || Unlock the medium vault corresponding to the [Number]
playerinv.admin         || Admin
playerinv.check         || Check player vault
playerinv.reload        || Reload plugin
playerinv.inv.*         || Unlock all vaults
playerinv.large.inv.*   || Unlock all large vaults
playerinv.medium.inv.*  || Unlock all medium vaults
playerinv.give          || Use: /Inv give
playerinv.vault.give    || Use: /Inv vault give
playerinv.vault.append  || Use: /Inv vault append
playerinv.death.store   || Death-store function
playerinv.blacklist.material.ignore || Ignore blacklist material
playerinv.blacklist.lore.ignore   || Ignore blacklist lore
```