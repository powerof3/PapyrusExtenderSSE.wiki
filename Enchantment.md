## Enchantment Types
| Type | Value |
| --- | --- |
Enchantment | 6
StaffEnchantment | 12

## Getters

```papyrus
;Returns enchantment type. -1 if  is None
int Function GetEnchantmentType(Enchantment akEnchantment) global native
```

## Setters

See [Spell](Spell) for implementing `AddMagicEffectToEnchantment` and related functions

```papyrus
Function AddMagicEffectToEnchantment(Enchantment akEnchantment, MagicEffect akMagicEffect, float afMagnitude, int aiArea, int aiDuration, float afCost = 0.0, String[] asConditionList) global native	

;Adds effectitem from Enchantment to target Enchantment, at given index. Same as above function, but less verbose, and preserves all conditions. Optional cost argument.
Function AddEffectItemToEnchantment(Enchantment akEnchantment, Enchantment akEnchantmentToCopyFrom, int aiIndex, float afCost = -1.0) global native	

;Removes magic effect from Enchantment that matches magnitude/area/duration/cost.
Function RemoveMagicEffectFromEnchantment(Enchantment akEnchantment, MagicEffect akMagicEffect, float afMagnitude, int aiArea, int aiDuration, float afCost = 0.0) global native

;Removes effectitem from Enchantment that matches Enchantment at index.
Function RemoveEffectItemFromEnchantment(Enchantment akEnchantment, Enchantment akEnchantmentToMatchFrom, int aiIndex) global native
```