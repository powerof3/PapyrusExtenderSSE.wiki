## Hazard Flags

<details>
  <summary>Click to expand!</summary>

| Flag | Value
| - | - |
None | 0
PCOnly | 0x00000001
InheritDuration | 0x00000002
AlignToNormal | 0x00000004 
InheritRadius | 0x00000008
DropToGround | 0x00000010
</details>

## Getters

```papyrus
;Gets hazard art path, eg. "Effects/MyHazardArt.nif"
String Function GetHazardArt(Hazard akHazard) global native

;Gets associated IMOD
ImageSpaceModifier Function GetHazardIMOD(Hazard akHazard) global native

;Gets IMOD radius
float Function GetHazardIMODRadius(Hazard akHazard) global native

;Gets impact data set 
ImpactDataSet Function GetHazardIPDS(Hazard akHazard) global native

;Gets hazard lifetime
float Function GetHazardLifetime(Hazard akHazard) global native

;Gets hazard light
Light Function GetHazardLight(Hazard akHazard) global native

;Gets hazard limit
int Function GetHazardLimit(Hazard akHazard) global native

;Gets hazard radius
float Function GetHazardRadius(Hazard akHazard) global native

;Gets hazard sound
SoundDescriptor Function GetHazardSound(Hazard akHazard) global native

;Gets hazard spell
Spell Function GetHazardSpell(Hazard akHazard) global native

;Gets target interval (duration between casts)
float Function GetHazardTargetInterval(Hazard akHazard) global native

;Is hazard flag set?
bool Function IsHazardFlagSet(Hazard akHazard, int aiFlag) global native
```

## Setters

```papyrus
;Clears hazard flag
Function ClearHazardFlag(Hazard akHazard, int aiFlag) global native

;Sets hazard art path. Does not work on active hazards
Function SetHazardArt(Hazard akHazard, String asPath) global native

;Set flag
Function SetHazardFlag(Hazard akHazard, int aiFlag) global native

;Sets IMOD
Function SetHazardIMOD(Hazard akHazard, ImageSpaceModifier akIMOD) global native

;Sets IMOD radius
Function SetHazardIMODRadius(Hazard akHazard, float afRadius) global native

;Sets impact data set
Function SetHazardIPDS(Hazard akHazard, ImpactDataSet akIPDS) global native

;Sets hazard lifetime
Function SetHazardLifetime(Hazard akHazard, float afLifetime) global native

;Sets hazard light
Function SetHazardLight(Hazard akHazard, Light akLight) global native

;Sets hazard limit
Function SetHazardLimit(Hazard akHazard, int aiLimit) global native

;Sets hazard radius
Function SetHazardRadius(Hazard akHazard, float afRadius) global native

;Sets hazard sound
Function SetHazardSound(Hazard akHazard, SoundDescriptor akSound) global native

;Sets hazard spell
Function SetHazardSpell(Hazard akHazard, Spell akspell) global native

;Sets hazard interval
Function SetHazardTargetInterval(Hazard akHazard, float afInterval) global native
```