Create a button with an attached drop-down list. Clicking the button opens a list of options for the user to choose from. Use [`insert_control_item`](pyui.insert_control_item) to populate the list and [`reset_content`](pyui.reset_content) to clear it.

```lua
pyui.create_droplist_button(dialog, col_spec [,text [, options]])
dialog:create_droplist_button(col_spec [,text [, options]])
```

Parameter | Type | Description
---|---|---
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Optional: Initial label of the button
`options` | `{...}` | Table of options

### Options

- `insert_after`: Optional `control_handle` of the same dialog. The new control is placed directly behind that control instead of at the end of the layout - see [Dialog Layout](pyui-Dialog-Layout).

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

## Events

When the user picks an option, the [on_click handler](pyui.set_on_click_handler) is called `on_click_handler(index)` with the 1-based index of the chosen option. Unlike [create_drop_list](pyui.create_drop_list), no on_change handler is called and the text of the option is not passed.

### See also:
[Control Gallery](pyui-Control-Gallery), [insert_control_item](pyui.insert_control_item), [set_control_selection](pyui.set_control_selection), [reset_content](pyui.reset_content), [set_on_click_handler](pyui.set_on_click_handler), [set_control_icon](pyui.set_control_icon), [create_drop_list](pyui.create_drop_list), [create_button](pyui.create_button)
