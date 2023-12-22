libretro environment callbacks are API extensions that the core requests from the frontend, which it can optionally support. QRetro intends to support as many of these as possible.

## List of libretro environment callbacks
### Key
- ✔ Supported and tested
- ❔ Supported in code, but untested
- ⚠ Partially supported
- ❌ Unsupported
### QRetro support status
| ID | Symbol | Status | Module | Comments / Examples |
| - | - | - | - | - |
| 1 | RETRO_ENVIRONMENT_SET_ROTATION | ✔ | QRetro | MAME sets this during load_game and, for example, mario.zip displays correctly. |
| 2 | RETRO_ENVIRONMENT_GET_OVERSCAN | ❔ | QRetro | Deprecated. No functionality. |
| 3 | RETRO_ENVIRONMENT_GET_CAN_DUPE | ❔ | QRetro | No functionality. |
| 4 | Deprecated | - | - | - |
| 5 | Deprecated | - | - | - |
| 6 | RETRO_ENVIRONMENT_SET_MESSAGE | ✔ | QRetro | Emits message through the onCoreMessage signal. |
| 7 | RETRO_ENVIRONMENT_SHUTDOWN | ✔ | QRetro | Closes the window which should call all deconstructors. MelonDSDS supports this. |
| 8 | RETRO_ENVIRONMENT_SET_PERFORMANCE_LEVEL | ✔ | QRetro | Supported but seemingly useless. |
| 9 | RETRO_ENVIRONMENT_GET_SYSTEM_DIRECTORY | ✔ | QRetroDirectories | PCSX2 loads BIOS from this location correctly. |
| 10 | RETRO_ENVIRONMENT_SET_PIXEL_FORMAT | ✔ | QRetro | |
| 11 | RETRO_ENVIRONMENT_SET_INPUT_DESCRIPTORS | ❌ | QRetro | Reads information but does nothing with it right now. |
| 12 | RETRO_ENVIRONMENT_SET_KEYBOARD_CALLBACK | ⚠ | QRetro | Certain keys that Qt only reads through events are not yet supported. DOSBox should use this? |
| 13 | RETRO_ENVIRONMENT_SET_DISK_CONTROL_INTERFACE | ❌ | - | Dolphin, PS1 emus should support this. |
| 14 | RETRO_ENVIRONMENT_SET_HW_RENDER | ⚠ | QRetro | Only OpenGL is supported, and quite buggy. |
| 15 | RETRO_ENVIRONMENT_GET_VARIABLE | ✔ | QRetroOptions | Older cores using core options v0 use this. |
| 16 | RETRO_ENVIRONMENT_SET_VARIABLES | ✔ | QRetroOptions | Older cores using core options v0 use this. |
| 17 | RETRO_ENVIRONMENT_GET_VARIABLE_UPDATE | ✔ | QRetroOptions | Gambette uses this and immediately updates palette when changed via options UI. |
| 18 | RETRO_ENVIRONMENT_SET_SUPPORT_NO_GAME | ❔ | QRetro | Press F, QUASI88 support this. Need testing. |
| 19 | RETRO_ENVIRONMENT_GET_LIBRETRO_PATH | ❔ | QRetroDirectories | - |
| 20 | Deprecated | - | - | - |
| 21 | RETRO_ENVIRONMENT_SET_FRAME_TIME_CALLBACK | ❌ | QRetro | [nogg-libretro](https://github.com/kivutar/nogg-libretro) appears to support this. |
| 22 | RETRO_ENVIRONMENT_SET_AUDIO_CALLBACK | ❌ | QRetro | Unknown which cores support this. |
| 23 | RETRO_ENVIRONMENT_GET_RUMBLE_INTERFACE | ❌ | QRetro | Stubbed; potentially out-of-scope for default gamepad driver, so may only be recorded and emitted as signals. |
| 24 | RETRO_ENVIRONMENT_GET_INPUT_DEVICE_CAPABILITIES | ❌ | QRetro | Unknown which cores support this. |
| 25 | RETRO_ENVIRONMENT_GET_SENSOR_INTERFACE | ❔ | QRetroSensors | Gyroscope and accelerometer are supported in code but untested, luminosity can be spoofed. | 
| 47 | RETRO_ENVIRONMENT_GET_AUDIO_VIDEO_ENABLE | ❔ | QRetroAudioVideoEnable | Supported in code but untested. |
| 48 | RETRO_ENVIRONMENT_GET_MIDI_INTERFACE | ❌ | QRetro | [QMidi](https://github.com/waddlesplash/QMidi) could be used for this. DOSBox may support this? |
| 51 | RETRO_ENVIRONMENT_GET_INPUT_BITMASKS | ✔ | QRetro | FCEUmm, PCSX2, Beetle VB, Beetle Saturn, and more support this. |
| 52 | RETRO_ENVIRONMENT_GET_CORE_OPTIONS_VERSION | ❔ | QRetroOptions | Cores that support options version > 0 should use this. |