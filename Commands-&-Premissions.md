# Commands

---

## Basic commands
  - Prefix: /inv OR /pi OR /pinv OR /playerinv

```
/Inv OR /PlayerInv OR /Pi OR /Pinv    || Open main GUI
/Inv Help                             || Shop plugin help
/Inv Open [large/medium] [Number]     || Open the number of vault
/Inv Return toggle                    || Toggle auto-return MainGUI function
/Inv Pickup toggle                    || Toggle auto-pickup function

**[PREMIUM Version]**
/Inv Search-menu                      || Open search-menu gui
/Inv Share                            || Open share-vault gui
/Inv Invite [accept/deny]             || Accept/Deny vault-inviation
/Inv Search [Tag]                     || Enter a tag to search items (Item-name,Lore)
```

## OP/Console commands
```
/Inv Check [Player]                                               || Check online/offline player vault
/Inv Give [Player] [large/medium]                                 || Give player a vouchers
/Inv Vault give [large/medium] [Num] [Player] [Days(Optional)]    || Add a large/small vault for players [(Days) need Luckperms]
/Inv Vault append [large/medium] [Num] [Player] [Days(Optional)]  || Append add a number of large/small vault for players [(Days) need Luckperms]
/Inv Reload                                                       || Reload plugin

**[PREMIUM Version]**
/Inv Point give [Player] [Amount]                                 || Give player the amount of points that can create share-vault (need-points: true)
/Inv Open-main [Player]                                           || Open the main-menu for players (Ignore-permission)
/Inv Open-share [Player]                                          || Open the share-menu for players (Ignore-permission)
/Inv Open-search [Player]                                         || Open the search-menu for players (Ignore-permission)
/Inv Open-vault [Player] [large/medium] [Num]                     || Open the corresponding type and number of vault for players (Ignore-permission)
/Inv Send [Player] [Library-type] [ID] [Amount(Optional)]         || Send item-library items to player's vault (amount > 64 allowed)
```

---

# Permissions

---

## Default permissions
```
playerinv.gui.open                    || Open the MainGUI
playerinv.invopen                     || Use /Inv open
playerinv.return.toggle               || Use /Inv return toggle
playerinv.pickup.toggle               || Use /Inv pickup toggle

**[PREMIUM Version]**
playerinv.invsort                     || Sort inventory
playerinv.invite.accept               || Accept inviation
playerinv.invite.deny                 || Deny inviation
playerinv.share                       || Use /Inv share
playerinv.item.search                 || Use /inv search-menu
playerinv.command.search              || Use /Inv search [Tag]
```

## Other permissions
```
playerinv.large.inv.[Num]             || Unlock the medium vault corresponding to the [Number]
playerinv.medium.inv.[Num]            || Unlock the medium vault corresponding to the [Number]
playerinv.admin                       || Admin
playerinv.check                       || Check player vault
playerinv.reload                      || Reload plugin
playerinv.inv.*                       || Unlock all vaults
playerinv.large.inv.*                 || Unlock all large vaults
playerinv.medium.inv.*                || Unlock all medium vaults
playerinv.give                        || Use: /Inv give
playerinv.vault.give                  || Use: /Inv vault give
playerinv.vault.append                || Use: /Inv vault append
playerinv.death.store                 || Death-store function
playerinv.blacklist.material.ignore   || Ignore blacklist material
playerinv.blacklist.lore.ignore       || Ignore blacklist lore
playerinv.enderchest.open             || Right-click enderchest to open main-gui

**[PREMIUM Version]**
playerinv.share.vault.max.[num]       || Maximum number of share-vaults that can be created
playerinv.share.vault.owned.max.[num] || Maximum number of share-vaults that can be owned
playerinv.share.vault.member.max.[num]|| Maximum number of share-vaults member that can be contained
playerinv.auto.pickup                 || Player can use auto.pickup
playerinv.command.send                || Use: /Inv send
playerinv.vault.event.pickup.ignore   || Ignore pickup vault-item event (If Event.Pickup: false)
playerinv.vault.event.place.ignore    || Ignore place vault-item event  (If Event.Place: false)
playerinv.send.mythicmobs.loot        || Mythicmobs Mob drop loot and send to vault
```