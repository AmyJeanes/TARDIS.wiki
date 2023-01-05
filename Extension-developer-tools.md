## TARDIS Debug Pointer

**How to use:** 
- run console command `tardis2_debug_pointer` in the console to spawn the pointer entity
- move the pointer with a physgun to get it to the required position
- click the pointer with the "USE" key (default: E) to output its coordinates into the console 

**Options:**
TBA

## TARDIS Lamps Debugger

**How to use:** 
- Toggled by a convar (console variable) called `tardis2_debug_lamps`
- If set to 1 in the console (`tardis2_debug_lamps 1`), it will make existing TARDIS lamps appear as lamp entities
- Respawning the TARDIS is required for it to take effect
- lamp entities can be moved around with a physgun, the "C" context menu and the color tool can help you set them up
- click the lamp with the "USE" key (default: E) to generate the code for adding this lamp into this current state into the TARDIS
(the code will be printed into the console)
- to disable this, set the convar to 0 (`tardis2_debug_lamps 0`)

## TARDIS TextureSet generator

**How to use:** 
- Toggled by a convar (console variable) called `tardis2_debug_textures` (1 to enable, 0 to disable)
- If enabled, spawning the TARDIS will print to the console a list of all its submaterials in a TextureSet format 

Example:
```lua
Interior textures:

{"self", 0, "models/cem/toyota_smith/ceiling"},
{"self", 1, "models/cem/toyota_smith/ceilingmesh"},
{"self", 2, "models/cem/toyota_smith/ceilingl_a"},
{"self", 3, "models/cem/toyota_smith/ceilingl_b"},

...

Interior part textures:

{"door", 0, "models/doctorwho1200/toyota/2013/exterior"},
{"door", 1, "models/doctorwho1200/toyota/2013/stjohn"},
{"door", 2, "models/doctorwho1200/toyota/2013/windows"},
{"toyota_audio_system", 0, "models/cem/toyota_smith/details"},
{"toyota_balls", 0, "models/cem/toyota_smith/details"},
{"toyota_bouncy_lever", 0, "models/cem/toyota_smith/details"},
{"toyota_console_details", 0, "models/cem/toyota_smith/details"},
{"toyota_console_details", 1, "models/cem/toyota_smith/detailsm"},
{"toyota_console_scanner", 0, "models/cem/toyota_smith/screen"},
{"toyota_console_scanner", 1, "models/cem/toyota_smith/console"},
...
```


## TARDIS Power / Warning state toggle

- `tardis2_debug_power` toggles the power in your TARDIS
- `tardis2_debug_warning` switches the TARDIS between 10% and 100% of health

Both only work for server administrators
We recommend using these only for debugging effects in different states, not for everyday gaming (since it might ruin the gameplay)