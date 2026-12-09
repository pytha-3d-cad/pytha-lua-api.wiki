The `pyview.*` api functions control the graphics display of PYTHA — the view and the zoom of the active viewport, the cameras of the camera list, the layers, the display mode, the visibility and highlighting of parts — and render the current view to an image.

## View functions:
- [`pyview.set_view`](pyview.set_view) — switch the active viewport to a view, to a stored camera, or to a view described by parameters.
- [`pyview.get_view`](pyview.get_view) — read the view of the active viewport or of a stored camera.

## Camera functions:
- [`pyview.get_cameras`](pyview.get_cameras) — handles of all cameras in the camera list.
- [`pyview.add_camera`](pyview.add_camera) — store the current view or a described view as a new camera.
- [`pyview.update_camera`](pyview.update_camera) — change the view or the name of a camera.
- [`pyview.delete_camera`](pyview.delete_camera) — delete a camera.

## Layer functions:
- [`pyview.get_layers`](pyview.get_layers) — name and state of all layers.
- [`pyview.set_layers`](pyview.set_layers) — make layers visible, editable or pickable.

## Display functions:
- [`pyview.set_graphics_mode`](pyview.set_graphics_mode) — switch display options such as solid, edges, shadows or transparency.
- [`pyview.set_parts_visible`](pyview.set_parts_visible) — hide or show parts.
- [`pyview.set_all_parts_visible`](pyview.set_all_parts_visible) — show all parts again.
- [`pyview.highlight_elements`](pyview.highlight_elements) — highlight parts.
- [`pyview.clear_highlights`](pyview.clear_highlights) — remove all highlights.

## Image functions:
- [`pyview.snapshot`](pyview.snapshot) — render a viewport to a PNG image.
- [`pyview.snapshot_overview`](pyview.snapshot_overview) — render the front, side, top and axo view to PNG images.

## Views

A view is described by a table with the key `view` and the parameters that belong to this view type. [`pyview.get_view`](pyview.get_view) returns such a table, [`pyview.set_view`](pyview.set_view), [`pyview.add_camera`](pyview.add_camera) and [`pyview.update_camera`](pyview.update_camera) accept it.

View | Names | Parameters
---|---|---
Plane views | `"xy"`, `"xz"`, `"yz"`, flipped: `"-xy"`, `"-xz"`, `"-yz"` | `view_min`, `view_max`
Axonometric view | `"axo"` | `view_min`, `view_max`, `center`, `tilt`, `rotation`
Perspective | `"persp"` | `eyepoint`, `center`, `aperture`, `aspect_ratio`, `clip_near`

When setting a view, the following synonyms are accepted as well: `"top"` (`"xy"`), `"bottom"` (`"-xy"`), `"front"` (`"xz"`), `"back"` (`"-xz"`), `"right"` and `"side"` (`"yz"`), `"left"` (`"-yz"`), and `"xy_flip"`, `"xz_flip"`, `"yz_flip"` for the flipped views. Names are not case sensitive.

## Cameras

The cameras of the camera list are addressed by [element handles](pytha-Element-Handles) of type `"camera"`. A camera stores a view together with a name. Creating, changing or deleting a camera does not change the current display; [`pyview.set_view`](pyview.set_view) with a camera handle applies it.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:
[pytha](pytha), [pyux](pyux), [pyplot](pyplot), [Element Handles](pytha-Element-Handles)
