Sets the rotation angle of a group around its w-axis.

Similar to the angle field in the `Attributes -> Edit Group` dialog in the PYTHA user interface.

```lua
pytha.set_group_angle(element, angle)
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` | A single element handle to a group
`angle` | `number` | Rotation angle in degrees

### Version Support:

Minimum PYTHA Version: **V26**

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Groups](pytha-Groups), [get_group_angle](pytha.get_group_angle)
