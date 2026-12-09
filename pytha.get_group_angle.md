Gets the rotation angle of a group around its w-axis.

Similar to the angle field in the `Attributes -> Edit Group` dialog in the PYTHA user interface.

```lua
pytha.get_group_angle(element)
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` | A single element handle to a group

### Return value
Type | Description
---|---
`number` | Rotation angle of the group in degrees
`nil` | `element` was deleted. A handle that is not a group raises an error.

### Version Support:

Minimum PYTHA Version: **V26**

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Groups](pytha-Groups), [set_group_angle](pytha.set_group_angle)
