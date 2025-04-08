# How to cast a simple light (_without raycast_)
To cast a **simple** **light** (and basically all of the kind lights in LeD) you're going to use the core constructor `Light()`

# The light constructor
This constructor **receives** some **arguments**:
```gml
[] are optional

x ; real: the start x position of the light.
y ; real: the start y position of the light.
radius ; real: the radius of the circle
intensity ; real: alpha
color ; constant.color (c_white, c_aqua...): the color of the light
collision ; object: the object that its going to interact
[duration] ; real: the duration (if set_life())
[fade_time] ; real: the time its going to fade out (if set_life())
```



***


**Every light in LeD has two characterization modules**:

`candle_type` (effects for the light/core) and `shadow_type` (used in raycast).
to set a simple light, we will not use `shadow_type`.

to set these two parameters, we use the method `.set_candle_type();` & `set_shadow_type();`
and then, finally, draw with the method `.draw_light()`

#### in the `.set_candle_type()/shadow_type()` there's a **list** of **strings** that you can **put on them**:
### `.set_candle_type`:
* "candle" ► a small pulse of intensity
* "torch" ► an imprevisible pulse
* "soft" ► soft pulse
* "none" ► a normal form (no effects)

### `.set_shadow_type`:
* "candle" ► draws a candle (the effect is in set candle type, here it just draws)
* "circ" ► draws a raycast circle
* "candle+circ" ► use the effect of the candle with the raycast circ
* "cone" ► a cone (it's affected to candle types)

## .update(mouse_x, mouse_y)

if you want your light moving every frame, use the update method. i used in mouse_x and mouse_y


