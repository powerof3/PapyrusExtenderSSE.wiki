## Getters

```papyrus
;Gets cell north rotation/worldspace north rotation for exterior cells. Rotation is in degrees.
float Function GetCellNorthRotation(Cell akCell) global native
	
;Gets cell lighting template
LightingTemplate Function GetLightingTemplate(Cell akCell) global native
```

## Setters

```papyrus
;Sets cell lighting template
Function SetLightingTemplate(Cell akCell, LightingTemplate akLightingTemplate) global native
	
;Sets cell north rotation.
Function SetCellNorthRotation(Cell akCell, float afAngle) global native
```