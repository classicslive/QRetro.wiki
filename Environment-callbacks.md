# Environment callbacks

libretro environment callbacks are API extensions that the core requests from the frontend, which it can optionally support. QRetro intends to support as many of these as possible.

## List of libretro environment callbacks
| ID | Symbol | Status | Comments / Examples |
| - | - | - | - |
| 1 | RETRO_ENVIRONMENT_SET_ROTATION | ✔ Supported | MAME sets this during load_game and, for example, mario.zip displays correctly. |
| 2 | RETRO_ENVIRONMENT_GET_OVERSCAN | ❔ Untested | Deprecated. No functionality. |
| 3 | RETRO_ENVIRONMENT_GET_CAN_DUPE | ❔ Untested | No functionality. |
| 4 | Deprecated | - | - |
| 5 | Deprecated | - | - |
| 6 | RETRO_ENVIRONMENT_SET_MESSAGE | ✔ Supported | Emits message through the onCoreMessage signal. |
| 7 | RETRO_ENVIRONMENT_SHUTDOWN | ❔ Untested | Closes the window which should call all deconstructors. NDS emus implement this if a game shuts the console down? |
| 8 | RETRO_ENVIRONMENT_SET_PERFORMANCE_LEVEL | ✔ Supported | Supported but seemingly useless. |
| 9 | RETRO_ENVIRONMENT_GET_SYSTEM_DIRECTORY | ✔ Supported | PCSX2 loads BIOS from this location correctly. |
| 10 | RETRO_ENVIRONMENT_SET_PIXEL_FORMAT | ✔ Supported | |
| 11 | RETRO_ENVIRONMENT_SET_INPUT_DESCRIPTORS | ❌ Unsupported | Reads information but does nothing with it right now. |
| 12 | RETRO_ENVIRONMENT_SET_KEYBOARD_CALLBACK | ⚠ WIP, untested | Certain keys that Qt only reads through events are not yet supported. DOSBox should use this? |
| 13 | RETRO_ENVIRONMENT_SET_DISK_CONTROL_INTERFACE | ❌ Unsupported | Dolphin, PS1 emus should support this. |
| 14 | RETRO_ENVIRONMENT_SET_HW_RENDER | ⚠ WIP | Only OpenGL is supported, and quite buggy. |
| 15 | RETRO_ENVIRONMENT_GET_VARIABLE | ✔ Supported | Older cores using core options v0 use this. |
| 16 | RETRO_ENVIRONMENT_SET_VARIABLES | ✔ Supported | Older cores using core options v0 use this. |
| 17 | RETRO_ENVIRONMENT_GET_VARIABLE_UPDATE | ✔ Supported | Gambette uses this and immediately updates palette when changed via options UI. |