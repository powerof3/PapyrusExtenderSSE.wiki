## Getters

### GetCellNorthRotation
* Gets cell north rotation/worldspace north rotation for exterior cells. Rotation is in degrees.
```papyrus
float Function GetCellNorthRotation(Cell akCell) global native
```
###  GetLightingTemplate	
```papyrus
LightingTemplate Function GetLightingTemplate(Cell akCell) global native
```

## Setters
### SetLightingTemplate
```papyrus
Function SetLightingTemplate(Cell akCell, LightingTemplate akLightingTemplate) global native
```
### SetCellNorthRotation	
```papyrus
Function SetCellNorthRotation(Cell akCell, float afAngle) global native
```