[Rotates](https://en.wikipedia.org/wiki/Rotation_(mathematics)) a single element or a table of elements.

Similar to the `Part tools -> Rotate` function in the PYTHA user interface.

```lua
pytha.rotate_element(element, origin, axis, angle) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`origin` | `{x,y,z}` | Coordinates of the center of rotation
`axis` | `{x,y,z}` | Axis of the rotation
`angle` | `number` | Rotational angle

### Additional information
If `element` contains element handles to groups, all members of these group will be rotated as well.

The `angle` is measured counter-clockwise around the `axis` of rotation. 

### See also:

[pytha](pytha), [Part Tools Functions](pytha-Part-Tools-Functions), [Element Handles](pytha-Element-Handles), [Axes and directions](Axes-and-directions), [move_element](pytha.move_element), [copy_element](pytha.copy_element), [Groups](pytha-Groups)