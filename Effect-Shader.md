## Getters
### GetAddonModels
```papyrus
Debris Function GetAddonModels(EffectShader akEffectShader) global native
```
### GetEffectShaderTotalCount
* Returns the total number of effect shaders present/present and active (on objects) within the loaded area. 
```papyrus
int Function GetEffectShaderTotalCount(EffectShader akEffectShader, bool abActive) global native
```
### IsEffectShaderFlagSet
<details>
  <summary>Flags</summary>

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

```papyrus
bool Function IsEffectShaderFlagSet(EffectShader akEffectShader, int aiFlag) global native
```
### GetMembraneFillTexture
```papyrus
String Function GetMembraneFillTexture(EffectShader akEffectShader) global native
```
### GetMembraneHolesTexture
```papyrus
String Function GetMembraneHolesTexture(EffectShader akEffectShader) global native
```
### GetMembranePaletteTexture
```papyrus
String Function GetMembranePaletteTexture(EffectShader akEffectShader) global native
```
### GetParticleFullCount
```papyrus
float Function GetParticleFullCount(EffectShader akEffectShader) global native
```
### GetParticlePaletteTexture
```papyrus
String Function GetParticlePaletteTexture(EffectShader akEffectShader) global native
```
### GetParticleShaderTexture
```papyrus
String Function GetParticleShaderTexture(EffectShader akEffectShader) global native
```
### GetParticlePersistentCount
```papyrus
float Function GetParticlePersistentCount(EffectShader akEffectShader) global native
```

## Setters
### ClearEffectShaderFlag
```papyrus
Function ClearEffectShaderFlag(EffectShader akEffectShader, int aiFlag) global native
```
### SetAddonModel
```papyrus
Function SetAddonModels(EffectShader akEffectShader, Debris akDebris) global native
```
### SetEffectShaderFlag
```papyrus
Function SetEffectShaderFlag(EffectShader akEffectShader, int aiFlag) global native
```
### SetMembraneColorKeyData
```papyrus
Function SetMembraneColorKeyData(EffectShader akEffectShader, int aiColorKey, int[] aiRGB, float afAlpha, float afTime) global native
```
### SetMembraneFillTexture
```papyrus
Function SetMembraneFillTexture(EffectShader akEffectShader, String asTextureName) global native
```
### SetMembraneHolesTexture
```papyrus
Function SetMembraneHolesTexture(EffectShader akEffectShader, String asTextureName) global native
```
### SetMembranePaletteTexture
```papyrus
Function SetMembranePaletteTexture(EffectShader akEffectShader, String asTextureName) global native
```
### SetParticleColorKeyData
```papyrus
Function SetParticleColorKeyData(EffectShader akEffectShader, int aiColorKey, int[] aiRGB, float afAlpha, float afTime) global native
```
### SetParticleFullCount
```papyrus
Function SetParticleFullCount(EffectShader akEffectShader, float afParticleCount) global native
```
### SetParticlePaletteTexture
```papyrus
Function SetParticlePaletteTexture(EffectShader akEffectShader, String asTextureName) global native
```
### SetParticlePersistentCount
```papyrus
Function SetParticlePersistentCount(EffectShader akEffectShader, float afParticleCount) global native
```
### SetParticleShaderTexture
```papyrus
Function SetParticleShaderTexture(EffectShader akEffectShader, String asTextureName) global native
```