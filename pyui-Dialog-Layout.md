Dialog layout is based on a regular grid and the widths and heights of controls are inferred automatically.

All functions that create controls take the column position of the control as their first parameter:

```lua
...
dialog:create_label_left(1, "Enter Text")
dialog:create_text_box({2,4})
```
Here, the first call creates a label in the first column, the second call creates a text box that spans all columns from 2 to (and including) 4.

The row position of the controls is inferred automatically: When controls are placed, they are docked from below into the highest accessible row. Imagine this like an upside-down tetris game. 

As an example, let `XXX`, `YYY`, `ZZZ` denote controls that have already been created in the dialog when the code above is executed:

<table><thead>
<tr><td>Column1</td><td>Column 2</td><td>Column 3</td><td>Column 4</td></tr>
</thead>
<tbody>
<tr><td>

`XXX`

</td><td></td><td></td><td></td></tr>
<tr><td colspan="2">

`YYYYYYYYYYYYYYYYYYYYYYYYY`

</td><td></td><td></td></tr>
<tr><td>

`ZZZ`

</td><td colspan="3">

`^ New Edit Control ^`

</td></tr>
<tr><td>

`^ New Label ^`

</td><td></td><td></td><td></td></tr>
</tbody>
</table>

Note that the label gets to rest on the fourth row because the cells above are occupied and the text box will be placed on the second row, because `YYY...` prevents it from sliding into the first row.

While this may sound complicated at first, the layouts often come out naturally without much attention to placement.

## Modifying the Grid-Placement

In case a control is not placed into its expected position (like the text box in the example above), first check that you create all controls in their natural order. If you already do, then there are two ways to directly influence the grid placement. Before creating the offending control (the text box in our example), we could use
- [[dialog:create_empty(2)|pyui.create_empty]] to create an empty placeholder. In the example, the placeholder would occupy space in column 2, row 3. So the subsequent text box would now be placed in row 4 - next to the label.
- [[dialog:create_align({1,4})|pyui.create_align]] to ensure that the subsequent controls from column 1 to and including column 4 now come to rest on the same row.

## Inserting a control at a position

Controls are placed in the order in which they are created. The `insert_after` option overrides that order: the new control takes the layout position directly behind the control that is passed, and the following controls move back by one position. This is mainly useful for controls that are created after the dialog has been initialized, where the natural creation order would put them at the very end.

```lua
local name_label = dialog:create_label(1, "Name")
local name_box   = dialog:create_text_box(2)
local ok_button  = dialog:create_ok_button(2)

-- later, e.g. in an on_click handler:
local note_label = dialog:create_label(1, "Comment", {insert_after = name_box})
local note_box   = dialog:create_text_box(2, "", {insert_after = note_label})
dialog:update_dialog_layout()
```

Without `insert_after`, the two new controls would appear below the Ok button. With it, they come to rest between the name and the Ok button. A whole row is inserted by chaining the option: the first control refers to the last control of the preceding row, each further control to the one just created.

`insert_after` expects a `control_handle` of the same dialog. A handle of a different dialog is ignored silently and the control is appended at the end as usual. The option is accepted by every `create_...` function except [`create_popup_menu`](pyui.create_popup_menu), which is not part of the dialog layout.

Note that `insert_after` changes the grid placement only. The keyboard (tabulator) order still follows the order in which the controls were created.

## Adjusting the widths

Dialog layout is automatic, so there is only limited options to adjust the width and height of controls. Sometimes, however, it is desirable that related controls or layout-columns have equal widths (e.g. for the Ok and Cancel buttons). In this case, you can use [`equalize_column_widths`](pyui.equalize_column_widths). In some cases, columns are stretched too much. In this case, you can intervene with [`set_column_stretch`](pyui.set_column_stretch). And if a column comes out too narrow, [`set_column_min_width`](pyui.set_column_min_width) (V27) puts a lower bound on it.

## Adjusting the heights

Controls that hold a variable amount of content - list boxes, text areas, thumbnail previews - get a default height that is often too small for the task at hand. [`set_control_min_height`](pyui.set_control_min_height) (V27) enlarges an individual control without affecting the rest of the layout.

Both minimums are given in dialog units (DLU) rather than pixels, so they scale with the dialog font and the display scaling. As a rule of thumb, four horizontal DLU are the width of one character and eight vertical DLU are one line of text.

## Updating dialog layout after initialization
In case a control is added after initialization function invoked by [`run_modal_dialog`](pyui.run_modal_dialog), it will not appear in the dialog automatically. In this case invoke `update_dialog_layout` when the new control items are fully configured.

## See also:
[pyui](pyui), [Control Gallery](pyui-Control-Gallery)