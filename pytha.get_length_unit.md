Retreives the length unit and the conversion factor to meters set in the PYTHA user interface.

```lua
pytha.get_length_unit() 
```
### Return value
Type | Description
---|---
`string`, `number` | The name of the length unit and the conversion factor to meters. 

### Remarks:
To persistently store and load length values with [load_values](pyio.load_values) and [save_values](pyio.save_values) it is recommended to convert these values to a standard unit when saving and to the active length unit when loading. 


### See also:

[pytha](pytha), [pyio](pyio), [load_values](pyio.load_values), [save_values](pyio.save_values)
