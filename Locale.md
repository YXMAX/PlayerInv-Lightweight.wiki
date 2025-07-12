# en-US.yml
---

## Voucher settings
  - Set the voucher display
```
Voucher:
  large:
    display-name: '&bLarge Vault Voucher'
    lore:
      - '&e- &6Get a large vault'
      - '&e- &6Right-click to use'
      - ''
      - '&bOwner: &e%voucher_player%'
    title: '&eCongratulation!!'
    subtitle: '&aReceived &bNO.%large_vault_number% &aLarge Vault'
  medium:
    display-name: '&aMedium Vault Voucher'
    lore:
      - '&e- &6Get a medium vault'
      - '&e- &6Right-click to use'
      - ''
      - '&bOwner: &e%voucher_player%'
    title: '&eCongratulation!!'
    subtitle: '&aReceived &bNO.%medium_vault_number% &aMedium Vault'
```

---

## Vault title settings
  - set the title when opening vault
  - set the menu title on check-gui
```
Vault:
  Large_title: 'Large vault #'
  Medium_title: 'Medium vault #'
  Share_title: 'Sharing vault'

Check:
  Menu_title: "%player% 's Vault-List"
  Next_page: '&aNext'
  Previous_page: '&cPrevious'
  Vault_display_large: '&dLarge-Vault &f[&a%vault_num%&f]'
  Vault_display_medium: '&dMedium-Vault &f[&a%vault_num%&f]'
  Vault_exist: '&f- &aCheck this vault contents'
  Vault_not_exist: '&f- &cThis vault has not been created yet'
```

---

## Item-search function [PREMIUM]
  - Set search result menu title
```
Search:
  Title: '%search_name% result: #%search_page%'
```

---

## Share-vault settings [PREMIUM]
  - `Sharing_vault_permission` -> display name of different permissions
  - `Vault_create_confirm` -> create-confirm-menu title
  - `Member_remove_confirm` -> remove-confirm-menu title
  - `Invite_display` -> the notice which send to the invited player
  - `[invite_module]` -> click button (hover event) 

```
Sharing_vault_permission:
  Low: '&cLOW'
  Medium: '&aMEDIUM'
  High: '&bHIGH'
  Max: '&dMAX'

Vault_create_confirm:
  Title: 'Shared Vault Create'
  Confirm: '&aConfirm'
  Cancel: '&cCancel'

Member_remove_confirm:
  Title: 'Remove member'
  Confirm: '&aConfirm'
  Cancel: '&cCancel'

Invite_display:
  Messages:
    - ''
    - ' &eYou have received a shared vault invitation from &f%vault_player%'
    - ' &eClick an option or run command in chat'
    - ' &eThe invitation will outdate in &c5 &eminutes'
    - ''
    - ' [invite_module]'
    - ''
  Accept_button: '&a&l[ACCEPT]'
  Accept_show_text: '&fClick to accept'
  Deny_button: '&c&l[DENY]'
  Deny_show_text: '&fClick to decline'
```

---

## Expiry varible settings
  - Expiry for commands display
  - Placeholder_expiry for PlaceHolderAPI to set the varible display
```
Expiry:
  Permanent: '&aPERMANENT'
  Temporary: '&a%day_value% Days'

Placeholder_expiry:
  Permanent: '&aPERMANENT'
  Expiry: '&e%day_value% Day(s)'
  Not_exist: '&cNot exist'
```

---

