Create/set/delete a PYTHA user variable from within the plugin.

```lua
pytha.set_user_variable(name, value) 
```

Parameter | Type | Description
---|---|---
`name` | `string` | The name of the user variable. The name must be a valid lua identifier.
`value` | `number` or `string` or `nil` | New value of the variable. `nil` removes the variable.

If the value is a string, then note that this string will be evaluated by the PYTHA input parser, when used. That means, a string `"1 + 1"` will result in a variable value `2`. If the variable should contain a string value, the string must be surrounded by additional quotation marks, e.g. 
```lua
pytha.set_user_variable("L", "\"the variable L will contain a string\"")
```

### See also:

[pytha](pytha), [get_user_variable](pytha.get_user_variable), [list_user_variables](pytha.list_user_variables), [set_element_attributes](pytha.set_element_attributes)