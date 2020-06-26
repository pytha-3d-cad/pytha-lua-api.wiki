Gets the history information from an element. The history information must have been set with [get_element_history](pytha.get_element_history).

```lua
pytha.get_element_history(element) 
element:get_element_history() 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`history ` | `{...}` | Table containing the history information
`id` | `string` | Optional: the id to select the relevant edit extension

### Return values
none

### See also:

[pytha](pytha), [set_element_history](pytha.set_element_history), [element handles](pytha-Element-Handles), [set_element_attributes](pytha.set_element_attributes), [set_element_name](pytha.set_element_name), [set_element_material](pytha.set_element_material), [set_element_layer](pytha.set_element_layer) 
