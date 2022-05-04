## System Time

| Time  | Range |
| ------|-------|
| Year  | 1601 - 30827
| Month  | 1-12
| DayOfWeek | 1:Sunday - 7:Saturday
| Day | 1-31
| Hour | 0-23
| Minute | 0-59
| Second | 0-59
| Millisecond | 0-999

## Getters

```papyrus
;Calculates a random float between afMin and afMax, based on Mersenne Twister
float Function GenerateRandomFloat(float afMin, float afMax) global native
	
;Calculates a random integer between afMin and afMax, based on Mersenne Twister
int Function GenerateRandomInt(int afMin, int afMax) global native

;Get system time as array	
int[] Function GetSystemTime() global native
```