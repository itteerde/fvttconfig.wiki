# Quick Access

## Attack Bonus or Attack Damage Bonus

* Melee Weapon Attacks: `system.bonuses.mwak.attack` and  `system.bonuses.mwak.damage`
* Ranged Weapon Attacks: `system.bonuses.rwak.attack` and `system.bonuses.rwak.damage`
* Melee Spell Attacks: `system.bonuses.msak.attack` and `system.bonuses.msak.damage`
* Ranged Spell Attacks: `system.bonuses.rsak.attack` and `system.bonuses.rsak.damage`

## Armor
* Bonus to AC (if the armor is calculated as default): `system.attributes.ac.bonus`

# Definitions

* [number] is any integer.
* [formula] is any roll formula (for an optimistic understanding of any).

# How-To

The options available can be investigated by looking into the Actor's RollData, for example
```js
let actor = canvas.tokens.controlled[0].actor
actor.getRollData()
```
Note `flags.dnd5e`.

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
* Value: `system.abilities.[ability].value`

**TODO:** more are almost certainly working, too, for example modifying `max`.

## Armor
* Bonus to AC (if the armor is calculated as default): `system.attributes.ac.bonus`


## Movement
```js
system.attributes.movement
{
    "burrow": 0,
    "climb": 0,
    "fly": 0,
    "swim": 0,
    "walk": 30,
    "units": "ft",
    "hover": false
}
```
like:
- Movement Speed (Walk): `system.attributes.movement.walk`


## Skills

For ever Skill there is the same data available. The [skill] needs to replaced by the abbreviation required.

The abbreviations are:
* Animal Handling: `ani`
* Acrobatics: `arc` (their typo, not mine)
* Athletics: `ath`
* Deception: `dec`
* History: `his`
* Insight: `ins`
* Investigation: `inv`
* Intimidation: `itm`
* Medicine: `med`
* Nature: `nat`
* Persuasion: `per`
* Perception: `prc`
* Performance: `prf`
* Religion: `rel`
* Slight Of Hand: `slt`
* Stealth: `ste`
* Survival: `sur`

## Saves

* all: `system.bonuses.abilities.save`
* stat: `system.abilities.[abbreviation].bonuses.save`

Data
* Skill Check bonus: `skills.[skill].bonus.check`
* Passive bonus: `skills.[skill].bonus.passive`

## Senses

- Darkvision: `system.attributes.senses.darkvision`


# Examples

- `Aid` only gets one time keeping and targeting token style `ActiveEffect` that should be applied to all Targets. The increase in `tempmax` would work, but `ActiveEffect`s cannot heal (or they would permanently keep the target at full health), and splitting the resolution in two between automation and by hand seems not a good idea (confusing).
- `Banishment` only gets one time keeping and targting token style `ActiveEffect` that should be applied to all Targets. The caster's Actor should get the `Concentrating` `Status` (Condition). The `ActiveEffect` upon being assigned actually gets an `origin` information that allows tracking the source, but it is hard to imagine running in any significant number of cases where the link is not obvious or easy to figure out (resuming combat with sessions break).
- `False Life` only gets the time keeping and targeting token style `ActiveEffect` without `changes` as adding a resource would happen over and over again (`ActiveEffect`s don't work for `hp` or `temphp` [`value`, they can, with caution, be used for the maxima]).
- `Hexblade's Curse` only gets time keeping and targeting token style `ActiveEffect` as the `changes` would apply always for the Duration, while they in fact only are to be applied when afflicting the cursed Target. The `ActiveEffect` is to be applied to the Target.

# Links

* https://github.com/foundryvtt/dnd5e/wiki/Active-Effect-Guide
* https://hackmd.io/@foundryvtt-dnd5e/active-effects