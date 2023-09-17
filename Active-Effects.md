# Quick Access

## Attack Bonus or Attack Damage Bonus
### Melee Weapon Attacks
```js
system.bonuses.mwak.attack
``` 
and 
```js
system.bonuses.mwak.damage
```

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

# Available Data

## Attack Bonus or Attack Damage Bonus
* Melee Weapon Attacks: `system.bonuses.mwak.attack` and `system.bonuses.mwak.damage`
* Ranged Weapon Attacks: `system.bonuses.rwak.attack` and `system.bonuses.rwak.damage`
* Melee Spell Attacks: `system.bonuses.msak.attack` and `system.bonuses.msak.damage`
* Ranged Spell Attacks: `system.bonuses.rsak.attack` and `system.bonuses.rsak.damage`

## Abilities

For every Ability score there is the same data available. The [ability] needs to be subtituted with the abbreviation required.

The abbreviations are
* Charisma: `cha`
* Constitution: `con`
* Dexterity: `dex`
* Intelligence: `int`
* Strength: `str`
* Wisdom: `wis`

The date available for each is
* Skill Check bonus: `abilities.[ability].bonuses.check`
* Save bonus: `abilities.[ability].bonuses.save`

**TODO:** more are almost certainly working, too, for example modifying `max`.

# Links

* https://hackmd.io/@foundryvtt-dnd5e/active-effects