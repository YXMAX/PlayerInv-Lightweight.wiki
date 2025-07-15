# Description
- 该功能用于 `MythicMobs` 插件的自定义怪物的掉落物兼容
- 插件所兼容的物品库 可将该物品库的物品直接发送到仓库
- 若仓库已满 则会变成掉落物掉落
- 固定前缀: `playerinv-` 或 `inv-`
- 若 `Config.yml` 内 `Mythicmobs_loot.Need_permission` 为 `true`, 则玩家需要权限才能发送到仓库
---

## MythicMobs
 - 书写规范: `mm-[物品ID]` 或 `mythicmobs-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-mm-SWORD 1 0.8
  - inv-mythicmobs-SWORD 1 0.8
```


## MMOItems
 - 书写规范: `mi-[物品Type]-[物品ID]` 或 `mmoitems-[物品Type]-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-mi-SWORD-偃月剑 1 0.8
  - inv-mmoitems-SWORD-偃月剑 1 0.8
```


## AzureFlow
 -  **AuzreFlow 只支持 v1.0.1.1 以上版本** 
 - 书写规范: `af-[物品别名(或UUID)]` 或 `azureflow-[物品别名(或UUID)]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-af-偃月剑 1 0.8
  - inv-azureflow-偃月剑 1 0.8
```


## CraftEngine
 - 书写规范: `ce-[物品类型]-[物品ID]` 或 `craftengine-[物品类型]-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-ce-SWORD-偃月剑 1 0.8
  - inv-craftengine-SWORD-偃月剑 1 0.8
```


## EcoItems
 - 书写规范: `ei-[物品ID]` 或 `ecoitems-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-ei-偃月剑 1 0.8
  - inv-ecoitems-偃月剑 1 0.8
```


## ExecutableItems
 - 书写规范: `exi-[物品ID]` 或 `executableitems-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-exi-偃月剑 1 0.8
  - inv-executableitems-偃月剑 1 0.8
```


## ItemsAdder
 - 书写规范: `ia-[物品ID]` 或 `itemsadder-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-ia-偃月剑 1 0.8
  - inv-itemsadder-偃月剑 1 0.8
```


## NeigeItems
 - 书写规范: `ni-[物品ID]` 或 `neigeitems-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-ni-偃月剑 1 0.8
  - inv-neigeitems-偃月剑 1 0.8
```


## Nexo
 - 书写规范: `nx-[物品ID]` 或 `nexo-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-nx-偃月剑 1 0.8
  - inv-nexo-偃月剑 1 0.8
```


## Oraxen
 - 书写规范: `ox-[物品ID]` 或 `oraxen-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-ox-偃月剑 1 0.8
  - inv-oraxen-偃月剑 1 0.8
```


## SX-Item
 - 书写规范: `sxi-[物品ID]` 或 `sxitem-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-sxi-偃月剑 1 0.8
  - inv-sxitem-偃月剑 1 0.8
```

## Zaphkiel
 - 书写规范: `zap-[物品ID]` 或 `zaphkiel-[物品ID]`
 - 示例:
```
test:
  Type: WITHER_SKELETON
  Drops:
  - inv-zap-偃月剑 1 0.8
  - inv-zaphkiel-偃月剑 1 0.8
```