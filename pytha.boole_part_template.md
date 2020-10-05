Punches a set of parts with a given template. 

Similar to the `Part tools I -> Boolean -> Template` function in the PYTHA user interface.

```lua
pytha.boole_part_template(base_elements, template_elements, in_or_out) 
```

Parameter | Type | Description
---|---|---
`base_elements` | `{element_handle_1, ...}` | A table of element handles of all the parts to be punched
`template_elements` | `{element_handle_1, ...}` | A table of element handles of all the template face parts
`in_or_out` | `string` | `"inside"` or `"outside"` 

`in_or_out` defines whether the areas inside or outside of the `template_elements` will remain.
The element handles of `base_elements` remain valid. `template_elements` will bee deleted from the data structure.


### See also:

[pytha](pytha), [Part Tools Functions](pytha-Part-Tools-Functions), [Element Handles](pytha-Element-Handles), [boole_part_union](pytha.boole_part_union), [boole_part_difference](pytha.boole_part_difference)