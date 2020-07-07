The `pyio.*` api functions are useful for storing and loading files and for persisting values between executions of the plugin.

- [`pyio.load_values`](pyio.load_values)
- [`pyio.save_values`](pyio.save_values)

### Remarks
To persistently store and load any length values it is recommended to convert these values to a standard unit when saving and to the active length unit when loading by multiplying/dividing with the unit conversion factor returned by [get_length_unit](pytha.get_length_unit). 



## See also:
[pytha](pytha), [pyui](pyui), [get_length_unit](pytha.get_length_unit)