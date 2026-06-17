Stops an animation. The animation must have been set up using `pyux.set_animation_handler`. 

```lua
pyux.stop_animation()
```

### Note:

To restart the animation afterwardsm call `pyux.start_animation` again. 

Animations are only valid for the current modal scope and are automatically stopped when the modal scope ends.

## Version requirements

This function is available in V26 and above.


## See also
[pyux](pyux), [set_animation_handler](pyux.set_animation_handler), [start_animation](pyux.start_animation), [start_timer](pyux.start_timer)