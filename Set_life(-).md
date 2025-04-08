# Using it
This function allows the asset to "destroy" the light in a certain ammount of time, that you decides in the Light() constructor.

## Example, drawing a torch that fades out:
`Create Event` 
```gml
var preset = global.light_presets.torch;

light = new Light(0,0, preset.radius, preset.intensity, preset.color, oWall, preset.duration, preset.fade_time);
light.set_candle_type("torch") 
// Premade effect
light.set_shadow_type("candle+circ") 
// To use the premade effect & the raycast
```
`Step Event`
```gml
light.set_life();
light.update(mouse_x, mouse_y)
light.draw_light(128,1);
```

