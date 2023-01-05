

## PreDrawPortal
` function(self)`

Called before any world portal is drawn.


## ShouldTurnOffFlightSound
`Bool shouldOff function(self)`

Return true to force flight sound off.


## StopDemat
` function(self)`

Called when the TARDIS has fully dematerialized.


## VortexEnabled
` function(self)`

 Returns whether or not the vortex is enabled.
Probably shouldn't add hooks to this. Better to use Exterior:IsVortexEnabled(Player pilot)?


## PostDrawPortal
` function(self)`

Called after any world portal is drawn.


## ShouldDrawProjectedLight
`Bool dontDraw function(self)`

Queried before the exterior flashlight effect is drawn.


## PreDrawPart
` function(self, TardisPart part)`

Called before a part's own Draw() function.


## ShouldTurnOnLight
`Bool forceOn function(self)`

Queried to force the exterior lamp on.


## ShouldTurnOffLight
`Bool forceOff function(self)`

Queried to force the exterior lamp off.


## PreDraw
` function(self)`

Called before the TARDIS is drawn.


## Initialize
` function(self)`

Direct hook to ENT:Initialize()


## Think
` function(self)`

Direct hook to ENT:Think()


## ShouldEmitDoorSound
`Bool noSound function(self)`

Return false to prevent door sounds.


## DrawPart
` function(self, TardisPart part)`

Called when a part is drawn.


## ShouldNotRenderPortal
`Bool dontRender, Bool drawBlack function(self, Entity portalParent, WorldPortal portal, WorldPortal exitPortal, Vector origin?)`

Queried if the world portal should be drawn.


## OnRemove
` function(self)`

Direct hook to ENT:OnRemove()


## PlayerInitialize
` function(self, Player ply)`

Called to initialize player data, net.Read* functions are available here to read data sent from the server.


## Destination
` function(self, Player ply, enabled)`

Called when Destination selection is entered (DeLorean teleporter)


## PilotChanged
` function(self, Player oldPilot, Player newPilot)`

Called when the pilot changes.


## Draw
` function(self)`

Called when the exterior is going to be drawn.


## PlayerExit
` function(self, Player ply, Bool forced, Bool notp)`

Called when a player exits.
