## Getters
### GetActiveEffects
* Gets all magiceffects currently on the actor. Filters out inactive and hideinui spells.
```papyrus
MagicEffect[] Function GetActiveEffects(Actor akActor, bool abShowInactive = false) global native
```
### GetActorAlpha
```papyrus
float Function GetActorAlpha(Actor akActor) global native
```
### GetActorRefraction
```papyrus
float Function GetActorRefraction(Actor akActor) global native
```
### GetActorState
| Type | Value
| -------------  | ---------
Alive | 0
Dying | 1
Dead | 2
Unconscious | 3
Reanimate | 4
Recycle | 5
Restrained | 6
EssentialDown | 7
Bleedout | 8
* Gets actor life state 
```papyrus
int Function GetActorState(Actor akActor) global native
```
### GetActorSoulSize
* Gets actor soul size
```papyrus
int Function GetActorSoulSize(Actor akActor) global native
```
### GetActorValueModifier
| Type | Value
| -------------  | ---------
Permanent | 0
Temporary| 1
Damage | 2
```papyrus
float Function GetActorValueModifier(Actor akActor, int aiModifier, String asActorValue) global native
```
### GetCriticalStage
* See [SetCriticalStage](https://www.creationkit.com/index.php?title=SetCriticalStage_-_Actor)
```papyrus
int Function GetCriticalStage(Actor akActor) global native
```
### GetCombatAllies	
```papyrus
Actor[] Function GetCombatAllies(Actor akActor) global native
```
### GetCombatTargets
```papyrus	
Actor[] Function GetCombatTargets(Actor akActor) global native
````
### GetCommandedActors
* Gets all summons commanded by this actor
```papyrus
Actor[] Function GetCommandedActors(Actor akActor) global native
```
### GetCommandingActor
* Gets the owner of summoned actor
```papyrus
Actor Function GetCommandingActor(Actor akActor) global native
```
### GetEquippedAmmo
```papyrus
Ammo Function GetEquippedAmmo(Actor akActor) global native
```
### GetEquippedWeaponIsPoisoned
* Checks if the equipped weapon is poisoned
```papyrus
bool Function GetEquippedWeaponIsPoisoned(Actor akActor, bool abLeftHand) global native	
```
### GetEquippedWeaponPoison
```papyrus
Potion Function GetEquippedWeaponPoison(Actor akActor, bool abLeftHand) global native	
```
### GetEquippedWeaponPoisonCount
* Gets poison dose on equipped weapon
```papyrus
int Function GetEquippedWeaponPoisonCount(Actor akActor, bool abLeftHand) global native	
```
### GetHairColor
* Gets current hair color on actor. 
* Fails if hair headpart doesn't exist
```papyrus
ColorForm Function GetHairColor(Actor akActor) global native
```
### GetHeadPartTextureSet
```papyrus
TextureSet Function GetHeadPartTextureSet(Actor akActor, int aiType) global native
```
### GetLocalGravityActor
* Gets the actor's current gravity.
```papyrus
Float Function GetLocalGravityActor(Actor akActor) global native
```
### GetMount
* Get the mount that the actor is riding
```papyrus
Actor Function GetMount(Actor akActor) global native
```
### GetObjectUnderFeet
* Gets object under actor's feet (eg. table). 
* Does not work if the player is standing on the ground.
```papyrus
ObjectReference Function GetObjectUnderFeet(Actor akActor) global native
```
### GetOffersServices
* Returns true if the actor is offering services (ie. barter)
```papyrus
bool Function GetOffersServices(Actor akActor) global native
```
### GetRider
* Get the current rider of the mount
```papyrus
Actor Function GetRider(Actor akActor) global native
```
### GetRunningPackage
* Gets actual current package on actor, including internal packages used by the game (see [Package](Package))
```papyrus
Package Function GetRunningPackage(Actor akActor) global native
```
### GetSkinColor
```papyrus
ColorForm Function GetSkinColor(Actor akActor) global native
```
### GetTimeDead	
* How long the actor has been dead for
* Returns 0.0 if actor is alive
```papyrus
float Function GetTimeDead(Actor akActor) global native
```
### GetTimeOfDeath
* Returns time of death in game days passed
```papyrus
float Function GetTimeOfDeath(Actor akActor) global native
```
### GetVendorFaction
* Get vendor faction of actor
```papyrus
Faction Function GetVendorFaction(Actor akActor) global native
```
### HasActiveSpell
* HasSpell but checks if the spell is present on the actor (i.e active and not dispelled)
```papyrus
bool Function HasActiveSpell(Actor akActor, Spell akSpell) global native
```
### HasDeferredKill
* Returns whether the actor is in deferred kill mode
```papyrus	
bool Function HasDeferredKill(Actor akActor) global native
```
### HasMagicEffectWithArchetype
* Checks if activemagiceffect with given archetype is present on actor. See [Magic Effect](Magic-Effect)
```papyrus	
bool Function HasMagicEffectWithArchetype(Actor akActor, String asArchetype) global native
```
### HasSkin
* Returns if the actor is naked or has armor showing skin
```papyrus	
bool Function HasSkin(Actor akActor, Armor akArmorToCheck) global native
```
### IsActorInWater
* Returns whether the actor is in cell water or lava
```papyrus	
bool Function IsActorInWater(Actor akActor) global native
```
### IsActorUnderwater
```papyrus		
bool Function IsActorUnderwater(Actor akActor) global native
```
### IsLimbGone
| Limb | Value
| -------------  | ---------
None | -1
Torso | 0
Head | 1
* Returns whether limb is gone (i.e, the head)
```papyrus
bool Function IsLimbGone(Actor akActor, int aiLimb) global native
```
### IsQuadruped
* Is actor a quadruped?
```papyrus	
bool Function IsQuadruped(Actor akActor) global native
```
### IsSoulTrapped
* Returns whether target is soul trapped / capable of being soul trapped successfully (if using mods that bypass vanilla soul trap system).
```papyrus	
bool Function IsSoulTrapped(Actor akActor) global native
```

## Setters
		
```papyrus	
;Adds all equipped items to array
Form[] Function AddAllEquippedItemsToArray(Actor akActor) global native

;Adds perks to the actorbase, works on leveled actors/unique NPCs. Function serializes data to skse cosave, so perks are applied correctly on loading/reloading saves.
bool Function AddBasePerk(Actor akActor, Perk akPerk) global native

;Adds spells to actorbase, works on player/leveled actors/unique NPCs. Function serializes data to skse cosave, so spells are applied correctly on loading/reloading saves.
bool Function AddBaseSpell(Actor akActor, Spell akSpell) global native

;Blends existing skin color with specified color, using photoshop blend formulas, with alpha (opacity).
;If true, autoLuminance calculates skin tone relative luminance. The opacity value is then used as a multiplier on top of that, final value is clamped to 0-1
;If false, only opacity will be used. Recommend to use autoluminance because colors will not blend well for all skin tones using flat values. 
Function BlendColorWithSkinTone(Actor akActor, ColorForm akColor, int aiBlendMode, bool abAutoLuminance, float afOpacity) global native
	
;Decapitates living and dead actors. Living actors will not die when this is called!
Function DecapitateActor(Actor akActor) global native

;0 - EnableAI + toggling record hits flags so they don't go flying 300 feet when unfrozen.
;1 - Paralyzes actor and makes them ragdoll, even when dead.
Function FreezeActor(Actor akActor, int type, bool abFreeze) global native
	
;Quick and dirty hack to instantly kill the actor and set as dead.
Function KillNoWait(Actor akActor) global native

;DEPRECIATED
;Blends existing skin color with specified color. 
;True - intensity is manually calculated using percentage 0-1.0, False - automatically calculated using skin tone luminance 
Function MixColorWithSkinTone(Actor akActor, ColorForm akColor, bool abManualMode, float afPercentage) global native
	
;Batch added spell removal, filtered by optional mod name, and keyword array (matching any keyword or all of them)
Function RemoveAddedSpells(Actor akActor, String modName, Keyword[] keywords, bool abMatchAll) global native

;Removes perks from the actorbase
;Perk effects may not be removed from unique actors, more testing required.
;Function serializes data to skse cosave, so perks are applied correctly on loading/reloading saves.
bool Function RemoveBasePerk(Actor akActor, Perk akPerk) global native

;Removes spells from the actorbase, works on player/leveled actors/unique NPCs. Function serializes data to skse cosave, so spells are applied correctly on loading/reloading saves.
bool Function RemoveBaseSpell(Actor akActor, Spell akSpell) global native
	
;Replaces specified source textureset on worn armor with target textureset. Lasts for one single gaming session.
;If texture type is -1, the entire textureset is replaced, otherwise the texture map specified at [textureType] index is replaced (diffuse is 0, normal is 1...)
Function ReplaceArmorTextureSet(Actor akActor, Armor akArmor, TextureSet akSourceTXST, TextureSet akTargetTXST, int aiTextureType = -1) global native

;Replaces face textureset. Lasts one gaming session. Can be applied to non-unique actors.
;If texture type is -1, the entire textureset is replaced, otherwise the texture map specified at [textureType] index is replaced. Replacing the entire textureset may cause a visible neckseam.
Function ReplaceFaceTextureSet(Actor akActor, TextureSet akMaleTXST, TextureSet akFemaleTXST, int aiTextureType = -1) global native

;Replaces skin textureset for given slotmask (ie. body/hand). Lasts one gaming session. Has to be reapplied when re-equipping armor.
;If texture type is -1, the entire textureset is replaced, otherwise the texture map specified at [textureType] index is replaced.
Function ReplaceSkinTextureSet(Actor akActor, TextureSet akMaleTXST, TextureSet akFemaleTXST, int aiSlotMask, int aiTextureType = -1) global native

;Checks for NiExtraData nodes on actor - PO3_TINT/PO3_ALPHA/PO3_TXST/PO3_TOGGLE/PO3_SHADER
;Stops all effect shaders and
;PO3_TINT - resets tint, rebuilds facegen if actor is player
;PO3_ALPHA - resets skin alpha
;PO3_TXST - resets texturesets with texturepaths containing folderName
;PO3_TOGGLE - unhides all children of nodes that were written to the extraData
;PO3_SHADER - recreates the original shader type (as close as possible, projectedUV params are not restored)
bool Function ResetActor3D(Actor akActor, String asFolderName) global native

;0.0 disables refraction, 1.0 is max refraction
Function SetActorRefraction(Actor akActor, float afRefraction) global native

;Sets hair color on actor. Changes may persist throughout gaming session, even when reloading previous saves.
Function SetHairColor(Actor akActor, ColorForm akColor) global native

;Sets headpart's mesh alpha. Doesn't work for some hair types and heterochromic eyes
Function SetHeadPartAlpha(Actor akActor, int aiPartType, float afAlpha) global native

;Sets textureset belonging to headpart, if any. 
Function SetHeadPartTextureSet(Actor akActor, TextureSet headpartTXST, int aiType) global native	

;Sets velocity of the actor. May not take place immediately.
Function SetLinearVelocity(Actor akActor, float afX, float afY, float afZ) global native

;Sets local gravity of the actor. Negative values will cause them to fly. May not take place immediately.
Function SetLocalGravityActor(Actor akActor, float afValue, bool abDisableGravityOnGround) global native

;Sets alpha on face, base skin form and armor meshes with visible skin. Has to be re-applied when armor is un/re-equipped.
Function SetSkinAlpha(Actor akActor, float afAlpha) global native

;Sets skin color (face and body). Has to be re-applied when armor is un/re-equipped.
Function SetSkinColor(Actor akActor, ColorForm akColor) global native

;Sets the flag used by the game to determine soul trapped NPCs
Function SetSoulTrapped(Actor akActor, bool abTrapped) global native

;Toggles any hair wigs (geometry with hair shader) found on slots Hair/LongHair
Function ToggleHairWigs(Actor akActor, bool abDisable) global native

;Unequips all armor of type, optionally skipping biped slots.
Function UnequipAllOfType(Actor akActor, int afArmorType, int[] aiSlotsToSkip) global native
```