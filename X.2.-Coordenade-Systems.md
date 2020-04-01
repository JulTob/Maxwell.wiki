# 𝑺𝔦𝔰𝔱𝔢𝔪𝔞𝔰 𝔡𝔢 𝔠𝔬𝔬𝔯𝔡𝔢𝔫𝔞𝔡𝔞𝔰
Sistema de coordenadas
Dependiendo de la geometría del problema se utilizará uno de los siguientes sistemas de coordenadas perpendiculares:






# ℭ𝔞𝔯𝔱𝔢𝔰𝔦𝔞𝔫𝔞𝔰 ⟀
 <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/69/Coord_system_CA_0.svg/1200px-Coord_system_CA_0.svg.png" alt="Smiley face" height="242" width="202" align="right"> 

```math
 (𝓍, 𝓎, 𝓏)   
 𝑥 =      ρ·cosφ
 y =      ρ·sinφ
 z =      𝑟·cosθ
```
###    𝐕𝖊𝖈𝖙𝖔𝖗 G𝖊𝖓𝖊𝖗𝖎𝖈𝖔
```Ada
P⃗ =  𝓍̂ P𝑥 + 𝓎̂ Py + 𝓏̂ Pz
```
###    𝐁𝐚𝐬𝐞𝐬
```Ada
𝑥: ℝ
y: ℝ
z: ℝ
```
####    𝘋𝘦𝘧𝘪𝘯𝘪𝘤𝘪𝘰𝘯 𝘥𝘦𝘭 𝘦𝘴𝘱𝘢𝘤𝘪𝘰 (𝘌𝘶𝘤𝘭𝘪𝘥𝘦𝘰)
```Ada 
(𝘶₁, 𝘶₂, 𝘶₃) = (𝘹, 𝘺, 𝘻) 
 𝓱 = (1, 1, 1) 
```


####     P̲r̲o̲d̲u̲c̲t̲
```Ada
[𝕩› × [𝕪› = [𝕫›      [𝕪› × [𝕫› = [𝕩›       [𝕫› × [𝕩› = [𝕪›

[𝕩›·[𝕪› = [𝕫›·[𝕩› = [𝕪›·[𝕫› = 𝟘
```


#### 𝓜𝓸𝓭𝓾𝓵𝓾𝓼
```Ada
𝒜⃗ = √ 𝒜𝓍²  +  𝒜𝓎²  +  𝒜𝓏²  ]
𝒜·𝐵 = 𝒜𝓍·𝐵𝓍  +  𝒜𝓎·𝐵𝓎  + 𝒜𝓏·𝐵𝓏
𝒜𝓍= = 𝓐⃗·𝔁⃗ =  𝓬𝓸𝓼θ𝔁

𝒜⃗  = 𝕩̂·𝒜𝓍  + 𝕪̂·𝒜𝓎 + 𝕫̂·𝒜𝓏
```





# ℭ𝔦𝔩𝔦𝔫𝔡𝔯𝔦𝔠𝔞𝔰 
 <img src="https://mse.redwoods.edu/darnold/math50c/mathjax/spherical/spherical3.png" alt="Smiley face" height="282" width="272" align="right"> 

```math
A = (Aρ, Aφ, A𝑧)
 ρ =      |(𝑥,y)| = √(𝑥²+y²)
          𝑟·senθ
 φ =      𝑥 ∡ y = arctg(y/𝑥)
 𝑧 =      z
          𝑟·cosθ

ρ : ℝ⁺
φ : 0.. τ : mod 2π
𝑧 : ℝ
 
𝑥⦝y
 ρ∡φ
ρ    ɸ    z
h=(1,ρ,1)
[ρ›×[ɸ›=[z›    [ɸ›×[z›=[ρ›    [z›×[ρ›=[ɸ›
[ρ›·[ɸ›= [z›·[ρ›=[ɸ›·[ρ› =0
[ρ›·[x›= cos ɸ     [ɸ›·[x›= - sen ɸ      [ρ›·[y›= sen ɸ     [ɸ›·[y›= cos ɸ

Ax=Aρ cosɸ - Aɸ senɸ        Ay=Aρ senɸ + Aɸ cosɸ 

|Ax|   | cosɸ  -senɸ  0||Aρ | 
|Ay| = | senɸ   cosɸ  0||Aɸ|
|Az|   |    0      0  1||Az|

```





