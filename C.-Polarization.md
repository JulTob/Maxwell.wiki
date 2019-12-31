# Polarización
Teniendo un campo del tipo *onda plana*:
``` Matlab
E'(r',t) = 
  E_01 cos( ωt - k'·r' + φ_1) ê1
  +
  E_02 cos( ωt - k'·r' + φ_2) ê2
```
Definimos:
```Ada
p := E_02/E_01
ΔΦ = φ_2 - φ_1
```
Las situaciones que se nos presentan son:
- **Polarización lineal**   
   * p  = 0  V  ∞   V
   * ΔΦ = 0  V  ±π

- **Polarización circular**   
   * p  = 1  &
   * ΔΦ = ±π/2

- **Polarización eliptica**   
   * otros

ΔΦ >0 : Negativa, a izquierdas, sentido horario, dextrogiro    
ΔΦ <0 : Positiva, a derechas, sentido antihorario, levogiro

Si el desfase es positivo la polarización es a izquierdas, mientras que si el desfase es positivo la polarización es a derechas.

Si trabajamos en fasores, nos tenemos que fijar en la amplitud compleja, es decir:
```
Ec = C( ê_1 + p· e(jΔΦ) ê_2
C = E_01 e(jΦ1)

Hc = (C/η) ê_2 - p e(jΔΦ) ê_1
```


## Ondas transversales
Oscilaziones en la dirección perpendicular a la dirección de propagación.
```math
1. uE = uy
2. uH = uz  
  :=>   Ondas EM uk = ux 
```

### 2 Ondas transversales
```math
1. uE1 = uy
2. uE2 = ux
:=> z = k
E1' + E2' = ux * E1 cos(wt-kz)  + uy * E2 cos(wt-kz)
```
#### Polarizacion lineal
En fase o contrafase:
```math
phi = 0º, 180º
    = n·π

uy
|    /
|  / a
|/_______ux

tg a = Ex(z=0,t) / Ey(z=0,t)
```
Polarización elíptica circular
```Math
      uy
      ̣_|_
   /   |   \  
__|____|_-__|____ux
  |    |    |   
   \___|___/ a
       |


p
```

# Forma fasorial
La amplitud compleja:
```Ada
Ec = C( ê1 + p e(j Δφ) ê2
   C = E01·e(j·φ1)
```


