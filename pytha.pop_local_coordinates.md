Deactivates a local coordinate system previously set by [`push_local_coordinates`](pytha.push_local_coordinates).

Similar to unchecking `Environment -> Local coo system` in the PYTHA user interface.

```lua
pytha.pop_local_coordinates()
```

Each `pytha.pop_local_coordinates` call will remove one level of nested local coordinate systems in a first-in-last-out manner.


### See also:

[pytha](pytha), [Axes and directions](pytha-Axes-and-directions), [push_local_coordinates](pytha.push_local_coordinates)
