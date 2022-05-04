# Functions

[List of Record Flags](https://en.uesp.net/wiki/Skyrim_Mod:Mod_File_Format#Records)

## Getters

```papyrus
;evaluates condition lists for spells/potions/enchantments/mgefs and returns if they can be fullfilled
bool Function EvaluateConditionList(Form akForm, ObjectReference akActionRef, ObjectReference akTargetRef) global native

;Clear record flag
Function ClearRecordFlag(Form akForm, int aiFlag) global native

;Builds a list of conditions present on the form. Index is for spells/other forms that have lists with conditions
;Some conditions may be skipped (conditions that require non player references, overly complex conditions involving packages/aliases)
String[] Function GetConditionList(Form akForm, int aiIndex = 0) global native

;Gets form description text, if any
String Function GetDescription(Form akForm) global native

;Get form editorID
String Function GetFormEditorID(Form akForm) global native

;Returns whether the form is part of the mod
bool Function IsFormInMod(Form akForm, String asModName) global native

;Returns whether the form is temporary (ie. has a formID beginning with FF)
bool Function IsGeneratedForm(Form akForm) global native	

;Is record flag set?
bool Function IsRecordFlagSet(Form akForm, int aiFlag) global native

;returns whether the form has script attached. If scriptName is empty, it will return if the form has any non-base scripts attached
bool Function IsScriptAttachedToForm(Form akForm, String asScriptName) global native
```

## Setters

```papyrus
;Adds keyword to form. Fails if the form doesn't accept keywords.
Function AddKeywordToForm(Form akForm, Keyword akKeyword) global native

;Favorites item (must be in inventory) or spell/shout
Function MarkItemAsFavorite(Form akForm) global native

;Replaces given keyword with new one on form. Only lasts for a single gaming session. [ported from DienesTools].
Function ReplaceKeywordOnForm(Form akForm, Keyword akKeywordAdd, Keyword akKeywordRemove) global native

;Removes keyword, if present, from form.
bool Function RemoveKeywordOnForm(Form akForm, Keyword akKeyword) global native

;Set record flag
Function SetRecordFlag(Form akForm, int aiFlag) global native

;Unfavorites item (must be in inventory) or spell/shout
Function UnmarkItemAsFavorite(Form akForm) global native
```

# Events

Called from `PO3_Events_Form` script

### Actor Kill
```papyrus
Function RegisterForActorKilled(Form akForm) global native	
Function UnregisterForActorKilled(Form akForm) global native

Event OnActorKilled(Actor akVictim, Actor akKiller)
EndEvent
```

### Books Read
```papyrus
Function RegisterForBookRead(Form akForm) global native	
Function UnregisterForBookRead(Form akForm) global native

Event OnBookRead(Book akBook)
EndEvent
```

### Cell Fully Loaded
```papyrus
;Can fire multiple times in exteriors, for each cell that is fully loaded.

Function RegisterForCellFullyLoaded(Form akForm) global native	
Function UnregisterForCellFullyLoaded(Form akForm) global native

Event OnCellFullyLoaded(Cell akCell)
EndEvent
```

### Critical Hit
```papyrus
;Player only event?

Function RegisterForCriticalHit(Form akForm) global native	
Function UnregisterForCriticalHit(Form akForm) global native

Event OnCriticalHit(Actor akAggressor, Weapon akWeapon, bool abSneakHit)
EndEvent
```
### Disarmed
```papyrus
Function RegisterForDisarmed(Form akForm) global native	
Function UnregisterForDisarmed(Form akForm) global native

Event OnDisarmed(Actor akSource, Weapon akTarget)
EndEvent
```
### Dragon Soul Absorb
```papyrus
Function RegisterForDragonSoulGained(Form akForm) global native	
Function UnregisterForDragonSoulGained(Form akForm) global native

Event OnDragonSoulGained(float afSouls)
EndEvent
```

### Item Crafted
```papyrus
;Player only event

Function RegisterForItemCrafted(Form akForm) global native	
Function UnregisterForItemCrafted(Form akForm) global native

Event OnItemCrafted(ObjectReference akBench, Location akLocation, Form akCreatedItem)
EndEvent
```

### Item Harvested
```papyrus
;Player only event

Function RegisterForItemHarvested(Form akForm) global native	
Function UnregisterForItemHarvested(Form akForm) global native

Event OnItemHarvested(Form akProduce)
EndEvent
```

### Level Increase
```papyrus
Function RegisterForLevelIncrease(Form akForm) global native	
Function UnregisterForLevelIncrease(Form akForm) global native

Event OnLevelIncrease(int aiLevel)
EndEvent
```

### Location Discovery
```papyrus
Function RegisterForLocationDiscovery(Form akForm) global native	
Function UnregisterForLocationDiscovery(Form akForm) global native

Event OnLocationDiscovery(String asRegionName, String asWorldspaceName)
EndEvent
```

### Object Grab/Release	
```papyrus
;Doesn't work with telekinesis and when the player grabs the same object in a row

Function RegisterForObjectGrab(Form akForm) global native	
Function UnregisterForObjectGrab(Form akForm) global native

Event OnObjectGrab(ObjectReference akObjectRef)
EndEvent

Event OnObjectRelease(ObjectReference akObjectRef)
EndEvent
```

### Object Loaded/Unloaded	
```papyrus	
;Not all objects fire this event. It is somewhat inconsistent.

Function RegisterForObjectLoaded(Form akForm, int formType) global native	
Function UnregisterForObjectLoaded(Form akForm, int formType) global native
Function UnregisterForAllObjectsLoaded(Form akForm) global native
	
Event OnObjectLoaded(ObjectReference akRef, int aiFormType)
EndEvent

Event OnObjectUnloaded(ObjectReference akRef, int aiFormType)
EndEvent
```

### Quest Start/Stop
```papyrus
Function RegisterForQuest(Form akForm, Quest akQuest) global native	
Function UnregisterForQuest(Form akForm, Quest akQuest) global native
Function UnregisterForAllQuests(Form akForm) global native

Event OnQuestStart(Quest akQuest)
EndEvent

Event OnQuestStop(Quest akQuest)
EndEvent
```

### Quest Stage Change
```papyrus
Function RegisterForQuestStage(Form akForm, Quest akQuest) global native	
Function UnregisterForQuestStage(Form akForm, Quest akQuest) global native
Function UnregisterForAllQuestStages(Form akForm) global native

Event OnQuestStageChange(Quest akQuest, Int aiNewStage)
EndEvent
```

### Shout Attack
```papyrus
;Player only event

Function RegisterForShoutAttack(Form akForm) global native	
Function UnregisterForShoutAttack(Form akForm) global native

Event OnPlayerShoutAttack(Shout akShout)
EndEvent
```

### Skill Increase
4.5.6 - Event had its params changed from String to Int as a workaround for only the first registered event recieving any events
See [Actor Values](https://github.com/Ryan-rsm-McKenzie/CommonLibSSE/blob/master/include/RE/A/ActorValues.h) for list of skills
```papyrus
Function RegisterForSkillIncrease(Form akForm) global native	
Function UnregisterForSkillIncrease(Form akForm) global native

Event OnSkillIncrease(Int aiSkill)
EndEvent
```

### Soul Trap
```papyrus
;Event will fire after OnDying/OnDeath

Function RegisterForSoulTrapped(Form akForm) global native	
Function UnregisterForSoulTrapped(Form akForm) global native
	
Event OnSoulTrapped(Actor akVictim, Actor akKiller)
EndEvent
```

### Spell Learned
```papyrus
Function RegisterForSpellLearned(Form akForm) global native	
Function UnregisterForSpellLearned(Form akForm) global native
	
Event OnSpellLearned(Spell akSpell)
EndEvent
```

### Weather Change
```papyrus
Function RegisterForWeatherChange(Form akForm) global native	
Function UnregisterForWeatherChange(Form akForm) global native
	
Event OnWeatherChange(Weather akOldWeather, Weather akNewWeather)
EndEvent
```

## Depreciated

### Actor Reanimate
```papyrus
;start fires when actor is reanimated and stop when the reanimate effect is dispelled

Function RegisterForActorReanimateStart(Form akForm) global native	
Function UnregisterForActorReanimateStart(Form akForm) global native

Function RegisterForActorReanimateStop(Form akForm) global native	
Function UnregisterForActorReanimateStop(Form akForm) global native

Event OnActorReanimateStart(Actor akTarget, Actor akCaster)
EndEvent

Event OnActorReanimateStop(Actor akTarget, Actor akCaster)
EndEvent
```		

### Actor Resurrect 
```papyrus
;fires when the target has been resurrected via script or console command

Function RegisterForActorResurrected(Form akForm) global native	
Function UnregisterForActorResurrected(Form akForm) global native

Event OnActorResurrected(Actor akTarget, bool abResetInventory)
EndEvent
```