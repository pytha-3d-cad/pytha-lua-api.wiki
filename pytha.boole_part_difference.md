Creates the Boolean difference of a set of parts (geometrically subtracting the parts). 

Similar to the `Part tools I -> Boolean -> Difference` function in the PYTHA user interface.

```lua
pytha.boole_part_difference(base_element, subtract_elements) 
```

Parameter | Type | Description
---|---|---
`base_element` | `element_handle` | The part from which others are subtracted
`subtract_elements` | `{element_handle_1, ...}` | A table of element handles of all the parts that should be subtracted

### Return

Type | Description
---|---
`element_handle` | The element handle of the resulting part

### See also:

[pytha](pytha), [Part Tools Functions](pytha-Part-Tools-Functions), [Element Handles](pytha-Element-Handles), [boole_part_union](pytha.boole_part_union), [boole_part_intersection](pytha.boole_part_intersection), [boole_part_template](pytha.boole_part_template)