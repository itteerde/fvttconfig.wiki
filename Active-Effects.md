# Quick Access

## Attack Bonus or Attack Damage Bonus
* Melee Weapon Attacks: `system.bonuses.mwak.attack` and `system.bonuses.mwak.damage`
* Ranged Weapon Attacks: `system.bonuses.rwak.attack` and `system.bonuses.rwak.damage`
* Melee Spell Attacks: `system.bonuses.msak.attack` and `system.bonuses.msak.damage`
* Ranged Spell Attacks: `system.bonuses.rsak.attack` and `system.bonuses.rsak.damage`

# Definitions

* [number] is any integer.
* [formula] is any roll formula (for an optimistic understanding of any).

# How-To

The options available can be investigated by looking into the Actor's RollData, for example
```js
let actor = canvas.tokens.controlled[0].actor
actor.getRollData()
```

# Links

* https://hackmd.io/@foundryvtt-dnd5e/active-effects