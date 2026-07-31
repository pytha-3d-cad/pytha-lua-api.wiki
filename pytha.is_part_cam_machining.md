Checks whether a part is a CAM machining.

Returns whether the given part is a CAM machining object, i.e. a part that carries CAM machining information (such as a drilling or groove) and is applied to other parts by the CAM postprocessor, rather than being regular CAD geometry.

> **Note:** This function requires the **Workshop** license. Without it, the call raises an error. Use [`check_license_workshop`](pytha) to test for availability beforehand.

```lua
pytha.is_part_cam_machining(part)
```

Parameter | Type | Description
---|---|---
`part` | `element_handle` | Element handle of the part to check.

### Return value
Type | Description
---|---
`boolean` | `true` if the part is a CAM machining, `false` otherwise.

### Example:

```lua
local drill = pytha.create_cam_drill(10, 30, {0, 0, 0})
local is_machining = pytha.is_part_cam_machining(drill)   -- true
```

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pytha](pytha), [Workshop Functions](pytha-Workshop-Functions), [element handles](pytha-Element-Handles), [create_cam_drill](pytha.create_cam_drill), [create_cam_groove](pytha.create_cam_groove)
