Welcome to the PapyrusExtenderSSE wiki!

This contains documentation for each function added by Papyrus Extender.

## Usage

### Functions

```papyrus
Scriptname myScriptName extends ActiveMagicEffect  

import PO3_SKSEFunctions

Event OnEffectStart(Actor akCaster, Actor akTarget)

	if IsSoulTrapped(akTarget)
		Debug.Notification("Target is soul trapped!")
	endif

	if PO3_SKSEFunctions.IsActorUnderwater(akCaster)
		Debug.Notification("Caster is underwater!")
	endif
	
endEvent
```