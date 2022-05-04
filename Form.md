# Functions

## Getters
### EvaluateConditionList
* Evaluates condition lists for spells/potions/enchantments/mgefs and returns if they can be fullfilled
```papyrus
bool Function EvaluateConditionList(Form akForm, ObjectReference akActionRef, ObjectReference akTargetRef) global native
```
### ClearRecordFlag
* [List of Record Flags](https://en.uesp.net/wiki/Skyrim_Mod:Mod_File_Format#Records)
```papyrus
Function ClearRecordFlag(Form akForm, int aiFlag) global native
```
### GetConditionList
* Builds a list of conditions present on the form. Index is for spells/other forms that have lists with conditions
* Some conditions may be skipped (conditions that require non player references, overly complex conditions involving packages/aliases)
```papyrus
String[] Function GetConditionList(Form akForm, int aiIndex = 0) global native
```
### GetDescription
* Gets form description text, if any
```papyrus
String Function GetDescription(Form akForm) global native
```
### GetFormEditorID
* Get form editorID
* Requires [powerofthree's Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/51073)
```papyrus
String Function GetFormEditorID(Form akForm) global native
```
### IsFormInMod
* Returns whether the form is part of mod
```papyrus
bool Function IsFormInMod(Form akForm, String asModName) global native
```
### IsGeneratedForm
* Returns whether the form is temporary (ie. has a formID beginning with FF)
```papyrus
bool Function IsGeneratedForm(Form akForm) global native
```	
### IsRecordFlagSet
```papyrus
bool Function IsRecordFlagSet(Form akForm, int aiFlag) global native
```
### IsScriptAttachedToForm
* returns whether the form has script attached. If scriptName is empty, it will return if the form has any non-base scripts attached
```papyrus
bool Function IsScriptAttachedToForm(Form akForm, String asScriptName) global native
```

## Setters
### AddKeywordToForm
* Adds keyword to form. Fails if the form doesn't accept keywords.
```papyrus
Function AddKeywordToForm(Form akForm, Keyword akKeyword) global native
```
### MarkItemAsFavorite
* Favorites item (must be in inventory) or spell/shout
```papyrus
Function MarkItemAsFavorite(Form akForm) global native
```
### ReplaceKeywordOnForm
* Replaces given keyword with new one on form. Only lasts for a single gaming session. [ported from DienesTools].
```papyrus
Function ReplaceKeywordOnForm(Form akForm, Keyword akKeywordAdd, Keyword akKeywordRemove) global native
```
### RemoveKeywordOnForm
* Removes keyword from form.
```papyrus
bool Function RemoveKeywordOnForm(Form akForm, Keyword akKeyword) global native
```
### SetRecordFlag
* Set record flag
```papyrus
Function SetRecordFlag(Form akForm, int aiFlag) global native
```
### UnmarkItemAsFavorite
* Unfavorites item (must be in inventory) or spell/shout
```papyrus
Function UnmarkItemAsFavorite(Form akForm) global native
```

# Events

Called from `PO3_Events_Form` script. Script using these events must extend `Form`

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
* Can fire multiple times in exteriors, for each cell that is fully loaded.
```papyrus
Function RegisterForCellFullyLoaded(Form akForm) global native	
Function UnregisterForCellFullyLoaded(Form akForm) global native

Event OnCellFullyLoaded(Cell akCell)
EndEvent
```

### Critical Hit
```papyrus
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
Function RegisterForItemCrafted(Form akForm) global native	
Function UnregisterForItemCrafted(Form akForm) global native

Event OnItemCrafted(ObjectReference akBench, Location akLocation, Form akCreatedItem)
EndEvent
```

### Item Harvested
```papyrus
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
* Doesn't work with telekinesis and when the player grabs the same object in a row
```papyrus
Function RegisterForObjectGrab(Form akForm) global native	
Function UnregisterForObjectGrab(Form akForm) global native

Event OnObjectGrab(ObjectReference akObjectRef)
EndEvent

Event OnObjectRelease(ObjectReference akObjectRef)
EndEvent
```

### Object Loaded/Unloaded	
* Not all objects fire this event. It is somewhat inconsistent.
```papyrus	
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
* Player only event
```papyrus
Function RegisterForShoutAttack(Form akForm) global native	
Function UnregisterForShoutAttack(Form akForm) global native

Event OnPlayerShoutAttack(Shout akShout)
EndEvent
```

### Skill Increase
* 4.5.6 - Event had its params changed from String to Int as a workaround for only the first registered event recieving any events
* See [Actor Values](https://github.com/Ryan-rsm-McKenzie/CommonLibSSE/blob/master/include/RE/A/ActorValues.h) for list of skills
```papyrus
Function RegisterForSkillIncrease(Form akForm) global native	
Function UnregisterForSkillIncrease(Form akForm) global native

Event OnSkillIncrease(Int aiSkill)
EndEvent
```

### Soul Trap
* Event will fire after OnDying/OnDeath
```papyrus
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
* `Start` fires when actor is reanimated and `Stop` when the reanimate effect is dispelled
```papyrus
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
* Fires when the target has been resurrected via script or console command
```papyrus
Function RegisterForActorResurrected(Form akForm) global native	
Function UnregisterForActorResurrected(Form akForm) global native

Event OnActorResurrected(Actor akTarget, bool abResetInventory)
EndEvent
```