Get a table of the evaluated values of all user variables

```lua
pytha.list_user_variables() 
```

### Return value
A table with the following key-value pairs:
Type | Description
---|---
'key' | The name of the user variable.
'value' | The value of the variable.


The `value` may be a string or a number. If the variable does not exist or if it cannot be evaluated, `nil` is returned.

## Version requirements

This function is available in V26 and above.

### See also:

[pytha](pytha), [set_user_variable](pytha.set_user_variable), [set_element_attributes](pytha.set_element_attributes)