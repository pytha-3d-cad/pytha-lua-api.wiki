Retreives an attribute of an element. 

Similar to the `Attributes -> Attribute Dialog` function in the PYTHA user interface.

```lua
pytha.get_element_attribute(element, attribute) 
element:get_element_attribute(attribute) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`attribute` | `attribute_ID` | The  [Attribute ID](pytha-Attributes) 

### Return values
Type | Description
---|---
`string` | The value of the `attribute` of `element`

### See also:

[pytha](pytha), [Attribute ID](pytha-Attributes), [Attribute ID](pytha-Attributes), [Element handles](pytha-Element-Handles), [set_element_attribute](pytha.set_element_attribute)
