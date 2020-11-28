

## Draw
` function(self)`

Called when the interior is drawn.


## PreDraw
` function(self)`

Called before the interior is drawn.


## Think
` function(self)`

Direct hook into ENT:Think()


## PostDrawTranslucentRenderables
` function(self)`

Called after translucent models are drawn.


## DrawPart
` function(self)`

Called when a part is drawn.


## ShouldDrawLight
`Bool drawLight function(self, Int? lightID, DLight? light)`

Queried to know if the current light should be drawn.


## PlayerInitialize
` function(self, Player ply)`

Used to initialize client data, net.Read* functions are available to read server sent data.


## PreDrawPart
` function(self)`

Called before a part is drawn.


## ShouldDraw
`Bool dontDraw function(self)`

Return false to hide the interior in the current drawing context.

## OnRemove
` function(self)`

Direct hook into ENT:OnRemove()


## Initialize
` function(self)`

Direct hook into ENT:Initialize()
