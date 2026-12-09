Changes the state of layers: visible, editable and pickable.

```lua
pyview.set_layers(layers)
```

Parameter | Type | Description
---|---|---
`layers` | `table` | A table indexed by layer number. Each entry is a table with the states to change for this layer. Every key an entry does not mention keeps its current value; layers that are not mentioned are not changed.

Key | Type | Description
---|---|---
`visible` | `boolean` | Shows or hides the layer.
`editable` | `boolean` | Allows or prevents changes of the elements on the layer.
`pickable` | `boolean` | Allows or prevents the selection of the elements on the layer.

### Return value

None

### Example:

```lua
-- hide layer 5, lock layer 6
pyview.set_layers({[5] = {visible = false}, [6] = {editable = false, pickable = false}})

-- show all layers again
local all = {}
for nr = 1, #pyview.get_layers() do
    all[nr] = {visible = true}
end
pyview.set_layers(all)
```

### Remarks:

- Valid layer numbers are 1 to the number of layers, see [`pyview.get_layers`](pyview.get_layers).
- The whole table is checked before anything is changed: an invalid layer number or an entry that is not a table raises a Lua error, and no layer is changed.
- The display is redrawn afterwards.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.get_layers](pyview.get_layers)
