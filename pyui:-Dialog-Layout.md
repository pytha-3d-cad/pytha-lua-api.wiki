Dialog layout is based on a regular grid and the widths and heights of controls is inferred automatically.

All functions that create controls take the column/columns for the control as their first parameter:

```lua
...
dialog:create_label_left(1, "Enter Text")
dialog:create_edit_box({2,4})
```
Here, the first call creates a label in the first column, the second call creates an edit box that spans all columns from 2 to (and including) 4.

When controls are placed, they are docked from below into the highest accessible row, like an upside-down tetris game. As an example, let `XXX` and `YYY` denote controls that have already been created when the code above is executed:
Column1 | Column 2 | Column 3 | Column 4 
:---:|:---:|:---:|:---:
`XXX`| | | 
## See also:
[[pyui: Library of Controls]]