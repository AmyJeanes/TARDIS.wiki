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