Get the evaluated value of a user variable

```lua
pytha.get_user_variable(name) 
```

Parameter | Type | Description
---|---|---
`name` | `string` | The name of the user variable. The name must be a valid lua identifier.

The user variable is evaluated and the result is returned. The result may be a string or a number. If the variable does not exist or if it cannot be evaluated, `nil` is returned.

### See also:

[pytha](pytha), [get_user_variable](pytha.get_user_variable), [set_element_attributes](pytha.set_element_attributes)