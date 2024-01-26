# How-To

## Game Mechanics

* [Roll Formulas](https://github.com/itteerde/fvttconfig/wiki/Roll-Formulas)
* [Active Effects](https://github.com/itteerde/fvttconfig/wiki/Active-Effects)


## Ranges
- Aura-like effects, such as [Aura of Vitality](https://www.dndbeyond.com/spells/aura-of-vitality), should be able to affect a otherwise viable affected if any part of the affected is in range (token shortest path between the source token's and the target token's closest part being more than the `range`). If implemented by a circle `MeasuringTemplate` this means the template's range needs to be `2.5` higher than the range.


## LevelDB

I think we are looking at [leveljs](https://leveljs.org/). There are tools specifically for FVTT, but I guess we should also be able to read the databases with general tools, for debugging at least. Upon asking around there was very strong arguing against ever touching the DB. Seems the community trust in their database facade working flawlessly is extremely high, which should indicate very few problems ever having been found I'd think. So maybe we can table that for some time.