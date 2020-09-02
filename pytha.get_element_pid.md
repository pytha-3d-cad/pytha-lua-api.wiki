Gets the persistent identifier of an element. 

```lua
pytha.get_element_type(element) 
element:get_element_pid()
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` | Element handle to the element of question


### Return value
Type | Description
---|---
`number` | The persistent identifier of the element

The persistent identifier is unique for elements of the same type. Elements of different type can carry the same persistend identifier. 
To compare if two element handles refer to the same element compare both their persistent identifier and thier [type](pytha.get_element_type).

## See also:

[pytha](pytha), [Element Handles](pytha-Element-Handles), [Groups](pytha-Groups), [pytha.get_element_type](pytha.get_element_type)