## Messages
```
Messages:
  No_permission_command: '&cYou have no permission to do that.'
  No_permission_vault: '&cYou have no permission to open vault.'
  Vault_blacklist_items: '&cThe item has been banned from vault'
  Voucher_full: '&cYou already have all the vault of the current type, You cant use this voucher!'
  Voucher_give: '&eSuccessfully give player &f%player% &ea vault voucher'
  Voucher_use_large: '&eReceived &aNO.%large_vault_number% &elarge vault'
  Voucher_use_medium: '&eReceived &aNO.%medium_vault_number% &emedium vault'
  Voucher_cannot_use: '&cYou cannot use this voucher'
  Check_player_error: '&cPlease enter the right player name.'
  Check_unknown_player: '&cUnknown player'
  Not_console_command: '&cThis command is only in game.'
  Console_give_voucher_player_error: '&cPlayer offline..'
  Command_reload: '&ePlugin reloaded...'
  Unknown_number: '&cUnknown value...'
  Sort_cooldown: '&cVault Sorting cooldown...'
  Sort_inventory: '&eSorted Inventory...'
  Vault_command_give_large_success: '&eSuccessfully given player %player% Large Vault %vault_num%'
  Vault_command_give_medium_success: '&eSuccessfully given player %player% Medium Vault %vault_num%'
  Vault_command_give_already_has: '&cThe player already owns the vault!'
  Vault_command_give_num_null: '&cPlease enter a vault number'
  Vault_command_append_large_success: '&eSuccessfully added &f%player% &ewith &a%vault_mount% &elarge vaults under the existing &a%before_append% &elarge vault.'
  Vault_command_append_medium_success: '&eSuccessfully added &f%player% &ewith &a%vault_mount% &emedium vaults under the existing &a%before_append% &emedium vault.'
  Vault_command_append_num_null: '&cPlease enter a amount of append given number'
  Vault_command_append_full: '&cThe player already owns all the vaults!'
  Vault_player_give_large_notice: '&eYou have received Large Vault &a%vault_num%'
  Vault_player_give_medium_notice: '&eYou have received Medium Vault  &a%vault_num%'
  Vault_player_append_large_notice: '&eYou have received Large Vaults  &a%vault_num_start% &e- &a%vault_num_end%.'
  Vault_player_append_medium_notice: '&eYou have received Medium Vaults &a%vault_num_start% &e- &a%vault_num_end%.'
  Player_death_store_notice: '&eYour item has been stored in the Large Vault [&a%vault_num%&e].'
  Return_to_main_config_disabled: '&cThe return to main menu function is not enabled'
  Return_to_main_enabled: '&eReturn-to-main &aEnabled'
  Return_to_main_disabled: '&eReturn-to-main &cDisabled'
  Import_name_null: '&cPlease enter a name for the item-key'
  Import_itemstack_null: '&cPlease hold the item in MainHand to import itemstack.'
  Import_itemstack_success: '&aImport item successful.'
  Item_give_itemstack_invalid: '&cItem key cannot be null!'
  Item_give_itemstack_null: '&cCannot find the name of itemstack!'
  Item_give_itemstack_success: '&aSuccessfully give %import_item% &fx&a%item_amount% &ato player &f%player%'
  Item_give_itemstack_success_player: '&aYou received %import_item% &fx&a%item_amount%'
  Sharing_vault_create_failed: '&cThe maximum allowed vault creation limit has been reached.'
  Sharing_vault_create_success: '&aSuccessfully created a shared vault.'
  Sharing_vault_occupy: '&cA player is currently using the shared vault, Please try again later..'
  Sharing_vault_not_allowed: '&cYou have no permission to use this slot!'
  Sharing_vault_create_points_less: "&cYou don't have enough points to create a shared vault!"
  Sharing_vault_full: '&cVault amount reach the limit!'
  Invite_not_exist: '&cYou have not been invited or the invitation has outdated.'
  Invite_accept: "&aSuccessfully joined &f%vault_player% &a's Shared Vault &a[ &6%vault_num% &a]"
  Invite_deny: "&cRejected to join player &f%vault_player% &c's shared vault."
  Invite_accept_owner: '&aPlayer &f%player% &aaccept the invitation of Shared Vault &a[&6%vault_num%&a]'
  Invite_deny_owner: '&cPlayer &f%player% &cdecline the invitation of Shared Vault &c[&6%vault_num%&c]'
  Invite_already_exist: '&cThe player has joined your shared vault! Cannot send invitation'
  Invite_player_offline: '&cPlayer is offline.'
  Invite_vault_number_error: '&cPlease enter the correct shared vault number'
  Invite_send: '&aSuccessfully sent an invitation to &f%player% &ato join the Shared Vault [%vault_num%].'
  Invite_outdated: '&cInvitation outdated!'
  Invite_self_not_allowed: "&cYou can't invite yourself!"
  Invite_max_member: '&cThe vault has reached the maximum number of members! Cannot add any more members!'
  Invite_vault_not_exist: '&cVault not exist!'
  Invite_player_owned_vault_max: '&cThe number of player vaults invited has reached the limit!'
  Invite_enter_player: "&aPlease enter a online-player you want to invite ('#' Exit)"
  Points_give_success: '&aSuccessfully added %point_amount% point(s) to %player%.'
  Points_give_target: '&aReceived %point_amount% point(s) for creating shared vault.'
  Console_open_main: '&a%player% opening the main GUI'
  Console_open_share: '&a%player% opening the share vault GUI'
  Console_open_summarize: '&a%player% opening the summarize GUI'
  Vault_already_open: '&cYou have already opened the vault!'
  Shared_vault_disabled: '&cThis function was disabled.'
  Item_collection_disabled: '&cThis function was disabled.'
  Sharing_vault_occupy_server: '&cOther players on the server are using this shared vault and cannot open it!'
  Open-vault_player_error: '&cUnknown player'
  Open-vault_type_error: '&cUnknown vault type [large/medium]'
  Open-vault_num_error: '&cUnknown number'
  Open-vault_large_success: '&aOpening Large Vault[%vault_num%] for %player%'
  Open-vault_medium_success: '&aOpening Medium Vault[%vault_num%] for %player%'
  Auto_pickup_large_notice: '&aItem &r%item% &astored in the &eLargeVault[&d%vault_num%&e]'
  Auto_pickup_medium_notice: '&aItem &r%item% &astored in the &eMediumVault[&d%vault_num%&e]'
  Auto_pickup_vault_null: "&cYou don't have any vault to storage the dropped item!"
  Auto_pickup_vault_full: '&cAll vault full! cannot storage!'
  Mythic_send_mm_not_install: '&cMythicMobs is not install, cannot use this command.'
  Mythic_send_player_unknown: '&cPlease enter a online player!'
  Mythic_send_player_error: '&cPlayer is offline!'
  Mythic_send_item_error: '&cCannot find this InternalName of MythicItem.'
  Mythic_send_vault_failed: "&cAll items cannot be sent to the player's vault. May the player does not have a vault or all vaults are full! Remaining items will drop at the player location."
  Mythic_send_vault_failed_player: "&cAll items cannot be sent to the vault. May you not have a vault or all vaults are full! Remaining items will drop!"
  Mythic_send_large_vault_success: "&aSuccessfully sent MythicItem &r%mythic_item% &ato &f%player%'s &aLarge-Vault &f[%vault_num%]"
  Mythic_send_medium_vault_success: "&aSuccessfully sent MythicItem &r%mythic_item% &ato &f%player%'s &aMedium-Vault &f[%vault_num%]"
  Mythic_send_large_vault_success_player: '&aMythicItem &r%mythic_item% &awas sent to your Large-Vault &f[%vault_num%]'
  Mythic_send_medium_vault_success_player: '&aMythicItem &r%mythic_item% &awas sent to your Medium-Vault &f[%vault_num%]'
  Auto_pickup_enabled: '&eAuto-pickup &aEnabled'
  Auto_pickup_disabled: '&eAuto-pick &cDisabled'
  Vault_string_destroy: '&cThe vault contents has been corrupted! Please contact the server admin!'
  Vault_item_destroy: '&cThe vault items of slot %slot% cannot be set correctly! Set to Material.AIR! Please contact the server admin!'
  Search_disabled: '&cItem-search function was disabled..'
  Search_notice: "&aPlease enter a tag to search ('#' exit)"
  Search_success: '&aShowing %search_message% result..'
  Search_type_error: '&cChoose at least one search-type!'
  Vault_attribute_change_notice: "&aPlease enter a name ('#' exit)"
  Vault_attribute_change_large_success: '&aSuccessfully changed &dLarge-Vault&6[&f%vault_num%&6] &aattribute: &r%vault_name%'
  Vault_attribute_change_medium_success: '&aSuccessfully changed &eMedium-Vault&6[&f%vault_num%&6] &aattribute: &r%vault_name%'
  Search_command_tag_null: '&aPlease enter a tag to search!'
  Translator_not_support_language: '&cYou are using a language that is not supported by the plugin to use the vault-search. The vanilla item will use english name to search'
```






