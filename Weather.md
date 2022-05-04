## Weather Types

| Projectile | Type
| - | - |
Pleasant | 0
Cloudy | 1
Rainy | 2
Snow | 3

## Getters

```papyrus
;Gets wind speed as shown as in CK conditions (0.0-1.0).
float Function GetWindSpeedAsFloat(Weather akWeather) global native
	
;Gets wind speed as shown in the weather form (0-255).
int Function GetWindSpeedAsInt(Weather akWeather) global native

;Gets weather/current weather type if akWeather is None
int Function GetWeatherType(Weather akWeather = None) global native 
```