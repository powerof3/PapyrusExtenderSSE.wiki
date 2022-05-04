## Spell Types

<details>
  <summary>Click to expand!</summary>

| Projectile | Type
| - | - |
Spell | 0
Disease | 1
Power | 2
LesserPower | 3
Ability | 4
Poison | 5
Addiction | 6
Voice | 7
</details>

## Getters

```papyrus
;Returns spell type. -1 if spell is None
int Function GetSpellType(Spell akSpell) global native
```

## Setters

```papyrus
;ConditionItemObject | Function ID | parameter 1 | parameter 2 | OPCode | float | ANDOR

;conditions which have no parameters (eg. IsSneaking) / take in forms (GetIsRace) work
;conditions which accept int/float/strings are skipped

;Subject | HasMagicEffectKeyword | MagicInvisibility	 | NONE | == | 0.0 | AND - in game
;Subject | HasMagicEffectKeyword | 0001EA6F ~ Skyrim.esm | NONE | == | 0.0 | AND - in papyrus	

Function AddMagicEffectToSpell(Spell akSpell, MagicEffect akMagicEffect, float afMagnitude, int aiArea, int aiDuration, float afCost = 0.0, String[] asConditionList) global native	

;Adds effectitem from spell to target spell, at given index. Same as above function, but less verbose, and preserves all conditions.
Function AddEffectItemToSpell(Spell akSpell, Spell akSpellToCopyFrom, int aiIndex, float afCost = -1.0) global native	

;Removes magic effect from spell that matches magnitude/area/duration/cost.
Function RemoveMagicEffectFromSpell(Spell akSpell, MagicEffect akMagicEffect, float afMagnitude, int aiArea, int aiDuration, float afCost = 0.0) global native

;Removes effectitem from spell that matches spell at index.
Function RemoveEffectItemFromSpell(Spell akSpell, Spell akSpellToMatchFrom, int aiIndex) global native

;Sets casting type of spell (and all attached magic effects)
Function SetSpellCastingType(Spell akSpell, int aiType) global native

;Sets delivery type of spell (and all attached magic effects)
Function SetSpellDeliveryType(Spell akSpell, int aiType) global native
```