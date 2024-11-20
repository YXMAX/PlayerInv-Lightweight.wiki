# Description
- Main.yml is the main file of MainGUI
- `vault_page_2.yml` `vault_page_3.yml` always similar Main.yml, even check_memu
- Cannot delete and rename
- `title` AND `size` are required
- `vault_set` are slots with vault number 
- `vault_items` cannot delete, only can alter the num
- `items` support customizable
- `custom-model-data` support 1.14+

---

# Menu settings


### Menu title
```
menu_title: 'Main GUI'
```


### Menu size
```
size: 36
```

---

# Functional button settings
  - `vault_items` set the display in different vault status
  - `large_locked` set the display in locked large vault status
  - `large_unlocked` set the display in unlocked large vault status
  - `medium_locked` set the display in locked medium vault status
  - `medium_unlocked` set the display in unlocked medium vault status
  - About item composition, you can check ItemComposition side.
  - `large_vault_set` is used to set the connection between slot and the corresponding ID of a large vault, such as' 3:1', which is the third slot in the menu to set the large-vault[1]
  - `medium_vault_set` is used to set the connection between slot and the corresponding ID of a medium vault, such as' 3:1', which is the third slot in the menu to set the medium-vault[1]
  - Slot settings must not conflict! Please carefully pay attention to the slot positions set.

```
vault_items:

  large_locked:
    //If use CustomHead material:PLAYER_HEAD
    //PLAYER_HEAD only for 1.13+
    //1.12, is SKULL_ITEM
    material: PLAYER_HEAD
    //1.12 need to add item-subid
    item-subid: 3
    head-textures: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6.....
    amount: 1
    enchant-glow: false
    // %vault_num% is using for display vault number
    display-name: '&6Large vault [ &a%vault_num% &6]'
    lore:
      - '&e- &f可存储不同的物品和武器'
      - '&e- &f仓库大小: &a54 &f格'
      - ''
      - '&e- &c未解锁'
    custom-model-data: '0'

  large_unlocked:
    material: WHITE_SHULKER_BOX
    amount: 1
    enchant-glow: false
    display-name: '&6Large vault [ &a%vault_num% &6]'
    lore:
      - '&e- &f可存储不同的物品和武器'
      - '&e- &f仓库大小: &a54 &f格'
      - ''
      - '&e- &a点击打开'

  medium_locked:
    material: ENDER_CHEST
    amount: 1
    enchant-glow: false
    display-name: '&dMedium vault [ &a%vault_num% &6]'
    lore:
      - '&e- &f可存储不同的物品和武器'
      - '&e- &f仓库大小: &a27 &f格'
      - ''
      - '&e- &c未解锁'

  medium_unlocked:
    material: CHEST
    amount: 1
    enchant-glow: false
    display-name: '&dMedium vault [ &a%vault_num% &d]'
    lore:
      - '&e- &f可存储不同的物品和武器'
      - '&e- &f仓库大小: &a27 &f格'
      - ''
      - '&e- &a点击打开'
  large_vault_set: ##slot : vault_num
    - '3:1'
    - '4:2'
    - '5:3'
    - '6:4'
    - '7:5'
    - '12:6'
    - '13:7'
    - '14:8'
    - '15:9'
    - '16:10'

  medium_vault_set: ##slot : vault_num
    - '21:1'
    - '22:2'
    - '23:3'
    - '24:4'
    - '25:5'
    - '30:6'
    - '31:7'
    - '32:8'
    - '33:9'
    - '34:10'
```

---

# Custom item composition
  - Customizable item is in `items` section


### Item material
```
material: PLAYER_HEAD
```


### Item amount
```
amount: 1
```


### Item slot
```
slot: 1
```


### Item display-name
```
display-name: '&fPlayerinv'
```


### Item lore
```
lore:
  - '&e- &fThis is Lore'
```


### Head-textures
  - Only work for PLAYER_HEAD (1.13+) || SKULL_ITEM (1.12)
  - 1.12 need to set item-subid:3
```
head-textures: 'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7In...'
```


### Enchant glow
```
enchant-glow: true
```


### Close menu
```
close-menu: true
```


### Open other menu
  - need to fill the menu file name （not include .yml）
