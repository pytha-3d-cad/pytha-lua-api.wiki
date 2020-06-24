From the perspective of the Lua api, all files and materials are referred to by **file handles**. 

All functions in the [[pytha]] api that access files like [`pytha.import_pyo`](pytha.import_pyo) will take a file handle instead of an explicit file path. 
Both [`pyux.select_pyo`](pyux.select_pyo) and [`pyux.select_material`](pyux.select_material) allow the user to select a file (material) in the file explorer and will return a handle to the selected file (material).

The file name can be accessed by invoking the file handle metamethod `get_name`.

## See also:

[Groups](pytha-Groups), [import_pyo](pytha.import_pyo), [import_pyo](pytha.import_pyo)