# 𝔰𝔦𝔰𝔱𝔢𝔪𝔞𝔰 𝔡𝔢 𝔠𝔬𝔬𝔯𝔡𝔢𝔫𝔞𝔡𝔞𝔰

Dependiendo de la geometría del problema se utilizará uno de los siguientes sistemas de coordenadas:












## ℭ𝔞𝔯𝔱𝔢𝔰𝔦𝔞𝔫𝔞𝔰 ⟀
```math
 (𝓍, 𝓎, 𝓏)

 𝐱 =      ρ·cosφ
 𝐲 =      ρ·sinφ
 𝐳 =      𝑟·cosθ
```









## ℭ𝔦𝔩𝔦𝔫𝔡𝔯𝔦𝔠𝔞𝔰 
```math
 (ρ, φ, 𝑧)

 ρ =      |(𝐱,𝐲)| = √(𝐱²+𝐲²)
          𝑟·senθ
 φ =      𝐱 ∡ 𝐲 = arctg(𝐲/𝐱)
 𝑧 =      𝐳

ρ : ℝ
φ : 0.. τ : mod 2π
𝑧 : ℝ
 
x⦝y
 ρ⦨φ
```










## 𝔈𝔰𝔣𝔢𝔯𝔦𝔠𝔞𝔰 ⌮
```math

(𝑟, θ, φ)

𝑟 =      |(𝐱,𝐲,𝐳)| = √(𝐱²+𝐲²+𝐳²) = √(ρ²+𝑧²)
φ =      𝐱 ∡ 𝐲 = arctg(𝐲/𝐱)
θ =      𝐳 ∡ ρ = arcos(𝑧/𝑟)

𝑟 : ℝ
θ : 0..π
φ : 0..τ 

```
***









### ⌖ Punto genérico   
```math
p⃗     
  = 𝐱·𝐱̂ + 𝐲·𝐲̂ + 𝐳·𝐳̂
  = ρ·ρ̂ + φ·φ̂ + 𝑧·𝑧̂
  = 𝑟·𝑟̂ + θ·θ̂ + φ·φ̂


```






### Diferencial de linea  
```math
𝑑𝓁⃗  
   = 𝑑𝐱·𝐱̂ + 𝑑𝐲·𝐲̂ + 𝑑𝐳·𝐳̂ = (𝑑𝐱,𝑑𝐲,𝑑𝐳)⟀
   = (𝑑ρ, ρ·𝑑φ, 𝑑𝑧)⌮
   = (𝑑𝑟, 𝑟·𝑑θ, 𝑟·sin(θ)·𝑑φ )⌮
```







### Diferencial de superficie  
```math
𝑑𝑆⃗  
   = 1⃗ · (𝑑𝐲𝑑𝐳,𝑑𝐱𝑑𝐳,𝑑𝐱𝑑𝐲)⟀
   = 1⃗ · (ρ·𝑑φ·𝑑𝑧, 𝑑ρ·𝑑𝑧, ρ·𝑑φ·𝑑𝑧)⌮
   = 1⃗ · (𝑟²·sinθ·𝑑θ·𝑑φ, 𝑟·sinθ·𝑑φ·𝑑𝑟, 𝑟·𝑑𝑟·𝑑θ )⌮
```












### Diferencial de volumen  
  
```math
dv
   =  𝑑𝐱𝑑𝐲𝑑𝐳
   =  ρ·𝑑ρ·𝑑φ·𝑑𝑧
   =  𝑟²·sinθ·𝑑𝑟·𝑑θ·𝑑φ
```









# Cambio de coordenadas
```math
(v𝓍, v𝓎, v𝓏) = ...
   [  cos(φ), -sen(φ), 0;...
      sen(φ),  cos(φ), 0;...
      0,       0,      1] * (vρ, vφ, v𝑧);


(vρ, vφ, v𝑧) = ...
   [  cos(φ), sen(φ), 0;...
     -sen(φ), cos(φ), 0;...
      0,      0,      1] * (v𝓍, v𝓎, v𝓏)


(vρ, vφ, v𝑧) = ...
   [  sen(θ), cos(θ), 0;...
      0,      0,      1;...
      cos(θ),-sen(θ), 0] * (v𝑟, vθ, vφ)


(v𝑟, vθ, vφ) = ...
   [  sen(θ), 0,  cos(θ);...
      cos(θ), 0, -sen(θ);...
      0,      1,      0] * (vρ, vφ, v𝑧) 


𝑟̂ = cosθ·𝐳̂ + sinθ·ρ̂   
θ̂ = sinθ·𝐳̂ + cosθ·ρ̂
ρ̂ = cosθ·θ̂ + sinθ·𝑟̂ 
  = cosφ·𝐱̂ + sinφ·𝐲̂ 
φ̂ = -sinφ·𝐱̂ + cosφ·𝐲̂
𝐱̂ = cosφ·ρ̂ - sinφ·φ̂ 
𝐲̂ = sinφ·ρ̂ - cosφ·φ̂ 
𝐳̂ = cosθ·ρ̂ - sinθ·φ̂ 
 𝐱 = ρ·cosφ
 𝐲 = ρ·sinφ
 𝐳 = 𝑟·cosθ
 ρ = 𝑟·sinθ
 θ = cos⁻¹(𝑧/𝑟)
 φ = tg⁻¹(𝐲/𝓍)
```