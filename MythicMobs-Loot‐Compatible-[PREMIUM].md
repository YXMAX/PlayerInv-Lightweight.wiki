# Description
- This function used to `MythicMobs` mob `Drops` setting
- The item-libraries compatible with this plugin can directly send items from setting library to the vault
- If vault is full, it will natural drop at the mob location
- Prefix: `playerinv-` OR `inv-`
- If `Config.yml` inside `Mythicmobs_loot.Need_permission` is `true`, Players need permission to send to the vault. (No permission will drop)
---

## MythicMobs
 - Standard: `mm-[ItemID]` OR `mythicmobs-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-mm-SWORD 1 0.8
  - inv-mythicmobs-SWORD 1 0.8
```


## MMOItems
 - Standard: `mi-[Type]-[ItemID]` OR `mmoitems-[Type]-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-mi-SWORD-ElecBow 1 0.8
  - inv-mmoitems-SWORD-ElecBow 1 0.8
```


## AzureFlow
 -  **AuzreFlow only support up to v1.0.1.1** 
 - Standard: `af-[ItemAlias(UUID)]` OR `azureflow-[ItemAlias(UUID)]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-af-ElecBow 1 0.8
  - inv-azureflow-ElecBow 1 0.8
```


## CraftEngine
 - Standard: `ce-[Type]-[ItemID]` OR `craftengine-[Type]-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-ce-SWORD-ElecBow 1 0.8
  - inv-craftengine-SWORD-ElecBow 1 0.8
```


## EcoItems
 - Standard: `ei-[ItemID]` OR `ecoitems-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-ei-ElecBow 1 0.8
  - inv-ecoitems-ElecBow 1 0.8
```


## ExecutableItems
 - Standard: `exi-[ItemID]` OR `executableitems-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-exi-ElecBow 1 0.8
  - inv-executableitems-ElecBow 1 0.8
```


## ItemsAdder
 - Standard: `ia-[ItemID]` OR `itemsadder-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-ia-ElecBow 1 0.8
  - inv-itemsadder-ElecBow 1 0.8
```


## NeigeItems
 - Standard: `ni-[ItemID]` OR `neigeitems-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-ni-ElecBow 1 0.8
  - inv-neigeitems-ElecBow 1 0.8
```


## Nexo
 - Standard: `nx-[ItemID]` OR `nexo-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-nx-ElecBow 1 0.8
  - inv-nexo-ElecBow 1 0.8
```


## Oraxen
 - Standard: `ox-[ItemID]` OR `oraxen-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-ox-ElecBow 1 0.8
  - inv-oraxen-ElecBow 1 0.8
```


## SX-Item
 - Standard: `sxi-[ItemID]` OR `sxitem-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-sxi-ElecBow 1 0.8
  - inv-sxitem-ElecBow 1 0.8
```

## Zaphkiel
 - Standard: `zap-[ItemID]` OR `zaphkiel-[ItemID]`
 - Example:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-zap-ElecBow 1 0.8
  - inv-zaphkiel-ElecBow 1 0.8
```