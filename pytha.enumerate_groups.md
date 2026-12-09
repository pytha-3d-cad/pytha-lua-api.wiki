Iterates over all groups in the current PYTHA project.

```lua
pytha.enumerate_groups()
```

This function should be used in a lua `for ... in ... do` loop as follows:

```lua
for group in pytha.enumerate_groups() do
    ... -- do something with group
end
```

where `group` is an [`element handle`](pytha-Element-Handles) to a group.

The set of groups is fixed when the loop starts: elements deleted in the loop body are skipped, newly created ones are not visited.

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Groups](pytha-Groups), [enumerate_parts](pytha.enumerate_parts), [enumerate_ngos](pytha.enumerate_ngos), [get_group_members](pytha.get_group_members)
