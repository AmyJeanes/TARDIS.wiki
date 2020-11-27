

## health-change
` function(self)`

Triggered when health changes.


## DoorCollisionOverride
`Bool shouldCollide function(self)`

Return true to force doors to collide.


## ShouldExteriorDoorCollide
`Bool dontCollide function(self)`

Return false to stop exterior door from colliding.


## PhysicsUpdate
` function(self, PhysObj physobj)`

Called on every physics update


## ShouldTurnOffRotorwash
`Bool forceOff function(self)`

Forces rotorwash to turn off


## LockedUse
` function(self, Entity/Player activator, Entity/Player caller)`

Called when the TARDIS is used.


## OnTakeDamage
` function(self, DamageInfo damageinfo)`

Called whenever the TARDIS takes damage.


## PhysicsCollide
` function(self, CollisionData colData, PhysObj collider)`

Called when the TARDIS collides.


## PlayerExit
` function(self, Player ply, Bool forced, Bool notp)`

Called when a player exits.


## CanPlayerEnterDoor
`Bool canEnter function(self)`

Return false to prevent anyone from entering via WALK+USE.


## CanPlayerExit
`Bool canExit function(self, Player ply)`

Called when a player tries to exit.


## PostPlayerExit
` function(self, Player ply, Bool forced, Bool notp)`

Called after a player has exited the interior.


## CanTurnOnFlight
`Bool canOn function(self)`

Called before flight is enabled.


## health-depleted
` function(self)`

Called when health is zero.


## PilotChanged
` function(self, Player oldPilot, Player newPilot)`

Called when the pilot changes.


## CanTogglePower
`Bool canToggle function(self)`

Called before power is toggled.


## BodygroupChanged
` function(self, bodygroup, value)`

Called when a bodygroup is changed.


## CanDemat
`Bool canDemat function(self)`

Called before de-materializing.


## CanTurnOffFlight
`Bool canOff function(self)`

Called before flight is disabled.


## CanPlayerEnter
`Bool canEnter function(self, ply)`

Called when a player tries to enter?


## ShouldThinkFast
`Bool function(self)`

Return true to think faster.


## Initialize
` function(self)`

Direct hook to the ENT:Initialize() function.


## CanLock
`Bool canLock function(self)`

Called before locking the doors.


## CanMat
`Bool canMat function(self)`

Called before materializing.


## PowerToggled
` function(self, Bool on)`

Called when power has been toggled. `Bool on` is the new power state.


## ShouldTurnOnRotorwash
`Forces the rotorwash to turn on. function(self)`

self


## ShouldTakeDamage
`Bool takeDmg function(self, DamageInfo dmgInfo)`

Called when damage is received. Return false to negate the damage.


## PlayerInitialize
` function(self, Player ply)`

Called to initialize player data


## CanToggleDoor
`Bool canToggle function(self, Bool doorstate)`

Called when the door is going to be toggled.


## Use
` function(self, Entity/Player activator, Entity/Player caller)`

Direct hook to the ENT:Use() function.


## MatStart
` function(self)`

Called when materialization has started.


## CanTurnOnFloat
`Bool canOn function(self)`

Called before float is enabled. Return false to refuse.


## SkinChanged
` function(self, Integer skinNumber)`

Called when the exterior skin is changed.


## VortexEnabled
` function(Returns whether or not the vortex is enabled )`

 Probably shouldn't add hooks to this. Better to use Exterior:IsVortexEnabled(Player pilot)?


## PlayerEnter
` function(self, Player ply, Bool notp)`

Called when a player has entered the TARDIS.


## StopDemat
` function(self)`

Called when the TARDIS has fully dematerialized.

## StopMap
`function(self)`

Called when the TARDIS has fully materialized.

## CanTriggerHads
`Bool canHads function(self)`

Called before HADS is triggered. Return false to prevent triggering.


## OnRemove
` function(self)`

Direct hook to the ENT:OnRemove() function.


## CanTurnOffFloat
`Bool canOff function(self)`

Called before float is turned off. Return false to refuse.


## PostPlayerInitialize
` function(self, Player ply)`

Unknown. Called after player data has been initialized?


## Think
` function(self)`

Direct hook to the ENT:Think() function
