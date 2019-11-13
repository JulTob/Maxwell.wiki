# 𝔰𝔦𝔰𝔱𝔢𝔪𝔞𝔰 𝔡𝔢 𝔠𝔬𝔬𝔯𝔡𝔢𝔫𝔞𝔡𝔞𝔰

Dependiendo de la geometría del problema se utilizará uno de los siguientes sistemas de coordenadas:


## ℭ𝔞𝔯𝔱𝔢𝔰𝔦𝔞𝔫𝔞𝔰 ⟀

### (𝓍, 𝓎, 𝓏)
```matlab
 x =
     ρ · cos(φ)
 y =
     ρ · sin(φ)
 z =
     r cos(θ)
```
## ℭ𝔦𝔩𝔦𝔫𝔡𝔯𝔦𝔠𝔞𝔰 
### (ρ, φ, z)
```matlab
 ρ = 
     |(x,y)|
     r sen(θ)
 φ =
     x∡y
```
## 𝔈𝔰𝔣𝔢𝔯𝔦𝔠𝔞𝔰 ⌮
(r, θ, φ)
```math
r = 
     |(x,y,z)|
φ =
     x∡y
θ =
     z⦬ρ

r : ℝ
θ : 0.. 2π
φ

```
***









### ⌖ Punto genérico   
```math
p⃗     

= x · x̂ + y · ŷ + z · ẑ
= r·r̂ + θ·θ̂ + φ·φ̂


```






### Diferencial de linea  

####   𝑑𝓁⃗  
```matlab
   = 𝑑x · x̂ + 𝑑y · ŷ + 𝑑z · ẑ = (𝑑x,𝑑y,𝑑z)⟀
   = (𝑑ρ, ρ·𝑑φ, 𝑑z)⌱
   = (𝑑r, r·𝑑θ, r·sin(θ)·𝑑φ )⌮
```
### Diferencial de volumen  
#### dv 
```matlab
   =  𝑑x𝑑y𝑑z
   =  ρ·𝑑ρ𝑑φ𝑑z
   =  r·r·sin(θ)·𝑑r𝑑θ𝑑φ
```

# Cambio de coordenadas
```matlab
(v𝓍, v𝓎, v𝓏) = ...
   [  cos(φ), -sen(φ), 0;...
      sen(φ),  cos(φ), 0;...
      0,       0,      1] * (vρ, vφ, vz);


(vρ, vφ, vz) = ...
   [  cos(φ), sen(φ), 0;...
     -sen(φ), cos(φ), 0;...
      0,      0,      1] * (v𝓍, v𝓎, v𝓏)


(vρ, vφ, vz) = ...
   [  sen(θ), cos(θ), 0;...
      0,      0,      1;...
      cos(θ),-sen(θ), 0] * (vr, vθ, vφ)


(vρ, vφ, vz) = ...
   [  sen(θ), 0,  cos(θ);...
      cos(θ), 0, -sen(θ);...
      0,      1,      0] * (vr, vθ, vφ)
```