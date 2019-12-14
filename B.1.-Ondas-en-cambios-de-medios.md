# Incidencia Normal Sobre conductores perfectos.
 El campo E'_incidente:
```
Ei(r) =   E_0i uy' e(-jkz)
Hi(r) = - E_0i ux' e(-jkz) / η
```
Al chocar con un conductor tenemos una onda reflejada que se propaga en la dirección opuesta a la onda incidente que tendrá la forma
```
Er(r) = - E_0i uy' e( jkz)
Hr(r) = - E_0i ux' e( jkz) / η
```
- Conserva la polarización.

#  Sobre medios dieléctricos
Incidente:
```
Ei(r) =   E_0i uy' e(-j k1 z)
Hi(r) = - E_0i ux' e(-j k1 z) / η1
η1 = √ μ1/ε1
k1 =  ω √ μ1*ε1
```
Reflexed and transmited
```
Er(r) =   E_0r uy' e( j k1 z)
Hr(r) = - E_0r ux' e( j k1 z) / η1

E_0r = ρ E_0i

Et(r) =   E_0t uy' e(-j k2 z)
Ht(r) = - E_0t ux' e(-j k2 z) / η2
η2 = √ μ2/ε2
k2 =  ω √ μ2*ε2
E_0t = τ E_0i

ρ  =  (η2 - η1)/( η2 + η1 )
τ  =  2  η2 /( η2 + η1 )
1 + ρ = τ  
1 - ρ = τ  η1/η2
```
En medios no magnéticos (μ = 1)
```Ada
n = √ εr
η = η0/n
ρ  =  (n1 - n2)/( n1 + n2 )
τ  =  2  n1 /( n1 + n2 )
-- Reflectividad
R = |ρ|²
--  Transmitividad
T = |τ|² η1/η2

R + T = 1
0 <= R
T <= 1
```


# Incidencia Oblicua 
## Sobre conductores perfectas
```
ki' = k( uy'·sin(θi) + ux'·cos(θi) )
    = k[ cos θi ; sin  θi ]

kr' = k( uy'·sin(θr) - ux'·cos(θr) )
    = k[ -cos θr ; sin  θr ]
θi = θr
```

## Sobre dieléctricos 
```
E'i(r) = E0i' ·e(-j k1( y·sinθi + z·cosθi )
E'r(r) = E0r' ·e(-j k1( y·sinθr - z·cosθr )
E't(r) = E0t' ·e(-j k2( y·sinθt + z·cosθt )

k1·sin(θi) = k2·sin(θt)
n1·sin(θi) = n2·sin(θt) 
θi = θr
```
