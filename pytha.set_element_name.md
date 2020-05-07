Puts a single element or a table of elements into a layer. 

Similar to the `Attributes -> Name` function in the PYTHA user interface.

```lua
pytha.set_elements_name(element, name) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`name` | `string` | Name to be assigned

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [set_element_attributes](pytha.set_element_attributes), [set_element_layer](pytha.set_element_layer), [set_element_material](pytha.set_element_material)
