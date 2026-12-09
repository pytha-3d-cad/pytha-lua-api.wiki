Iterates over all NGOs (non-geometric objects) in the current PYTHA project.

```lua
pytha.enumerate_ngos()
```

This function should be used in a lua `for ... in ... do` loop as follows:

```lua
for ngo in pytha.enumerate_ngos() do
    ... -- do something with ngo
end
```

where `ngo` is an [`element handle`](pytha-Element-Handles).

The set of NGOs is fixed when the loop starts: elements deleted in the loop body are skipped, newly created ones are not visited.

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [enumerate_parts](pytha.enumerate_parts), [enumerate_groups](pytha.enumerate_groups), [create_ngo](pytha.create_ngo)
