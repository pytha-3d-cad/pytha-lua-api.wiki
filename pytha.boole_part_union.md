Creates the Boolean union of a set of parts (geometrically merging the parts). The result is a single part.

Similar to the `Part tools I -> Boolean -> Union` function in the PYTHA user interface.

```lua
pytha.boole_part_union(elements) 
```

Parameter | Type | Description
---|---|---
`elements` | `{element_handle_1, ...}` | A table of element handles of all the parts that should be merged

### Return

Type | Description
---|---
`element_handle` | The element handle of the resulting part

### Notes:

- The parts must overlap in volume or share a common face area. Parts that touch only along an edge or at a single point cannot be merged and are left as separate parts.

### See also:

[pytha](pytha), [Part Tools Functions](pytha-Part-Tools-Functions), [Element Handles](pytha-Element-Handles), [create_group](pytha.create_group), [boole_part_intersection](pytha.boole_part_intersection), [boole_part_difference](pytha.boole_part_difference), [boole_part_template](pytha.boole_part_template)