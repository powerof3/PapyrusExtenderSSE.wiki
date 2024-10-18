## Setters

Scroll versions of `AddMagicEffectToSpell` and related functions in [Spell](Spell)

### AddMagicEffectToScroll
```papyrus
Function AddMagicEffectToScroll(Scroll akScroll, MagicEffect akMagicEffect, float afMagnitude, int aiArea, int aiDuration, float afCost = 0.0, String[] asConditionList) global native	
```
### AddEffectItemToScroll
```papyrus	
Function AddEffectItemToScroll(Scroll akScroll, Scroll akScrollToCopyFrom, int aiIndex, float afCost = -1.0) global native	
```
### RemoveMagicEffectFromScroll
```papyrus	
Function RemoveMagicEffectFromScroll(Scroll akScroll, MagicEffect akMagicEffect, float afMagnitude, int aiArea, int aiDuration, float afCost = 0.0) 
global native
```
### RemoveEffectItemFromScroll	
```papyrus
Function RemoveEffectItemFromScroll(Scroll akScroll, Scroll akScrollToMatchFrom, int aiIndex) global native
```
### SetScrollMagicEffect
```papyrus
Function SetScrollMagicEffect(Scroll akScroll, MagicEffect akMagicEffect, int aiIndex) global native
```