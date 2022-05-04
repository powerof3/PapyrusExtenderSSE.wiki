## Getters
### GetEnchantmentType
| Type | Value |
| --- | --- |
None | -1
Enchantment | 6
StaffEnchantment | 12
* Returns enchantment type. -1 if  is None
```papyrus
int Function GetEnchantmentType(Enchantment akEnchantment) global native
```

## Setters

Enchantment versions of `AddMagicEffectToSpell` and related functions in [Spell](Spell)
### AddMagicEffectToEnchantment
```papyrus
Function AddMagicEffectToEnchantment(Enchantment akEnchantment, MagicEffect akMagicEffect, float afMagnitude, int aiArea, int aiDuration, float afCost = 0.0, String[] asConditionList) global native	
```
### AddEffectItemToEnchantment
```papyrus
Function AddEffectItemToEnchantment(Enchantment akEnchantment, Enchantment akEnchantmentToCopyFrom, int aiIndex, float afCost = -1.0) global native	
```
### RemoveMagicEffectFromEnchantment
```papyrus
Function RemoveMagicEffectFromEnchantment(Enchantment akEnchantment, MagicEffect akMagicEffect, float afMagnitude, int aiArea, int aiDuration, float afCost = 0.0) global native
```
### RemoveEffectItemFromEnchantment
```papyrus
Function RemoveEffectItemFromEnchantment(Enchantment akEnchantment, Enchantment akEnchantmentToMatchFrom, int aiIndex) global native
```