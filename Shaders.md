# Using shaders with the light!
We're using the blur shader for example!
## Step 1: Create a surface
```gml
// Create
hor_surface = surface_create(display_get_gui_width(), display_get_gui_height());

//dDraw
//Set the target and draw the draw_lighst
surface_set_target(hor_surface);
draw_clear_alpha(c_black, 0);
light.set_life()
light.update(mouse_x, mouse_y)
light.draw_light(128,4, 2, 2, 2);
surface_reset_target();


shader_set(shHorBlur);
var _blurH = shader_get_uniform(shHorBlur, "u_blurAmount");
shader_set_uniform_f(_blurH, 0.0025);
gpu_set_blendmode(bm_add);
draw_surface(hor_surface, 0, 0);
gpu_set_blendmode(bm_normal);
// Applying it!

// Result
```
![image](https://github.com/user-attachments/assets/9a8bceab-8ffb-4251-899e-2342567bbe97)

