Builds the 3×3 rotation matrix for a set of ZXZ Euler angles.

This function is located in the `pymath` module. See [pymath](pymath#euler-angles) for the angle convention.

```lua
mat = pymath.matrix_from_euler_angles(alpha, beta, gamma)
```

Parameter | Type | Description
---|---|---
`alpha` | `number` | First rotation about the z-axis, in **degrees**.
`beta` | `number` | Rotation about the (rotated) x-axis, in **degrees**.
`gamma` | `number` | Final rotation about the (rotated) z-axis, in **degrees**.

### Return value
Type | Description
---|---
`mat` | A new 3×3 rotation matrix `rot(z, alpha) · rot(x, beta) · rot(z, gamma)`, represented as an array of three row-vectors.

### Remarks:
- Uses the **ZXZ** convention; all angles are in degrees.
- The inverse operation is [`pymath.euler_angles_from_matrix`](pymath.euler_angles_from_matrix).

### Example:

```lua
-- alpha = 90° about z, no further rotation
local R = pymath.matrix_from_euler_angles(90, 0, 0)
-- R == {{0, -1, 0},
--       {1,  0, 0},
--       {0,  0, 1}}

-- Apply it to a vector with pymath.dot:
local v = pymath.dot(R, {1, 0, 0})
-- v == {0, 1, 0}
```

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pymath](pymath#euler-angles), [pymath.euler_angles_from_matrix](pymath.euler_angles_from_matrix), [pymath.matrix_from_quat](pymath.matrix_from_quat)
