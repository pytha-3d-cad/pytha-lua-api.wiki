Returns the name and the state of all layers.

```lua
pyview.get_layers()
```

### Return value

Type | Description
---|---
`table` | A table with one entry per layer, indexed by the layer number (starting at 1). Each entry is a table:

Key | Type | Description
---|---|---
`name` | `string` | The name of the layer. Empty if the layer has no name.
`visible` | `boolean` | `true` if the layer is visible.
`editable` | `boolean` | `true` if the elements on the layer can be changed.
`pickable` | `boolean` | `true` if the elements on the layer can be selected.

### Example:

```lua
local layers = pyview.get_layers()
for nr, layer in ipairs(layers) do
    if layer.name ~= "" and not layer.visible then
        pyui.alert(string.format("layer %d (%s) is hidden", nr, layer.name))
    end
end
```

### Remarks:

- The table always contains all layers, also those without a name. `#layers` is the number of layers.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.set_layers](pyview.set_layers)
