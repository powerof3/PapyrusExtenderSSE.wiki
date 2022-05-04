## Setters

```papyrus
;Converts string to hex value if valid
String Function IntToString(int aiValue, bool abHex) global native
	
;Converts string to int. Returns -1 for out of bound values.
int Function StringToInt(String asString) global native
```