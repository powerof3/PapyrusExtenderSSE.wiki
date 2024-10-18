## Setters

Potion versions of AddMagicEffectToSpell and related functions in [Spell](Spell)
### AddMagicEffectToPotion
```papyrus
Function AddMagicEffectToPotion(Potion akPotion, MagicEffect akMagicEffect, float afMagnitude, int aiArea, int aiDuration, float afCost = 0.0, String[] asConditionList) global native	
```
### AddEffectItemToPotion	
```papyrus
Function AddEffectItemToPotion(Potion akPotion, Potion akPotionToCopyFrom, int aiIndex, float afCost = -1.0) global native	
```
### RemoveMagicEffectFromPotion	
```papyrus
Function RemoveMagicEffectFromPotion(Potion akPotion, MagicEffect akMagicEffect, float afMagnitude, int aiArea, int aiDuration, float afCost = 0.0) global native
```
### RemoveEffectItemFromPotion
```papyrus
Function RemoveEffectItemFromPotion(Potion akPotion, Potion akPotionToMatchFrom, int aiIndex) global native
```
### SetPotionMagicEffect
```papyrus
Function SetPotionMagicEffect(Potion akPotion, MagicEffect akMagicEffect, int aiIndex) global native
```