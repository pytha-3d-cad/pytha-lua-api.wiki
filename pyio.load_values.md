Loads a lua table from PYTHA's local storage. The values must have been saved by [`save_values`](pyio.save_values). If there are no values with the specified name, it returns `nil`.

```lua
pytha.load_values(name) 
```

Parameter | Type | Description
---|---|---
`name` | `string` | Name under which the values have been stored


### Return value
Type | Description
---|---
`{...}` or `nil` | A table of values if successful, otherwise `nil`

### See also:

[pyio](pyio), [save_values](pyio.save_values)
