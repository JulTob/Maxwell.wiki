## Vector Calculus









###  Vector
```math
 𝖵⃗ =  v𝓍 x̂  + v𝓎 ŷ + v𝓏 ẑ
```
 ← ↑ → ↓ ⊗ ⊙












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








### Scalar Field
```math
 U (𝓍,𝓎,𝓏) 
```
░░░░░░░


### Vector Field
```math
 𝓥⃗ (𝓍,𝓎,𝓏) =  𝐱̂·v𝓍(𝓍,𝓎,𝓏)  + 𝐲̂·v𝓎(𝓍,𝓎,𝓏) + 𝐳̂·v𝓏(𝓍,𝓎,𝓏)
```     
⇶⇶⇶⇶⇶⇶⇶⇶⇶
⬱⬱⬱⬱⬱

### Gradient of Scalar Field
```math
 ∇U = (∂U/∂𝓍,∂U/∂𝓎,∂U/∂𝓏)
```
U    \_____/
∇U   →    ←
```
⌳ Su módulo en cada punto nos da el valor de la derivada direccional máxima

⌳ Su dirección en cada punto nos indica la dirección de máxima variación de la función

⌳ Es perpendicular en todo punto a las superficies equiescalares delcampo


# Divergence of Vector Field
## ∇⋅𝓥⃗ = ∂v𝓍/∂𝓍 + ∂v𝓎/∂𝓎 + ∂v𝓏/∂𝓏
☀ Fuente de campo : +   ⥈

☀ Sumidero de campo : -   →⬥←

☀ Campo  : 0   ⬱⬱

##  Tm of Divergence
### ∰<sub>𝓋</sub> ∇⋅𝓥⃗ 𝒹𝓋 = ∯ 𝛛𝓋 𝓥⃗ ⋅ 𝒹𝓐⃗
𝓥⃗





# Curl of Vector Field
## ∇ ⨯ 𝓥⃗ = 
```oracle
| x̂     ŷ      ẑ    |
| ∂/∂𝓍  ∂/∂𝓎   ∂/∂𝓏 |
| v𝓍    v𝓎      v𝓏  |

```
⬢ Fuente de rotación : 
  ⊙ = ⤽⟲  
  ⊗ = ⤼⟳ 

⬢ Campo conservative : 0   ⬱⬱    
 ∇ ⨯ 𝓥⃗ ⇒ 𝓥⃗ = -∇U

##  Tm of Curl
### ∯𝓈 ∇⨯𝓥⃗ ⋅ 𝒹𝒮 =  ∮<sub>𝛛𝓈</sub> 𝓥⃗ ⋅ 𝒹𝓛

#  Identities
### ∇ ⨯ ∇U =  0
### ∇(∇⨯𝓥⃗)=  0

#  Laplacian
```math
 ∇²U 
 ∇⋅∇U
 ∇²𝖵⃗  = ∂²V𝓍/∂𝓍² + ∂²V𝓎/∂𝓎² + ∂²V𝓏/∂𝓏²
      = ∂²V𝓍/∂𝓍² + ∂²V𝓎/∂𝓎² + ∂²V𝓏/∂𝓏²
```

### ∇²𝓥⃗ = ∇(∇⋅𝓥⃗) - ∇⨯∇⨯𝓥⃗
### ∇⋅(∇⨯𝓥⃗)=  0