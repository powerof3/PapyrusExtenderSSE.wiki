## Getters
### GenerateRandomFloat
* Calculates a random float between afMin and afMax, based on Mersenne Twister
```papyrus
float Function GenerateRandomFloat(float afMin, float afMax) global native
```
### GenerateRandomInt
* Calculates a random integer between afMin and afMax, based on Mersenne Twister	
```papyrus
int Function GenerateRandomInt(int afMin, int afMax) global native
```
### GetSystemTime
Index | Time  | Range |
| ----- | ------|-------|
0 | Year  | 1601 - 30827
1 | Month  | 1-12
2 | DayOfWeek | 1:Sunday - 7:Saturday
3 | Day | 1-31
4 | Hour | 0-23
5 | Minute | 0-59
6 | Second | 0-59
7 | Millisecond | 0-999
```papyrus	
int[] Function GetSystemTime() global native
```