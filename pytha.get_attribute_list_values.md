Retreives the predefined list values for an attribute. 

Please refer to the instructions in the `Folder of list values` function in the `Attributes` window menue.

```lua
pytha.get_attribute_list_values(attribute) 
```

Parameter | Type | Description
---|---|---
`attribute` | `attribute_ID` | The  [Attribute ID](pytha-Attributes) 

### Return values
Type | Description
---|---
`{string1,string2...}` | A table containing the list values of the attributes. 

### Remarks:

The list values can contain comments separated by a semicolon `;`. These comments are not intended to be assigned as attribute values, please trim before assignment.

### See also:

[pytha](pytha), [Attribute ID](pytha-Attributes), [Attribute ID](pytha-Attributes), [Element handles](pytha-Element-Handles), [set_element_attribute](pytha.set_element_attribute), [get_element_attribute](pytha.get_element_attribute)
