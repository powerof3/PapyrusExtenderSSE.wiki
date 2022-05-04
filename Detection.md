## Getters

```papyrus
;Returns whether other NPCs can detect this actor. 
;0 -  can't be detected, 1 - normal, 2 -  will always be detected
Int Function CanActorBeDetected(Actor akActor) global native

;Returns whether this actor can detect other NPCs. 
;0 - can never detect, 1- normal, 2 - will always detect others
Int Function CanActorDetect(Actor akActor) global native

;Returns whether this actor is currently detected by other NPCs
Bool Function IsDetectedByAnyone(Actor akActor) global native
```

## Setters

```papyrus
;Force this actor to be detected by other NPCs (actor is always visible).
Function ForceActorDetection(Actor akActor) global native

;Force this actor to always detect their targets
Function ForceActorDetecting(Actor akActor) global native

;Prevent this actor from being detected by other NPCs (actor is hidden).
Function PreventActorDetection(Actor akActor) global native

;Prevent this actor from detecting other NPCs (actor is blind)
Function PreventActorDetecting(Actor akActor) global native

;Resets detection state
Function ResetActorDetection(Actor akActor) global native

;Resets detecting state
Function ResetActorDetecting(Actor akActor) global native
```