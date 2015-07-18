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

## Fonts
All fonts are scaled by screen resolution, meaning some may be copies of other fonts but scaled appropriately
#### TARDIS-Default
`DermaDefault` font scaled
#### TARDIS-Main
Roboto size 50
#### TARDIS-Large
Roboto size 40
#### TARDIS-Med
Roboto size 24
#### TARDIS-PageName
Roboto size 20

## Functions
#### ENT:AddScreen
`ENT:AddScreen(string name, function callback)`
This function is used to add a screen to the array of buttons presented to the user when they open the menu. The callback has 3 arguments: `entity self, panel frame, panel screen`. `self` is the exterior entity, `frame` is the frame which you should parent your derma items to, and `screen` is the entire screen panel.

#### 