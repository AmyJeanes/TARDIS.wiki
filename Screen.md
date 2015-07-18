The screen API is used to create different menus on the 3D2D and pop-up screens in the interior. To create a screen, you should place it in the `modules/screens` folder of either the exterior or interior. Placing it in the interior will make it only available when the interior exists.

## Variables
#### ENT.screenres
Returns the resolution of the screen as a multiplier

#### ENT.screenx
Returns the width of the screen in pixels

#### ENT.screeny
Returns the height of the screen in pixels

#### ENT.screengap
Returns a suitable padding space, factoring in the screen resolution

#### ENT.screengap2
Returns `ENT.screengap * 2`

## Functions
#### ENT:AddScreen
`ENT:AddScreen(string name, function callback)`
This function is used to add a screen to the array of buttons presented to the user when they open the menu. The callback has 3 arguments: `entity self, panel frame, panel screen`. `self` is the exterior entity, `frame` is the frame which you should parent your derma items to, and `screen` is the entire screen panel.

###