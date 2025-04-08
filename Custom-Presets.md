You can make some custom presets in the archive `LeD/LeDLight/sLeDLets`

## How to use:
### Step 1:
Add a **comma** next to the cslosing bracket and mess up with the parameters!
```gml
mySuperUltraCarlinhosCavalosCoolPreset: {
    radius: 25,
    intensity: 0.7,
    color: make_color_rgb(255, 200, 100),
    candle_type: "candle",
    shadow_type: "circ+candle",
    pulse_speed: [0.8, 1.5],
    fade_time: 30,
    duration: 120,
// There's lot more of parameters.
},
```

### Step 2:
Applying your preset:
```gml
var preset = global.light_presets.mySuperUltraCarlinhosCavalosCoolPreset;

light = new Light(0,0, preset.radius, preset.intensity, preset.color, oWall, preset.duration, preset.fade_time);
light.set_candle_type("none")
// Premade effect
light.set_shadow_type("candle+circ")
// To use the premade effect & the raycast
```