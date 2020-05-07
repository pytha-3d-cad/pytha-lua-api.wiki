Assigns a table of attributes to a single element or a table of elements

Similar to the `Attributes -> Attribute Dialog` function in the PYTHA user interface.

```lua
pytha.set_elements_attributes(element, attributes) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`attributes` | `{...}` | Table of attributes with the key as the attribute specifier and the value as the attribute value

The keys of the `attributes` table must be from the following list:
`"name"` 
`"name"` 
`"name"` 
`"name"` 
`"name"` 
`"name"` 
`"name"` 
`"name"` 
`"name"` 

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Axes and directions](pytha-Axes-and-Directions), [create_polyline](pytha.create_polyline), [create_polygon_ex](pytha.create_polygon_ex)
