## This light will not have any shaders or raycast.
This' just to see if you get it!

### 1st Step:
Create an object to handle the light renderer.

### 2nd Step:
Create a **create** event and **insert **the basic **configs**
`Create Event`
```gml
light = new Light(100, 100, 100, 1, c_orange, obj_wall);
light.set_candle_type("candle");
```

### 3rd Step:
Create a **draw** event and **draw it**!
```gml
light.draw_light() // <-- This will have arguments if you're using raycast
```
![hello carlinhos cavalos](https://github.com/user-attachments/assets/1cd7011e-d7bf-441e-a536-dbfd8322e90d)