```
open-menu: vault_page_2
```

---

# Original file
```
######################################################
###
### 作为打开的首菜单Main 该菜单文件不可删除 且文件名不可修改 删除后重载将会报错
### vault_items为重要的显示仓库的行列 vault_set为重要的槽位与仓库的联系
### vault_items下的信息都无法删除 只能作以此基础上的修改
### 如更改材质 数量 lore 显示名称都可自定义
### items下可自由进行自定义 执行指令功能仅PREMIUM 仅作为装饰以及开关其他菜单用
### 菜单title和size缺一不可
### 可自由添加新的菜单文件 如需要打开请在items下的物品添加open-menu选项
### custom-model-data 仅支持1.14版本以上
### 如服务端为1.12 且要使用彩色玻璃或彩色地毯以及其他带副ID的物品
### 添加item-subid: [num] 以使用该功能
###
### 如服务端为1.12 且需要使用自定义头颅
### 请将material设置为 SKULL_ITEM
### 并添加item-subid: 3 以确保使用的为史蒂夫头颅
### 再添加head-textures
######################################################
menu_title: '仓库主界面'
size: 36
vault_items:
  large_locked:
    material: BLACK_SHULKER_BOX
    amount: 1
    enchant-glow: false
    display-name: '&6大型个人仓库 [ &a%vault_num% &6]'
    lore:
      - '&e- &f可存储不同的物品和武器'
      - '&e- &f仓库大小: &a54 &f格'
      - ''
      - '&e- &c未解锁'
  large_unlocked:
    material: WHITE_SHULKER_BOX
    amount: 1
    enchant-glow: false
    display-name: '&6大型个人仓库 [ &a%vault_num% &6]'
    lore:
      - '&e- &f可存储不同的物品和武器'
      - '&e- &f仓库大小: &a54 &f格'
      - ''
      - '&e- &a点击打开'
  medium_locked:
    material: ENDER_CHEST
    amount: 1
    enchant-glow: false
    display-name: '&d中型个人仓库 [ &a%vault_num% &6]'
    lore:
      - '&e- &f可存储不同的物品和武器'
      - '&e- &f仓库大小: &a27 &f格'
      - ''
      - '&e- &c未解锁'
  medium_unlocked:
    material: CHEST
    amount: 1
    enchant-glow: false
    display-name: '&d中型个人仓库 [ &a%vault_num% &d]'
    lore:
      - '&e- &f可存储不同的物品和武器'
      - '&e- &f仓库大小: &a27 &f格'
      - ''
      - '&e- &a点击打开'
  large_vault_set: ##槽位 : 相应仓库 必须含有' '号覆盖 否则将会不生效
    - '3:1'
    - '4:2'
    - '5:3'
    - '6:4'
    - '7:5'
    - '12:6'
    - '13:7'
    - '14:8'
    - '15:9'
    - '16:10'
  medium_vault_set: ##槽位 : 相应仓库 必须含有' '号覆盖 否则将会不生效
    - '21:1'
    - '22:2'
    - '23:3'
    - '24:4'
    - '25:5'
    - '30:6'
    - '31:7'
    - '32:8'
    - '33:9'
    - '34:10'
items:
  glass_1:
    material: PINK_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 1
    display-name: '&d仓库集合'
    custom-model-data: '0'
    open-summarize: true
    lore:
      - '&e- &a点击打开'
  glass_2:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 10
    display-name: ' '
  glass_3:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 19
    display-name: ' '
  glass_4:
    material: RED_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 28
    display-name: '&c关闭菜单'
    close-menu: true
  glass_5:
    material: ORANGE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 9
    display-name: '&e共享仓库'
    open-share: true
    custom-model-data: '0'
    lore:
      - '&e- &f使用其他玩家所分享的仓库'
      - '&e- &f您也可以自己创建用于共享的仓库'
  glass_6:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 18
    display-name: ' '
  glass_7:
    material: WHITE_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 27
    display-name: ' '
  glass_8:
    material: LIME_STAINED_GLASS_PANE
    amount: 1
    enchant-glow: false
    slot: 36
    display-name: '&a下一页'
    open-menu: vault_page_2
```
