# Sistemas de coordenadas

Dependiendo de la geometría del problema se utilizará uno de los siguientes sistemas de coordenadas:


## Cartesianas ⟀

### (x, y, z)
```matlab
 x =
     ρ · cos(φ)
 y =
     ρ · sin(φ)
 z =
     r cos(θ)
```
## Cilíndricas ⌱
### (ρ, φ, z)
```matlab
 ρ = 
     |(x,y)|
     r sen(θ)
 φ =
     x∡y
```
## Esféricas ⌮
(r, θ, φ)
```matlab
r = 
     |(x,y,z)|
φ =
     x∡y
θ =
     z⦬ρ

```
***

### ⌖ Punto genérico   

####   p⃗  
####   = x · x̂ + y · ŷ + z · ẑ


### Diferencial de linea  

####   𝑑𝓁⃗  
```matlab
   = 𝑑x · x̂ + 𝑑y · ŷ + 𝑑z · ẑ = (𝑑x,𝑑y,𝑑z)
   = (𝑑ρ, ρ·𝑑φ, 𝑑z)
   = (𝑑r, r·𝑑θ, r·sin(θ)·𝑑φ)
```
### Diferencial de volumen  
#### dv 
```matlab
   =  𝑑x𝑑y𝑑z
   =  ρ·𝑑ρ𝑑φ𝑑z
   =  r·r·sin(θ)·𝑑r𝑑θ𝑑φ
```