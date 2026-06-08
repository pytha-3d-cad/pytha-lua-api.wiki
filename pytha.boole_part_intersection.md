Creates the Boolean intersection of a set of parts (the volume shared by all parts). The result is a single part.

Similar to the `Part tools I -> Boolean -> Intersection` function in the PYTHA user interface.

```lua
pytha.boole_part_intersection(elements) 
```

Parameter | Type | Description
---|---|---
`elements` | `{element_handle_1, ...}` | A table of element handles of all the parts whose common volume should be kept

### Return

Type | Description
---|---
`element_handle` | The element handle of the resulting part

### See also:

[pytha](pytha), [Part Tools Functions](pytha-Part-Tools-Functions), [Element Handles](pytha-Element-Handles), [create_group](pytha.create_group), [boole_part_union](pytha.boole_part_union), [boole_part_difference](pytha.boole_part_difference), [boole_part_template](pytha.boole_part_template)
