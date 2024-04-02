# Abilities

The specific keys are `str`, `dex`, `con`, `int`, `wis`, and `cha`, to be used like `@abilities.dex.mod`.

### Divine Smite (not tested)

```txt
min(@item.level+1,5)d8
min(@item.level+2,6)d8
```

### Spiritual Weapon
```txt
floor(@item.level/2)d8+@mod
```

# Links
- [dnd5e](https://github.com/foundryvtt/dnd5e/wiki/Roll-Formulas)