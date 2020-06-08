Zooms a single element or a table of elements to a given size.

Similar to the `Part tools -> Zoom` function in the PYTHA user interface.

```lua
pytha.zoom_element(element, dimentsions [,options]) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`dimensions` | `{l <sub>u</sub> ,l<sub>v</sub>,l<sub>w</sub>}` | Table giving the new dimensions 
`options` | `{...}` | Optional: a table that may contain the following options:
`options.type` | `string` | `"keep_both"` (default), `"keep_front"`, `"keep_back"`

### Return value
Depending on `options.type`, either one or two tables with the resulting element handles will be returned.
Type | Description
---|---
`{element_handle, ...}` | A table containing the element handles to all elements in the `positive` hemisphere of the cutting plane (for `"keep_both"` and `"keep_front"`)
`{element_handle, ...}` | A table containing the element handles to all elements in the `negative` hemisphere of the cutting plane (for `"keep_both"` and `"keep_back"`)

### Additional information
If `element` contains element handles to groups, all members of these group will be cut as well.

### See also:

[pytha](pytha), [Part Tools Functions](pytha-Part-Tools-Functions), [Element Handles](pytha-Element-Handles), [boole_part_difference](pytha.boole_part_difference), [boole_part_union](pytha.boole_part_union)