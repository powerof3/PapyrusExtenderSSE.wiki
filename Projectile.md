## Projectile Types

<details>
  <summary>Click to expand!</summary>

| Projectile | Type
| - | - |
| Missile | 1
| Lobber | 2
| Beam | 3
| Flame | 4
| Cone | 5
| Barrier | 6
| Arrow | 7
</details>

## Getters

```papyrus
;Gets projectile gravity (usually 0.0 for non arrow projectiles).
float Function GetProjectileGravity(Projectile akProjectile) global native

;Gets projectile impact force. 
float Function GetProjectileImpactForce(Projectile akProjectile) global native

;Gets projectile range.
float Function GetProjectileRange(Projectile akProjectile) global native

;Gets projectile speed.
float Function GetProjectileSpeed(Projectile akProjectile) global native

;Get projectile type. 0 if projectile is None.
int Function GetProjectileType(Projectile akProjectile) global native
```

## Setters

```papyrus
;Sets projectile gravity. 
Function SetProjectileGravity(Projectile akProjectile, float afGravity) global native

;Sets projectile impact force. 
Function SetProjectileImpactForce(Projectile akProjectile, float afImpactForce) global native

;Sets projectile range.
Function SetProjectileRange(Projectile akProjectile, float afRange) global native

;Sets projectile speed. 
Function SetProjectileSpeed(Projectile akProjectile, float afSpeed) global native
```