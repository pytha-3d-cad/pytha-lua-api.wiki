Moves a single element or a table of elements by a given distance.

Similar to the `Part tools -> Move parts` function in the PYTHA user interface.

```lua
pytha.move_element(base_part, distance) 
```

Parameter | Type | Description
---|---|---
`base_part` | `element_handle` or `{...}` | A single element handle or a table of element handles
`distance` | `{x,y,z}` | Displacement in x,y,z

### Additional information
If `base_part` contains element handles to groups, all members of these group will be moved as well.

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [create_block](pytha.create_block), [create_cylinder](pytha.create_cylinder), [create_sweep](pytha.create_sweep)