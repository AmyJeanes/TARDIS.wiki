

## Use
` function(self, Entity/Player activator, Entity/Player caller)`

Direct hook to the ENT:Use() function.


## OnRemove
` function(self)`

Direct hook to the ENT:OnRemove() function.


## PartUsed
` function(self, TardisPart part, Player activator)`

Called whenever a part is used.


## Think
` function(self)`

Direct hook to the ENT:Think() function.


## Initialize
` function(self)`

Direct hook to the ENT:Initialize() function.


## PlayerEnter
` function(self, Player ply, Bool notp)`

Called when a player has entered the interior.


## PowerToggled
` function(self, Bool on)`

Called when power has been toggled. Bool on is the new power state.


## ShouldTakeDamage
`Bool takeDmg function(self, DamageInfo dmgInfo)`

Called when damage is received. Return false to negate the damage.


## OnHealthDepleted
` function(self)`

Called when health is zero.

## OnHealthChange
` function(self, Number newhealth, Number oldhealth)`

Triggered when health changes.


## PlayerInitialize
` function(self, Player ply)`

Called to initialize player data. net.Write* functions are available here to send data to the client.


## CanStartControlSequence
`Bool canStart function(self)`

Return false to prevent control sequence start.


## PostPlayerInitialize
` function(self, Player ply)`

Called after player data has been initialized.


## OnTakeDamage
` function(self, DamageInfo damageinfo)`

Called whenever the TARDIS takes damage.


## CanUsePart
`Bool canUse function(self, TardisPart part, Player activator)`

Called before a part is used. Return false to refuse.
