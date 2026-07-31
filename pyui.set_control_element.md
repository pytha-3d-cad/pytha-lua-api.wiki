Assign a material to a control, for example to fill a thumbnail-preview control with the preview image of a material. The material is taken from a file referenced by a [path handle](pytha-Path-Handles).

```lua
pyui.set_control_element(control, path)
control:set_control_element(path)
```
### Parameters

|| Type | Description |
|---|---|---|
`control ` | `control_handle` | Control handle
`path` | `path handle` | A [path handle](pytha-Path-Handles) referring to a material file

### Return value
None

## Note

If the path refers to a material file, the material contained in it is loaded and shown by the control.

## See also
[Control Gallery](pyui-Control-Gallery), [Path Handles](pytha-Path-Handles), [pyui.select_folder](pyui.select_folder)
