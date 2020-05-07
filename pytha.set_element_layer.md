Puts a single element or a table of elements into a layer. 

Similar to the `Attributes -> Layer` function in the PYTHA user interface.

```lua
pytha.set_elements_layer(element, layer) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`layer` | `number` | Layer number. Must be between 1 and 256

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [set_element_attributes](pytha.set_element_attributes), [set_element_name](pytha.set_element_name), [set_element_material](pytha.set_element_material)
