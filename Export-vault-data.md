# Overview
 - Starting from v7, the plugin supports multiple data formats: un-encoded JSON arrays, encoded JSON arrays (current format), Lz4+Bukkit data streams (v4–v6), and plain Bukkit data streams.
 - After a successful parse, the saved format is always an encoded JSON array.
 - Exported JSON files are named by the rule: `playerUUID_vaultNumber`.json
 - Exported JSON files are pretty-printed. Server admins may attempt manual repair or use NBT tools — ensure escape characters are correct.
---
## Parse Strategy Explained
 - When the server's parse-failure policy is `remove` (repair items), the plugin attempts to fix the item; if repair still fails, the data is exported for the admin to fix manually.
 - The repair function attempts to remove invalid enchantments (e.g. EcoEnchants component enchantments) and tries to fix items that fail to parse after a game version upgrade.
 - When the policy is `deny` (block open), the plugin exports the failed vault data to the plugin root directory:
 - `../error_vaults/[large/medium]`
 - When the policy is `skip` (skip items), the plugin exports the raw vault data to:
 - `../skip_vaults/[large/medium]`
---
## Console Error Explained
 - Example: `[PlayerInv/SERIALIZE-ERROR] [LARGE-VAULT] Deserialize item failed: b8cef30a-30e4-32d1-9d22-ecdf9b82c61a:1//4`
 - The prefix indicates a parse error from the plugin, in a large vault.
 - The rest means item deserialization failed:
 - Player UUID: `b8cef30a-30e4-32d1-9d22-ecdf9b82c61a`
 - Vault number: `1`
 - Slot in the vault: `4`
---
## JSON Array Data Notes
 - If the exported JSON array data has been manually repaired:
 - Copy the entire JSON content and paste it into the `inv` field in the database (large vault: `vault_large`, medium vault: `vault_medium`) — make sure the UUID and vault number match.
 - After a successful update, the player can try opening the vault again. If the data is valid, it will open; otherwise it will remain inaccessible.
---
![Screenshot](https://foruda.gitee.com/images/1789541342121518456/2c71bb50_14675804.png "Screenshot")
![Screenshot](https://foruda.gitee.com/images/1789541431021503391/353eb1ac_14675804.png "Screenshot")
