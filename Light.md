## Light Types

<details>
  <summary>Click to expand!</summary>

| Type | Value
| - | - |
HemiShadow | 1
Omni | 2
OmniShadow | 3
Spot | 4
SpotShadow | 5
</details>

## Getters

```papyrus
;Gets light color.
ColorForm Function GetLightColor(Light akLight) global native
	
;Gets light fade range.
float Function GetLightFade(Light akLight) global native

;Gets base light FOV.
float Function GetLightFOV(Light akLight) global native

;Gets light radius
float Function GetLightRadius(Light akLight) global native

;Gets light color as RGB array [0-255].
int[] Function GetLightRGB(Light akLight) global native

;Gets depth bias, returns 1 if not set.
float Function GetLightShadowDepthBias(ObjectReference akLightObject) global native

;Get light type
int Function GetLightType(Light akLight) global native
```

## Setters

```papyrus
;Sets light color.
Function SetLightColor(Light akLight, ColorForm akColorform) global native
	
;Sets light fade range.
Function SetLightFade(Light akLight, float afRange) global native
	
;sets base light FOV.
Function SetLightFOV(Light akLight, float afFOV) global native

;Sets light radius (minimum light radius is 16) .
Function SetLightRadius(Light akLight, float afRadius) global native

;Sets light color using RGB array [0-255]. Array must contain 3 elements (r,g,b).
Function SetLightRGB(Light akLight, int[] aiRGB) global native

;sets depth bias on light reference. Creates new depth bias extradata on lights that don't have it set.
Function SetLightShadowDepthBias(ObjectReference akLightObject, float afDepthBias) global native

;Sets light type. Does not persist between game sessions.
Function SetLightType(Light akLight, int aiLightType) global native
```