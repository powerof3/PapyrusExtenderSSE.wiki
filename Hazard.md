## Getters
### GetHazardArt
* Gets hazard art path, eg. "Effects/MyHazardArt.nif"
```papyrus
String Function GetHazardArt(Hazard akHazard) global native
```
### GetHazardIMOD
* Get Hazard imagespace modifier
```papyrus
ImageSpaceModifier Function GetHazardIMOD(Hazard akHazard) global native
```
### GetHazardIMODRadius
```papyrus
float Function GetHazardIMODRadius(Hazard akHazard) global native
```
### GetHazardIPDS
* Get hazard impact data set
```papyrus 
ImpactDataSet Function GetHazardIPDS(Hazard akHazard) global native
```
### GetHazardLifetime
```papyrus
float Function GetHazardLifetime(Hazard akHazard) global native
```
### GetHazardLight
```papyrus
Light Function GetHazardLight(Hazard akHazard) global native
```
### GetHazardLimit
```papyrus
int Function GetHazardLimit(Hazard akHazard) global native
```
### GetHazardRadius
```papyrus
float Function GetHazardRadius(Hazard akHazard) global native
```
### GetHazardSound
```papyrus
SoundDescriptor Function GetHazardSound(Hazard akHazard) global native
```
### GetHazardSpell
```papyrus
Spell Function GetHazardSpell(Hazard akHazard) global native
```
### GetHazardTargetInterval
* Gets target interval (duration between casts)
```papyrus
float Function GetHazardTargetInterval(Hazard akHazard) global native
```
### IsHazardFlagSet
| Flag | Value
| - | - |
None | 0
PCOnly | 0x00000001
InheritDuration | 0x00000002
AlignToNormal | 0x00000004 
InheritRadius | 0x00000008
DropToGround | 0x00000010
```papyrus
bool Function IsHazardFlagSet(Hazard akHazard, int aiFlag) global native
```

## Setters
### ClearHazardFlag
```papyrus
Function ClearHazardFlag(Hazard akHazard, int aiFlag) global native
```
### SetHazardArt
* Sets hazard art path. Does not work on active hazards
```papyrus
Function SetHazardArt(Hazard akHazard, String asPath) global native
```
### SetHazardFlag
```papyrus
Function SetHazardFlag(Hazard akHazard, int aiFlag) global native
```
### SetHazardIMOD
```papyrus
Function SetHazardIMOD(Hazard akHazard, ImageSpaceModifier akIMOD) global native
```
### SetHazardIMODRadius
```papyrus
Function SetHazardIMODRadius(Hazard akHazard, float afRadius) global native
```
### SetHazardIPDS
```papyrus
Function SetHazardIPDS(Hazard akHazard, ImpactDataSet akIPDS) global native
```
### SetHazardLifetime
```papyrus
Function SetHazardLifetime(Hazard akHazard, float afLifetime) global native
```
### SetHazardLight
```papyrus
Function SetHazardLight(Hazard akHazard, Light akLight) global native
```
### SetHazardLimit
```papyrus
Function SetHazardLimit(Hazard akHazard, int aiLimit) global native
```
### SetHazardRadius
```papyrus
Function SetHazardRadius(Hazard akHazard, float afRadius) global native
```
### SetHazardSound
```papyrus
Function SetHazardSound(Hazard akHazard, SoundDescriptor akSound) global native
```
### SetHazardSpell
```papyrus
Function SetHazardSpell(Hazard akHazard, Spell akspell) global native
```
### SetHazardTargetInterval
```papyrus
Function SetHazardTargetInterval(Hazard akHazard, float afInterval) global native
```