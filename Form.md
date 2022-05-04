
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