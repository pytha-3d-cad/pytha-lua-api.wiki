End or close a group box that was created with `create_group_box` or `create_foldable_group_box`. Every group box must be closed with a call to `end_group_box`. All controls created between `create_group_box` and `end_group_box` are placed inside the group.
 
```lua
pyui.create_group_box(dialog, col_spec [,text])
dialog:create_group_box(col_spec, text)
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Initial text-content of the control

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

Note that the return value is a `control_handle` for the end of the group and distinct from the control handle for the group itself.

## Events

There are no group-related events.

## See also
[Control Gallery](pyui-control-gallery), [create_group_box](pyui.create_group_box), [create_foldable_group_box](pyui.create_foldable_group_box), [set_control_text](pyui.set_control_text), [create_group_box](pyui.create_foldable_group_box)