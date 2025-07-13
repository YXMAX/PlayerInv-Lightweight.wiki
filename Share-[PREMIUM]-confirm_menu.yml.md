# Description
- this file is the share-vault set member menu
- Cannot delete and rename
- `remove_vault_menu_title`, `kick_member_menu_title`, `create_vault_menu_title` are required
- `size` is required

---

# Menu settings


### Menu title
```
remove_vault_menu_title: 'Remove vault'
kick_member_menu_title: 'Kick member'
create_vault_menu_title: 'Create vault'
```


### Menu size
```
size: 36
```

---

# Functional button settings
  - `button_items` set the display in accept and deny button
  - `cancel_button` set the display of the cancel button
  - `confirm_button` set the display of the confirm button
  - `cancel_button_set` is used to set which slots to display cancel button
  - `confirm_button_set` is used to set which slots to display confirm button
  - Slot settings must not conflict! Please carefully pay attention to the slot positions set.

```
button_items:
  cancel_button:
    material: RED_WOOL
    amount: 1
    display-name: '&cCancel'
  confirm_button:
    material: LIME_WOOL
    amount: 1
    display-name: '&aConfirm'
  cancel_button_set:
    - 11
  confirm_button_set:
    - 17
```

---

# Original file
```
remove_vault_menu_title: 'Remove vault'
kick_member_menu_title: 'Kick member'
create_vault_menu_title: 'Create vault'
size: 27
button_items:
  cancel_button:
    material: RED_WOOL
    amount: 1
    display-name: '&cCancel'
  confirm_button:
    material: LIME_WOOL
    amount: 1
    display-name: '&aConfirm'
  cancel_button_set:
    - 11
  confirm_button_set:
    - 17

```
