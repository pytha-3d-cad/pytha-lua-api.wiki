The `pyplot.*` api functions are useful for creating, importing, modifying and deleting plot sheets and plot objects such as details, sections, text objects and codes.

### Note
Coordinates and sizes on the plot sheet are specified in the sheet units, i.e. **mm** or **inch**, depending on the active plot settings. The origin is at the **lower left corner of the sheet**.

For coordinates and dimensions inside a plotted view or detail (for example clipping bounds, view coordinates or model-space centers), the **construction units** of the current model are used.

## Sheets:
- [`pyplot.create_sheet`](pyplot.create_sheet)
- [`pyplot.import_sheet`](pyplot.import_sheet)
- [`pyplot.delete_sheet`](pyplot.delete_sheet)

## Plot Details and Sections:
- [`pyplot.insert_detail`](pyplot.insert_detail)
- [`pyplot.delete_detail`](pyplot.delete_detail)
- [`pyplot.insert_section`](pyplot.insert_section)
- [`pyplot.hide_section_lines`](pyplot.hide_section_lines)
- [`pyplot.hide_section_texts`](pyplot.hide_section_texts)

## Plot Annotations:
- [`pyplot.insert_text`](pyplot.insert_text)
- [`pyplot.insert_qr_code`](pyplot.insert_qr_code)
- [`pyplot.insert_bar_code`](pyplot.insert_bar_code)

### Note
The `pyplot.*` functions operate on plot sheets and plotted objects, whereas section creation and maintenance in the model itself is handled by the `pytha.*` section functions.


### Version Support:

Minimum PYTHA Version: **V26**

## See also:
[pytha](pytha), [pyui](pyui), [pyio](pyio), [pytha.create_section](pytha.create_section), [pytha.update_section](pytha.update_section), [pytha.delete_section](pytha.delete_section)