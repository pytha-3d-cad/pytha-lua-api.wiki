Here you can find a full list of the available controls in [`pyui`](pyui):

Api Call | Control | Picture
---|---|---
[`create_label()`](pyui.create_label) | Label or Static Text |
[`create_standalone_label()`](pyui.create_standalone_label) | Same as label, but with larger spacing to neighbouring controls |
[`create_caption()`](pyui.create_caption) | Caption, a heading-style label to title a group of controls |
[`create_group_box()`](pyui.create_group_box) | Group box |
[`create_foldable_group_box()`](pyui.create_foldable_group_box) | Group box that the user can unfold/collapse |
[`create_scrollable_group_box()`](pyui.create_scrollable_group_box) | Group box that the user can scroll |
[`create_text_box()`](pyui.create_text_box) | Text box where the user can enter a line of text (e.g. to enter a value) |
[`create_text_display()`](pyui.create_text_display) | A read-only text box, where you can display a value |
[`create_text_spin()`](pyui.create_text_spin) | Text box with a spin button control |
[`create_button()`](pyui.create_button) | A button that the user can press |
[`create_droplist_button()`](pyui.create_droplist_button) | A button that opens a list of options to choose from |
[`create_image()`](pyui.create_image) | A borderless static image (icon assigned with [`set_control_icon()`](pyui.set_control_icon), V27) |
[`create_ok_button()`](pyui.create_ok_button) | Ok-Button (usually to dismiss the dialog and accept the result) |
[`create_cancel_button()`](pyui.create_cancel_button) | Cancel button to abort the action and end the plugin |
[`create_check_box()`](pyui.create_check_box) | Check box where the user can select an option (yes or no) |
[`create_radio_button()`](pyui.create_radio_button) | Radio button to select one of several options |
[`create_linked_radio_button()`](pyui.create_linked_radio_button) | Defines further options (the first option in the set must be a standard radio button) |
[`create_drop_list()`](pyui.create_drop_list) | Drop-Down List to select one of several options |
[`create_list_box()`](pyui.create_list_box) | Control window to select one of several options from a list |
[`create_combo_box()`](pyui.create_combo_box) | Combo-Box, where the user can either select a pre-defined option or enter a custom text |
[`create_pen_list()`](pyui.create_pen_list) | Drop-Down List to select a pen |
[`create_linetype_list()`](pyui.create_linetype_list) | Drop-Down List to select a linetype |
[`create_layer_list()`](pyui.create_layer_list) | Drop-Down List to select a layer |
[`create_slider()`](pyui.create_slider) | Slider to select a value from a range |
[`create_progress_bar()`](pyui.create_progress_bar) | Progress bar (style set with [`set_control_style()`](pyui.set_control_style)) |
[`create_thumbnail_preview()`](pyui.create_thumbnail_preview) | Preview image of a material |

## Event handlers

When the user interacts with the controls, an event handler may be invoked. See the description of each control, which type of handler it supports.

See also the pages for the [`on_change_handler`](pyui.set_on_change_handler) and the [`on_click_handler`](pyui.set_on_click_handler).

## Hiding and Disabling Controls

To show/hide a control (i.e. to change its visibility), use [`show_control`](pyui.show_control). Note: a hidden control still takes space in the dialog layout. 

To activate/deactivate a control (display it greyed out), use [`enable_control`](pyui.enable_control).

## Cue Banners

Text boxes, text displays, text spins and combo boxes can display a grey placeholder text while they are empty. Use [`set_control_cuebanner`](pyui.set_control_cuebanner) to set it.

## Control Size

Controls are measured automatically, so their size follows the content and the dialog font. If a control comes out too small - typically a list box or a text area that should show more entries - use [`set_control_min_height`](pyui.set_control_min_height) (V27) to give it a minimum height. The corresponding lower bound for the width of a layout column is [`set_column_min_width`](pyui.set_column_min_width) (V27). Both are described in [Dialog Layout](pyui-Dialog-Layout).

## Localization

Please remember to add `pyloc` before those strings that will appear in the dialog to enable seamless [localization/ translation](pyui-Localization-and-Translation)!

## See also
[First Dialog](pyui-First-Dialog), [Dialog Layout](pyui-Dialog-Layout), [Localization](pyui-Localization-and-Translation), [pyui](pyui)