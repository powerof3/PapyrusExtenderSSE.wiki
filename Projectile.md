## Getters
### GetProjectileGravity
* Usually 0.0 for non arrow projectiles.
```papyrus
float Function GetProjectileGravity(Projectile akProjectile) global native
```
### GetProjectileImpactForce
```papyrus
float Function GetProjectileImpactForce(Projectile akProjectile) global native
```
### GetProjectileRange
```papyrus
float Function GetProjectileRange(Projectile akProjectile) global native
```
###  GetProjectileSpeed
```papyrus
float Function GetProjectileSpeed(Projectile akProjectile) global native
```

### GetProjectileType
| Projectile | Type
| - | - |
| None | 0
| Missile | 1
| Lobber | 2
| Beam | 3
| Flame | 4
| Cone | 5
| Barrier | 6
| Arrow | 7
```papyrus
int Function GetProjectileType(Projectile akProjectile) global native
```

## Setters
### SetProjectileGravity
```papyrus
Function SetProjectileGravity(Projectile akProjectile, float afGravity) global native
```
### SetProjectileImpactForce
```papyrus 
Function SetProjectileImpactForce(Projectile akProjectile, float afImpactForce) global native
```
### SetProjectileRange
```papyrus
Function SetProjectileRange(Projectile akProjectile, float afRange) global native
```
### SetProjectileSpeed
```papyrus 
Function SetProjectileSpeed(Projectile akProjectile, float afSpeed) global native
```