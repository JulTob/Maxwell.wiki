## Vector Calculus


###  Vector
```math
 𝖵⃗ =  v𝓍 𝐱̂  + v𝓎 𝐲̂ + v𝓏 𝐳̂
```
 ← ↑ → ↓ ⊗ ⊙



### Scalar Field
```math
 U (𝓍,𝓎,𝓏) 
```




### Vector Field
```math
 𝖵⃗ (𝓍,𝓎,𝓏) =  𝐱̂·v𝓍(𝓍,𝓎,𝓏)  + 𝐲̂·v𝓎(𝓍,𝓎,𝓏) + 𝐳̂·v𝓏(𝓍,𝓎,𝓏)
```     
⇶⇶⇶⇶⇶⇶⇶⇶⇶
⬱⬱⬱⬱⬱



###  Scalar Dot Product 
```math
 𝖵⃗·𝖶⃗ = V 𝖶 cosα
     =  v𝓍 w𝓍 + v𝓎 w𝓎 + v𝓏 w𝓏
```



###  Vectorial Cross Product
```math
 𝖵⃗⨯𝖶⃗ = V 𝖶 sinα
= 
| 𝐱̂   𝐲̂   𝐳̂  |
| v𝓍  v𝓎  v𝓏  |
| w𝓍  w𝓎  w𝓏  |
```






### Gradient of Scalar Field
Dirección vector de máximo crecimiento de un campo escalar.
```math
 ∇U = (∂U/∂𝓍,∂U/∂𝓎,∂U/∂𝓏)
```
⌳ Su módulo en cada punto nos da el valor de la derivada direccional máxima

⌳ Su dirección en cada punto nos indica la dirección de máxima variación de la función

⌳ Es perpendicular en todo punto a las superficies equiescalares delcampo




###  Divergence of Vector Field
```math
∇⋅𝖵⃗ = ∂v𝓍/∂𝓍 + ∂v𝓎/∂𝓎 + ∂v𝓏/∂𝓏
```
☀ Fuente de campo : +   ⥈
☀ Sumidero de campo : -   →⬥←
☀ Campo  : 0   ⬱⬱






####  Tm of Divergence
```math
 ∰[𝓋ℴ𝓁]( ∇⋅𝖵⃗ ) 𝒹𝓋 = ∯[𝛛𝓋ℴ𝓁] 𝖵⃗⋅𝒹𝓐⃗

𝛷(𝖵⃗)  = Source output 
Ψₐ(𝖵⃗) = Flux through surface
```






###  Curl of Vector Field
```math
 ∇ ⨯ 𝖵⃗ = 
| 𝐱̂     𝐲̂       𝐳̂  |
| ∂/∂𝓍  ∂/∂𝓎   ∂/∂𝓏 |
| v𝓍    v𝓎      v𝓏  |
```
⬢ Fuente de rotación : 
  ⊙ = ⤽⟲  
  ⊗ = ⤼⟳ 

⬢ Campo conservativo : 0   ⬱⬱    
```math
 ∇ ⨯ 𝖵⃗ ⇒ 𝖵⃗ = -∇U
```






####  Tm of Stokes
```math
 ∯𝓈 ∇⨯𝖵⃗ ⋅𝒹𝐒⃗ =  ∮[𝛛𝓈] 𝖵⃗⋅𝒹𝓛⃗
```








####  Identities
```math 
∇⨯ ∇U =  0
∇·(∇⨯𝖵⃗) =  0
```

####  Laplacian
```math
 ∇²U  = ∂²U/∂𝓍² + ∂²U/∂𝓎² + ∂²U/∂𝓏²
      = 𝛒⁻¹· ∂ρ( 𝛒·∂ρ(U)) +  𝛒⁻²·∂(U)/∂φ² + ∂²(U)/∂𝓏²
      = 𝐫⁻²· ∂𝑟( 𝐫²·∂𝑟(U)) + (1/𝐫·sin𝛉)·∂θ( sin𝛉·∂θ(U) ) + (1/𝐫²·sin²𝛉) ·∂²(U)/∂φ²
 
 ∇²𝓥⃗ = ∇(∇⋅𝓥⃗) - ∇⨯∇⨯𝓥⃗
```


```Matlab
∇⋅𝐔 = (∂𝐔/∂𝓍, ∂𝐔/∂𝓎, ∂𝐔/∂𝓏)
    = (∂𝐔/∂ρ, (1/ρ) ∂𝐔/∂φ, ∂𝐔/∂𝓏)
    = (∂𝐔/∂r, (1/r) ∂𝐔/∂θ, (1/rsinθ)  ∂𝐔/∂φ)



∇⋅𝓥⃗ = ∂v𝓍/∂𝓍 + ∂v𝓎/∂𝓎 + ∂v𝓏/∂𝓏
    = (1/ρ) ∂( ρ · V_ρ )/∂ρ + (1/ρ) ∂Vφ/∂φ + ∂v𝓏/∂𝓏
    = (1/r²) ∂( r² · V_r )/∂r + (1/rsinθ) ∂(V_θ · sinθ)/∂φ + (1/rsinθ) ∂Vφ/∂φ 


𝛁×V = ...
[ h1·u1   h2·u2   h3·u3;
  ∂u1     ∂u2     ∂u3;
  h1V1    h2V2    h3V3] · (1/(h1·h2·h3) )
```