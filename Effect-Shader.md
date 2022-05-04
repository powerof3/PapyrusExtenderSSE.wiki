## Effect Shader Flags
<details>
  <summary>Click to expand!</summary>

| Flag | Value |
| --- | --- |
kNoMembraneShader | 0x00000001
kMembraneGreyscaleColor | 0x00000002
kMembraneGreyscaleAlpha | 0x00000004
kNoParticleShader | 0x00000008
kEdgeEffectInverse | 0x00000010
kAffectSkinOnly | 0x00000020
kIgnoreAlpha | 0x00000040
kProjectUV | 0x00000080
kIgnoreBaseGeometryAlpha | 0x00000100
kLighting | 0x00000200
kNoWeapons | 0x00000400
kParticleAnimated | 0x00008000
kParticleGreyscaleColor | 0x00010000
kParticleGreyscaleAlpha | 0x00020000
kUseBloodGeometry | 0x01000000
</details>

## Getters

```papyrus
;Gets addon models
Debris Function GetAddonModels(EffectShader akEffectShader) global native

;Returns the total number of effect shaders present/present and active (on objects) within the loaded area. 
int Function GetEffectShaderTotalCount(EffectShader akEffectShader, bool abActive) global native

;Is effect shader flag set?
bool Function IsEffectShaderFlagSet(EffectShader akEffectShader, int aiFlag) global native

;Get fill texture
String Function GetMembraneFillTexture(EffectShader akEffectShader) global native

;Get holes texture
String Function GetMembraneHolesTexture(EffectShader akEffectShader) global native

;Get membrane palette texture
String Function GetMembranePaletteTexture(EffectShader akEffectShader) global native

;Gets full particle count.
float Function GetParticleFullCount(EffectShader akEffectShader) global native

;Get particle palette texture
String Function GetParticlePaletteTexture(EffectShader akEffectShader) global native

;Get particle shader texture
String Function GetParticleShaderTexture(EffectShader akEffectShader) global native

;Gets persistent count.
float Function GetParticlePersistentCount(EffectShader akEffectShader) global native
```

## Setters

```papyrus
;Clears effect shader flag.
Function ClearEffectShaderFlag(EffectShader akEffectShader, int aiFlag) global native

;Gets addon models
Function SetAddonModels(EffectShader akEffectShader, Debris akDebris) global native

;Set effect shader flag.
Function SetEffectShaderFlag(EffectShader akEffectShader, int aiFlag) global native

;Set membrane color key
Function SetMembraneColorKeyData(EffectShader akEffectShader, int aiColorKey, int[] aiRGB, float afAlpha, float afTime) global native

;Set membrane fill texture
Function SetMembraneFillTexture(EffectShader akEffectShader, String asTextureName) global native

;Set membrane holes texture
Function SetMembraneHolesTexture(EffectShader akEffectShader, String asTextureName) global native

;Set membrane palette texture
Function SetMembranePaletteTexture(EffectShader akEffectShader, String asTextureName) global native

;Set particle color key
Function SetParticleColorKeyData(EffectShader akEffectShader, int aiColorKey, int[] aiRGB, float afAlpha, float afTime) global native

;Sets full particle count.
Function SetParticleFullCount(EffectShader akEffectShader, float afParticleCount) global native

;Set particle shader texture
Function SetParticlePaletteTexture(EffectShader akEffectShader, String asTextureName) global native

;Sets persistent particle count.
Function SetParticlePersistentCount(EffectShader akEffectShader, float afParticleCount) global native

;Set particle shader texture
Function SetParticleShaderTexture(EffectShader akEffectShader, String asTextureName) global native
```