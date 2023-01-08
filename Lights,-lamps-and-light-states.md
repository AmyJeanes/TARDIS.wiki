> Note: a TARDIS can not have more than 3 lights; it can have as many lamps as you like, as long as it doesn't become laggy

## Adding lights to the addon
The lights are specified in two tables: `Light` (for the main light) and `Lights` (for the additional ones).

```lua
T.Interior = {
    ...
    Light = { <main light data> },
    Lights = {
        { <1st additional light data> },
        { <2nd additional light data> },
    },   
    ...
}
```

The defining parameters for each light are:  `color`, `pos`, `brightness`, `falloff`  

You can specify the similar options for the warning state: `warn_color`, `warn_pos`, `warn_brightness`, `warn_falloff`  
The unspecified options are defaulted to normal state values

To make the light work when power is disabled, you can add the `nopower` parameter
It allows extra parameters for the power-off state:
`off_color`, `off_pos`, `off_brightness`, `off_falloff`
and similarly, to the warning state with no power:
`off_warn_color`, `off_warn_pos`, `off_warn_brightness`, `off_warn_falloff`

Example:
```lua
Light = {
    color = Color(255, 50, 0),
    pos = Vector(0, 0, 120),
    brightness = 5,
    falloff = 10,

    warn_color = Color(255, 0, 0),
    warn_pos = Vector(0, 0, 130),
    warn_brightness = 3,
    -- warn_falloff is defaulted to 10

    nopower = false,
},
Lights = {
    {
        color = Color(255, 50, 255),
        pos = Vector(100, 0, 30),
        brightness = 5,
        falloff = 10,

        warn_color = Color(255, 0, 0),
        warn_pos = Vector(100, 0, 40),
        warn_brightness = 3,
        warn_falloff = 10,

        nopower = true,

        off_color = Color(0, 0, 160),
        off_pos = Vector(0, 0, 80),
        off_brightness = 2,
        off_falloff = 10,

        off_warn_color = Color(0, 0, 160),
        off_warn_pos = Vector(0, 0, 80),
        off_warn_brightness = 0.5,
        off_warn_falloff = 30,
    },
    {
        color = Color(255, 50, 255),
        pos = Vector(-100, 0, 30),
        brightness = 5,

        warn_color = Color(0,255,10),
        warn_brightness = 1,
    },
}
```



