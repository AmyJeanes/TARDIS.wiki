

## health-change
` function(self)`

**TODO:** This hook should be renamed as it breaks naming conventions.

Triggered when health changes.


## DoorCollisionOverride
`Bool shouldCollide function(self)`

Return true to force doors to collide. Prevents player from walking through the potentially open doors.


## ShouldExteriorDoorCollide
`Bool dontCollide function(self)`

Return false to stop exterior door from colliding.


## PhysicsUpdate
` function(self, PhysObj physobj)`

Called on every physics update.


## ShouldTurnOffRotorwash
`Bool forceOff function(self)`

Return true to force rotorwash to turn off.


## LockedUse
` function(self, Entity/Player activator, Entity/Player caller)`

Called when the TARDIS is used while locked. Return true to suppress default locked message sent to player chat.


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

Return false to prevent anyone from entering via teleport, with WALK+USE or when there is no interior.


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

Called before dematerializing.


## CanTurnOffFlight
`Bool canOff function(self)`

Called before flight is disabled.


## CanPlayerEnter
`Bool canEnter function(self, ply)`

Return false to disallow player entry.


## ShouldThinkFast
`Bool function(self)`

Return true to think faster. Useful for accurate timesteps for e.g. animations.


## Initialize
` function(self)`

Direct hook to the ENT:Initialize() function.


## CanLock
`Bool canLock function(self)`

**TODO:** This hook breaks the TARDIS hook principals as it explicitly requires a hook to return true to allow locking.
This should be changed to return false to disallow but otherwise allow by default.

Return true to allow locking.


## CanMat
`Bool canMat function(self)`

Return false to disallow materialisation.


## PowerToggled
` function(self, Bool on)`

Called when power has been toggled. `Bool on` is the new power state.


## ShouldTurnOnRotorwash
` function(self)`

Return true to enable rotorwash, overridden by ShouldTurnOffRotorwash hook.


## ShouldTakeDamage
`Bool takeDmg function(self, DamageInfo dmgInfo)`

Called when damage is received. Return false to negate the damage.


## PlayerInitialize
` function(self, Player ply)`

Called to initialize player data. net.Write* functions are available here to send initial data to the client.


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

Return false to hide the vortex, useful for e.g. Destination scanner camera.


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

Called after player data has been sent.


## Think
` function(self)`

Direct hook to the ENT:Think() function,