## 𝔈𝔰𝔣𝔢𝔯𝔦𝔠𝔞𝔰 
```math
A = (A𝑟, Aθ, Aφ)
𝑟 =      |(x,y,z)| = √(x²+y²+z²) = √(ρ²+𝑧²)
φ =      x ∡ y = arctg(y/x)
θ =      z ∡ ρ = arcos(𝑧/𝑟) = arctan(ρ/z)

𝑟 : ℝ⁺
φ : 0..τ 
θ : 0..π




r    θ    ɸ
h=(1,r,r sinθ)
[r›×[θ›=[ɸ›     [θ›×[ɸ›=[r›     [ɸ›×[r›=[θ›
[r›·[θ›= [ɸ›·[r›=[θ›·[ɸ› =0

|Aρ|  | sen θ  cosθ  0||Ar| 
|Aɸ| =|     0     0  1||Aθ|
|Az|  | cos θ -senθ  0||Aɸ|

x= ρ cosφ = r senθ cosφ
y= ρ senφ = r senθ senφ
z= r  cosθ 
ρ = √x2+y2 = r sen θ 
φ= arctg y/x
r = √x2+y2+z2 =√ρ2+z2 
θ=arccos z/r



x= ρ cosφ – φ senφ 
y= ρ senφ + φ cosφ
z= r cosθ – θ senθ
ρ= x cosφ + y senφ 
  = r senθ + θ cosθ
φ= – x senφ + y cosφ
r = ρ senθ + z cosθ
θ=ρ cosθ – z senθ

```
***


### ⌖ Punto genérico   
```math
p⃗     
  = 𝑥 𝓍̂ + y 𝓎̂ + z 𝓏̂
  = ρ·ρ̂ + φ·φ̂ + 𝑧·𝑧̂
  = 𝑟·𝑟̂ + θ·θ̂ + φ·φ̂
```
### Distancia 
```math
d' = p1' - p0'   
d  = |p1' - p0'|    
d² = |p1' - p0'|² 
   = (x1-x0)² + (y1-y0)² + (z1-z0)²
   =  ρ1² + ρ0² -2·ρ0·ρ1·cos(φ1-φ0) + (z1-z0)²
    = r1² + r0² - 2·r1·r0·cos(θ1)cos(00) - 2·r1·r0·sen(θ1)sen(00)cos(φ1-φ0)
```



### Diferencial de linea  
```math
𝑑𝓁⃗  
   = 𝑑𝑥 𝓍̂ + 𝑑y 𝓎̂ + 𝑑z 𝓏̂  = (𝑑𝑥,𝑑y,𝑑z)
   = (𝑑ρ, ρ·𝑑φ, 𝑑𝑧)
   = (𝑑𝑟, 𝑟·𝑑θ, 𝑟·sin(θ)·𝑑φ )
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

[Vx]    [ cos(φ), -sen(φ), 0]*[Vρ]
[Vy]  = [ sen(φ),  cos(φ), 0]*[Vφ]
[Vz]    [ 0,       0,      1]*[Vz]

[Vρ]    [  cos(φ),  sen(φ), 0]*[Vx]
[Vφ]  = [ -sen(φ),  cos(φ), 0]*[Vy]
[Vz]    [  0,       0,      1]*[Vz]

[Vρ]    [ sen(θ),  cos(θ),  0]*[Vr]
[Vφ]  = [      0,       0,  1]*[Vθ]
[Vz]    [ cos(θ),  -sen(θ), 0]*[Vφ]

[Vr]    [  sen(θ), 0,  cos(θ)]*[Vρ]
[Vθ]  = [  cos(θ), 0, -sen(θ)]*[Vφ]
[Vφ]    [  0,      1,       0]*[Vz]


[Vx]    [ sen(θ)cos(φ),  cos(θ)cos(φ),  -sin(φ)]*[Vr]
[Vy]  = [ sen(θ)sen(φ),  cos(θ)sen(φ),   cos(φ)]*[Vθ]
[Vz]    [       cos(θ),       -sen(θ),        0]*[Vφ]

[Vr]    [ sen(θ)cos(φ),  sen(θ)sen(φ),   cos(θ)]*[Vx]
[Vθ]  = [ cos(θ)cos(φ),  cos(θ)sen(φ),  -sen(θ)]*[Vy]
[Vφ]    [      -sen(φ),        cos(φ),        0]*[Vz]

𝓍̂ 𝓎̂ 𝓏̂
𝓍̂ = cosφ·ρ̂ - sinφ·φ̂ 
𝓎̂ = sinφ·ρ̂ + cosφ·φ̂ 
𝓏̂ = cosθ·𝑟̂ - sinθ·φ̂ 
𝑟̂ = cosθ·𝓏̂ + sinθ·ρ̂   
θ̂ = -sinθ·𝓏̂ + cosθ·ρ̂
ρ̂ = cosθ·θ̂ + sinθ·𝑟̂  
  = cosφ·𝓍̂ + sinφ·𝓎̂ 
φ̂ = -sinφ·𝓍̂ + cosφ·𝓎̂

 x = ρ·cosφ
 y = ρ·sinφ
 z = 𝑟·cosθ
 ρ = 𝑟·sinθ
 θ = cos⁻¹(𝑧/𝑟)
 φ = tg⁻¹(y/𝓍)


```


