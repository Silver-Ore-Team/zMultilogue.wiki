zMultilogue since version v0.1.0 has advanced camera system, that allows the user to manipulate dialog camera.

## Camera working principle

Dialog camera operates based on `Source` and `Target` vobs. `Source` is the object from behind which the camera is casted and `Target` is the object at which the camera is casted. At every `AI_Output` call it is checked if the speaker has changed and if so the camera event is executed. zMultilogue allows to change `Source` and `Target` and also ecxeute camera events independent.

## Camera modes
1. Default - Default dialog camera
2. Advanced - `Source` and `Target` are controlled by the user, camera events are automatic
3. Full - `Source`, `Target` and camera events are controlled by the user

## Functions

### `zMulCam_SetMode`
Changes the camera mode
```cpp
func void zMulCam_SetMode(var int mode) {};
```
**Parameters**  
- `var int mode` - camera mode (`0` = default, `1` = advanced, `2` = full)
---
### `zMulCam_SetNpcs`
Sets the target and source NPC's for the camera
```cpp
func void zMulCam_SetNpcs(var C_NPC source, var C_NPC target) {};
```
**Parameters**  
- `var C_NPC source` - source NPC
- `var C_NPC target` - target NPC
---
### `zMulCam_SetTargetNpc`
Sets the target NPC for the camera
```cpp
func void zMulCam_SetTargetNpc(var C_NPC npc) {};
```
**Parameters**  
- `var C_NPC npc` - target NPC
---
### `zMulCam_SetSourceNpc`
Sets the source NPC for the camera
```cpp
func void zMulCam_SetSourceNpc(var C_NPC npc) {};
```
**Parameters**  
- `var C_NPC npc` - source NPC
---
### `zMulCam_SetTargetVob`
Sets the target Vob for the camera
```cpp
func void zMulCam_SetTargetVob(var string vobName) {};
```
**Parameters**  
- `var string vobName` - name of the target Vob
---
### `zMulCam_SetSourceVob`
Sets the source Vob for the camera
```cpp
func void zMulCam_SetSourceVob(var string vobName) {};
```
**Parameters**  
- `var string vobName` - name of the source Vob
---
### `zMulCam_Event`
Executes the camera event (only in FULL mode)
```cpp
func void zMulCam_Event() {};
```
---
### `zMulCam_Reset`
Resets the camera to the default state instantly
```cpp
func void zMulCam_Reset() {};
```