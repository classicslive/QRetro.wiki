libretro environment callbacks are API extensions that the core requests from the frontend, which it can optionally support. QRetro intends to support as many of these as possible.

## List of libretro environment callbacks
### Key
- ✔ Supported and tested
- ❔ Supported in code, but untested
- ⚠ Partially supported
- ❌ Unsupported
### QRetro support status
| ID | Symbol | Status | Comments / Examples |
| - | - | - | - |
| 1 | RETRO_ENVIRONMENT_SET_ROTATION | ✔ | MAME sets this during load_game and, for example, mario.zip displays correctly. |
| 2 | RETRO_ENVIRONMENT_GET_OVERSCAN | ❔ | Deprecated. No functionality. |
| 3 | RETRO_ENVIRONMENT_GET_CAN_DUPE | ❔ | No functionality. |
| 4 | Deprecated | - | - |
| 5 | Deprecated | - | - |
| 6 | RETRO_ENVIRONMENT_SET_MESSAGE | ✔ | Emits message through the onCoreMessage signal. |
| 7 | RETRO_ENVIRONMENT_SHUTDOWN | ✔ | Closes the window which should call all deconstructors. MelonDSDS supports this. |
| 8 | RETRO_ENVIRONMENT_SET_PERFORMANCE_LEVEL | ✔ | Supported but seemingly useless. |
| 9 | RETRO_ENVIRONMENT_GET_SYSTEM_DIRECTORY | ✔ | PCSX2 loads BIOS from this location correctly. |
| 10 | RETRO_ENVIRONMENT_SET_PIXEL_FORMAT | ✔ | |
| 11 | RETRO_ENVIRONMENT_SET_INPUT_DESCRIPTORS | ❌ | Reads information but does nothing with it right now. |
| 12 | RETRO_ENVIRONMENT_SET_KEYBOARD_CALLBACK | ⚠ | Certain keys that Qt only reads through events are not yet supported. DOSBox should use this? |
| 13 | RETRO_ENVIRONMENT_SET_DISK_CONTROL_INTERFACE | ❌ | Dolphin, PS1 emus should support this. |
| 14 | RETRO_ENVIRONMENT_SET_HW_RENDER | ⚠ | Only OpenGL is supported, and quite buggy. |
| 15 | RETRO_ENVIRONMENT_GET_VARIABLE | ✔ | Older cores using core options v0 use this. |
| 16 | RETRO_ENVIRONMENT_SET_VARIABLES | ✔ | Older cores using core options v0 use this. |
| 17 | RETRO_ENVIRONMENT_GET_VARIABLE_UPDATE | ✔ | Gambette uses this and immediately updates palette when changed via options UI. |
| 18 | RETRO_ENVIRONMENT_SET_SUPPORT_NO_GAME | ❔ | Press F, QUASI88 support this. Need testing. |
| 19 | RETRO_ENVIRONMENT_GET_LIBRETRO_PATH | 
| 20 | Deprecated | - | - |
| 21 | RETRO_ENVIRONMENT_SET_FRAME_TIME_CALLBACK | ❌ | [nogg-libretro](https://github.com/kivutar/nogg-libretro) appears to support this. |
| 22 | RETRO_ENVIRONMENT_SET_AUDIO_CALLBACK | ❌ | Unknown which cores support this. |
| 23 | RETRO_ENVIRONMENT_GET_RUMBLE_INTERFACE | ❌ | Stubbed; potentially out-of-scope for default gamepad driver, so may only be recorded and emitted as signals. |
| 24 | RETRO_ENVIRONMENT_GET_INPUT_DEVICE_CAPABILITIES | ❌ | Unknown which cores support this. |
| 25 | RETRO_ENVIRONMENT_GET_SENSOR_INTERFACE | ❔ | 