𝔰𝔦𝔰𝔱𝔢𝔪𝔞𝔰 𝔡𝔢 𝔠𝔬𝔬𝔯𝔡𝔢𝔫𝔞𝔡𝔞𝔰
Dependiendo de la geometría del problema se utilizará uno de los siguientes sistemas de coordenadas:
ℭ𝔞𝔯𝔱𝔢𝔰𝔦𝔞𝔫𝔞𝔰 ⟀
 (𝓍, 𝓎, 𝓏)

 𝐱 =      ρ·cosφ
 𝐲 =      ρ·sinφ
 𝐳 =      𝑟·cosθ

ℭ𝔦𝔩𝔦𝔫𝔡𝔯𝔦𝔠𝔞𝔰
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

𝔢𝔰𝔣𝔢𝔯𝔦𝔠𝔞𝔰 ⌮

(𝑟, θ, φ)

𝑟 =      |(𝐱,𝐲,𝐳)| = √(𝐱²+𝐲²+𝐳²) = √(ρ²+𝑧²)
φ =      𝐱 ∡ 𝐲 = arctg(𝐲/𝐱)
θ =      𝐳 ∡ ρ = arcos(𝑧/𝑟)

𝑟 : ℝ
θ : 0..π
φ : 0..τ 



⌖ Punto genérico
p⃗     
  = 𝐱·𝐱̂ + 𝐲·𝐲̂ + 𝐳·𝐳̂
  = ρ·ρ̂ + φ·φ̂ + 𝑧·𝑧̂
  = 𝑟·𝑟̂ + θ·θ̂ + φ·φ̂



Diferencial de linea
𝑑𝓁⃗  
   = 𝑑𝐱·𝐱̂ + 𝑑𝐲·𝐲̂ + 𝑑𝐳·𝐳̂ = (𝑑𝐱,𝑑𝐲,𝑑𝐳)⟀
   = (𝑑ρ, ρ·𝑑φ, 𝑑𝑧)⌮
   = (𝑑𝑟, 𝑟·𝑑θ, 𝑟·sin(θ)·𝑑φ )⌮

Diferencial de superficie
𝑑𝑆⃗  
   = 1⃗ · (𝑑𝐲𝑑𝐳,𝑑𝐱𝑑𝐳,𝑑𝐱𝑑𝐲)⟀
   = 1⃗ · (ρ·𝑑φ·𝑑𝑧, 𝑑ρ·𝑑𝑧, ρ·𝑑φ·𝑑𝑧)⌮
   = 1⃗ · (𝑟²·sinθ·𝑑θ·𝑑φ, 𝑟·sinθ·𝑑φ·𝑑𝑟, 𝑟·𝑑𝑟·𝑑θ )⌮

Diferencial de volumen
dv
   =  𝑑𝐱𝑑𝐲𝑑𝐳
   =  ρ·𝑑ρ·𝑑φ·𝑑𝑧
   =  𝑟²·sinθ·𝑑𝑟·𝑑θ·𝑑φ

Cambio de coordenadas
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


