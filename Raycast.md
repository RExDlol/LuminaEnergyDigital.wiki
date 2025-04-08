# Raycast
In order to use **Raycast**, you **need** to set `.set_shadow_type()` and some aditional arguments for `.draw_light()`

`.set_shadow_type` **list of types** are in [this](https://github.com/RExDlol/LuminaEnergyDigital/wiki/Basic-Constructor-&-methods) page.

***
`.draw_light()` **can** have 5 **different arguments**.
`_num_rays`, `// This will be the number of rays that identifies the walls. + means - optimization for + smoothness`
`_arg1 or _opt`,
`_arg2`,
`_arg3`,
`_arg4`

in the current version of **LeD** (1.0.0) just the **cone** type will use all of 'em.

***
# Explaining Raycast
**Shadow** **Raycast** will throw a bunch of rays (_num_rays) and when it collides with something it'll create a shadow using as primitive vertex form
![i feel like that programmer coach using excadraw ngl](https://github.com/user-attachments/assets/d7ef80a9-81b1-4b51-a3f2-4bdc2924a002)

the number of rays will make it smoother, but less optmized.

# Drawing a circle with raycast

`Create event`
```gml
light = new Light(100, 100, 100, 1, c_orange, obj_wall);
light.set_candle_type("none");
light.set_shadow_type("circ")
```
`Draw Event`
the circle will use the number of rays and the optimizer, the second argument. more optimizer means fps that means less smoothness
```gml
light.update(mouse_x, mouse_y)
light.draw_light(128, 3) // 128 = number of rays, 3 = optimizer factor
``` 

# Drawing a cone with raycast

The cone is more complex. It uses the same sytem, but need more arguments. It is:
1. number of rays 
2. direction
3. fov
4. max_dist
5. optimizer

`Create Event`
```gml
light = new Light(100, 100, 100, 1, c_orange, obj_wall);
light.set_candle_type("none");
light.set_shadow_type("cone")
```
`Draw Event`
```gml
light.update(mouse_x, mouse_y)
light.draw_light(128, 0, 60, 100, 1); // i used optimizer as 1 because 128 rays is a "balanced" ammount
``` 

