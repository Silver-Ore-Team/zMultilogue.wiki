zMultilogue since version v0.1.0 has advanced camera system, that allows the user to manipulate dialog camera.

## Camera modes
1. Default - Normal dialog camera
2. Advanced - Source and target are controlled by the user, camera events are automatic
3. Full - Source, target and camera events are controlled by the user

## Functions

### `zMulCam_SetMode`
Changes the camera mode
```cpp
func void zMulCam_SetMode(var int mode) {};
```
**Parameters**  
- `var int mode` - camera mode (`0` = default, `1` = advanced, `2` = full)

### `zMulCam_SetNpcs`
Sets the target and source NPC's for the camera. In full mode also executes camera event
```cpp
func void zMulCam_SetNpcs(var C_NPC source, var C_NPC target) {};
```
**Parameters**  
- `var C_NPC source` - camera source NPC
- `var C_NPC target` - camera target NPC