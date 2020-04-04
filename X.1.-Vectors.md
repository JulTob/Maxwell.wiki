# Vector Algebra
## Scalars and vectors 
###  Scalar
A magnitude.  
> 𝚔   

Charge, current and energy are scalars.

###  Vector
A directional magnitude.
```Ada
𝖵⃗

 𝖵⃗ = 𝙫̂ 𝖵



 𝖵⃗ =  v𝓍 𝐱̂ ＋ v𝓎 𝐲̂ ＋ v𝓏 𝐳̂      
   =  (v𝓍, v𝓎, v𝓏)   

 𝖵 =  √ v𝓍² + v𝓎² + v𝓏²

```
Forces are vectors.





# Unit vector
A vector of magnitude = 1
```
𝑣̂ = 𝖵⃗/𝖵
```






<img 
src="https://mathworld.wolfram.com/images/eps-gif/ParallelogramLaw_1000.gif" 
alt="V_Addition" 
 width="200" 
height="270" 
align="right">


#  Vector addition 
Parallelogram's diagonal with sides W⃗, 𝖵⃗
```Ada
 A⃗ = V⃗ ＋ W⃗ = W⃗ ＋ V⃗ = 
    = 𝐱̂( v𝓍 ＋ W𝓍) + 𝐲̂(v𝓎 ＋ W𝓎) + 𝐳̂(v𝓏 ＋ W𝓏)
```






#  Vector diference 
from W to V
```Matlab
 D⃗ = W⃗𝖵⃗ = 𝖵⃗ - W⃗ 
    = 𝐱̂( v𝓍 - W𝓍) ＋ 𝐲̂(v𝓎 -W𝓎) ＋ 𝐳̂(v𝓏 - W𝓏)
```





#  Scaling
𝚔 times 𝖵⃗
```Ada
 S⃗ = k·𝖵⃗ 
   = 𝙫̂ k·𝖵
     = 𝐱̂(k·v𝓍) ＋ 𝐲̂(k·v𝓎) ＋ 𝐳̂(k·v𝓏)
```





#  Scalar Dot Product 
```matlab
 𝖵⃗·W⃗ = V · W · cosθ
     = v𝓍·W𝓍 ＋ v𝓎·W𝓎 ＋ v𝓏·W𝓏

     cosθ = 𝖵⃗·W⃗ / VW 

 0: null or ⟂ perpendicular ⟂
 𝖵⃗·W⃗ = W⃗·𝖵⃗
 𝖵⃗·(A⃗ ＋ B⃗) =  𝖵⃗·A⃗ ＋ 𝖵⃗·B⃗
 𝖵⃗·𝖵⃗ = 𝖵²
  
```



# Pitagoric identity
```Matlab
C = |A⃗+B⃗| = √[ A² + B² - 2ABcos𝛼 ]
          = √[ A⃗² + B⃗² + 2A⃗·B⃗ ]
𝛼 ＋ θ = 180
```






# Proyection
V onto W
```Matlab
𝖵⃗⦤w = V · cosθvw uw'
     = (V'·uw') uw'
     = ( V'·W') W' / W²
```


V onto ûₙ

```Matlab
Vₙ = 𝖵⃗·ûₙ = V · cosθₙ 

  ûₙ = O⃗N⃗ / ON
  𝖵⃗ₙ = Vₙ ûₙ 
```
distance 𝖵⃗ to the Line  L'W

```Matlab
d' = V'- V'_w 
   = V·(1-cosθvw)('uv-'uw)
  ûₙ = O⃗N⃗ / ON
  𝖵⃗ₙ = Vₙ ûₙ 
```







#  Vectorial Cross Product
```matlab
 𝖵⃗⨯𝖶⃗ 
==============
| 𝐱̂   𝐲̂   𝐳̂  |
| v𝓍  v𝓎  v𝓏  |
| w𝓍  w𝓎  w𝓏  |

 | 𝖵⃗⨯𝖶⃗ |  = V 𝖶 sinθ
 𝖵⃗⨯𝖶⃗ = − 𝖶⃗⨯𝖵⃗
 𝖵⃗⨯(A⃗+B⃗) =  𝖵⃗⨯A⃗+𝖵⃗⨯B⃗
 0 : Null or ∥ Parallel ∥
```




###  Triple Product
```matlab
 U⃗·𝖵⃗⨯𝖶⃗ 
==============
| U𝓍  U𝓎  U𝓏  |
| v𝓍  v𝓎  v𝓏  |
| w𝓍  w𝓎  w𝓏  |

 U⃗·𝖵⃗⨯𝖶⃗ = 𝖵⃗·𝖶⃗⨯U⃗ = 𝖶⃗·U⃗⨯𝖵⃗     
Volumen of parallelepiped
 0 : Null or Coplanar or 2 parallels
```




#  Double Cross Product
```matlab
 (U⃗⨯𝖵⃗)⨯𝖶⃗ 
=================
𝖵⃗(U⃗·𝖶⃗) - U⃗(𝖵⃗·𝖶⃗)   

 | 𝖵⃗⨯𝖶⃗ |  = V 𝖶 sinθ
 𝖵⃗⨯𝖶⃗ = - 𝖶⃗⨯𝖵⃗
 0 : Null or ∥ Parallel ∥
```

# Vector Change of Basis
To change a vector `x i + y j + z k` into a new set of axis `i', j', k'`
```Matlab
i = (i·i') i' + (i·j') j' + (i·k') k'
j = (j·i') i' + (j·j') j' + (j·k') k'
k = (k·i') i' + (k·j') j' + (k·k') k'
# Must be a set of unit vectors
i'i' = j'·j' = k'·k' = 1
i'·j' = j'·k' = k'·i' = 0

r = x i + y j + z k 
  = x'i' + y'j' + z'k'

x' = (i·i') x + (i·j') y + (i·k') z
y' = (j·i') x + (j·j') y + (j·k') z
z' = (k·i') x + (k·j') y + (k·k') z

r' = A·x
```


# Scalar Field
```matlab
 U (𝓍,𝓎,𝓏) 
```






# Vector Field
```MatLab
 𝖵⃗ (𝓍,𝓎,𝓏) =  𝐱̂·v𝓍(𝓍,𝓎,𝓏)  + 𝐲̂·v𝓎(𝓍,𝓎,𝓏) + 𝐳̂·v𝓏(𝓍,𝓎,𝓏)
```     







# Vector Calculus
> 𝖗⃗(t) : Position vector := (x(t),y(t),z(t))
```Matlab
 𝓭𝖗⃗(t)           𝖗⃗(t+∆t) -  𝖗⃗(t)        ⎛𝓭x   𝓭y   𝓭z ⎞
________  = lim  _________________  =  ⎜____,____,___⎟   = v(t)
   𝓭t        ∆t→0        ∆t            ⎝𝓭t   𝓭t   𝓭t ⎠
```
Deriving position gives Velocity.     
Deriving velocity gives Acceleration
> a⃗ = 𝓭v⃗/𝓭t = 𝓭𝓭𝖗⃗/𝓭t𝓭t   

Deriving a vector produces vectors.

## Partial derivative
```Matlab
 ∂ 𝑓          (x+∆x, y, z) 
______ = lim  ______________
 ∂x      ∆x→0      ∆x     
```


## Partial derivative
```Matlab
 𝓭𝑓  = 𝓭x ∂𝑓/∂x + 𝓭y ∂𝑓/∂y + 𝓭z ∂𝑓/∂z
     = 𝓭⃗ · ∇𝑓
```

### Change of 𝑓 in a small despalcement
```Matlab
 𝓭𝑓  = 𝓭𝖗⃗ · ∇𝑓
```
> ### Change of basis
> ```Matlab 
> ∂𝑓     ∂𝑓  ∂x     ∂𝑓   ∂y    ∂𝑓   ∂z
> ___ = ___·____ + ___·____ + ___·____
> ∂x'    ∂x  ∂x'   ∂y  ∂x'     ∂z  ∂x'
> ```



# Gradient of Scalar Field
Dirección vector de máximo crecimiento de un campo escalar.
```math
 ∇U = (∂U/∂𝓍 , ∂U/∂𝓎 , ∂U/∂𝓏)
```
+ Su módulo en cada punto nos da el valor de la derivada direccional máxima
+ Su dirección en cada punto nos indica la dirección de máxima variación de la función
+ Es perpendicular en todo punto a las superficies equiescalares delcampo




#  Divergence of Vector Field
The measure of source intensity.   
Medida de la intensidad de fuente.
```math
∇⋅𝖵⃗ = ∂v𝓍/∂𝓍 + ∂v𝓎/∂𝓎 + ∂v𝓏/∂𝓏
```
☀ Fuente de campo : +   ⥈   
☀ Sumidero de campo : -   →⬥←   
☀ Campo  : 0   ⬱⬱   








# Flux 
The flux of vector-field 𝖛⃗  through 𝑨rea in direction 𝒏̂ on the surface.
The flux out of a ʋolume is a Closed flux, out of the shape.
```matlab 
Flux(𝖛⃗) = 𝖛⃗·𝒏̂ 𝑨 = 𝖛⃗·𝑨⃗
𝚿(𝖛⃗) = 𝖛⃗·𝒏̂ 𝑨 = 𝖛⃗·𝑨⃗
𝚽(𝖛⃗) = ∫ᴬ 𝖛⃗·𝒏̂ 𝓭𝑨 = ∫ᵊᶹ 𝖛⃗·d𝑨⃗ 
```
If 𝖛⃗ is the velocity of a fluid of uniform density, the ___flux___
 is the volume of fluid that passes through the surface.

The surface 𝑨 is the boundary of the given _𝓥olume_

#  Tm of Divergence
```math
 ∰[𝓋ℴ𝓁]( ∇⋅𝖵⃗ ) 𝒹𝓋 = ∯[𝛛𝓋ℴ𝓁] 𝖵⃗⋅𝒹𝓐⃗

𝛷(𝖵⃗)  = Source output 
Ψₐ(𝖵⃗) = Flux through surface

𝓭𝚽(𝖛⃗)  = ∫ᵊᶹ 𝖛⃗·𝓭𝑨⃗ 
        = ∫ᶹ ∇⋅𝖛⃗ 𝓭𝓥
```


# Conservation of mass
Being 𝜌 the density of a fluid, the conservation of mass tells us that:
```Matlab
∇⋅𝜌𝖛⃗ + 𝓭𝜌/𝓭t = 0
```
With 𝖛⃗  the velocity.
The _infinitesimal volume's_ flux out is `∇⋅𝜌𝖛⃗ 𝓭𝓥`
And the mass in the volume `𝜌𝓭𝓥`






###  Curl of Vector Field
Medida de intensidad de vortice.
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
```Matlab
 div(grad(U)) =
 ∇²U  = ∂²U/∂𝓍² + ∂²U/∂𝓎² + ∂²U/∂𝓏²
      = ρ⁻¹· ∂ρ( ρ·∂ρ(U)) +  ρ⁻²·∂(U)/∂φ² + ∂²(U)/∂𝓏²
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


∇×V = ...
[ h1·u1   h2·u2   h3·u3;
  ∂u1     ∂u2     ∂u3;
  h1V1    h2V2    h3V3] · (1/(h1·h2·h3) )<
```






















# Notas
```matlab
 𝖵' =  Vx ux'  + Vy uy' + Vz uz'     
   =  (Vx,Vy,Vz) 

 𝖵 =  √ Vx² + Vy² + Vz²

Vector diference 
from W to V
 W⃗𝖵⃗ = ux'·(Vx-Wx)+uy'·(Vy-Wy)+uz'·(Vz-Wz)

Scalar Dot Product 
 𝖵⃗·W⃗ = V·W·cosα
     = Vx·Wx+VyWy+VzWz

cosθ = 𝖵⃗·W⃗ / VW 

Proyection
V' on W'
W·V'_w = V · cosθvw uw'
     = (V' uw') uw'
     = ( V'·W') W' / W²

V onto uw'
V_w = 𝖵'·uw' = V·cosθ 

  uv' = V' / V
  𝖵'  = V uv' 

  Vectorial Cross Product
 𝖵'⨯𝖶' 
==============
| ux  uy  uz |
| Vx  Vy  Vz |
| Wx  Wy  Wz |

|𝖵'⨯𝖶'|  = V 𝖶 sinθ
𝖵'⨯𝖶' = -𝖶'⨯𝖵'

Triple Product
U'·𝖵'⨯𝖶' 
==============
| Ux  Uy  Uz  |
| vx  vy  vz  |
| wx  wy  wz  |

Volumen of parallepipet
 0 : Null or Coplanar or 2 parallels

Stokes
∫<S> ∇×'V·'ds = ∫<∂S>'V·'dL
Tma Diverg
∫<vlm> ∇·'V dv = ∫<∂vlm>'V·'ds
Circulacion
C = ∫'F·'dL

###  Double Cross Product

 (U⃗⨯𝖵⃗)⨯𝖶⃗ 
==============
𝖵⃗(U⃗·𝖶⃗) - U⃗(𝖵⃗·𝖶⃗)   

 | 𝖵⃗⨯𝖶⃗ |  = V 𝖶 sinθ
 𝖵⃗⨯𝖶⃗ = - 𝖶⃗⨯𝖵⃗
 0 : Null or ∥ Parallel ∥



### Scalar Field

 U (𝓍,𝓎,𝓏) 



### Vector Field
```math
 𝖵⃗ (𝓍,𝓎,𝓏) =  𝐱̂·v𝓍(𝓍,𝓎,𝓏)  + 𝐲̂·v𝓎(𝓍,𝓎,𝓏) + 𝐳̂·v𝓏(𝓍,𝓎,𝓏)
```     











### Gradient of Scalar Field
Dirección vector de máximo crecimiento de un campo escalar.

 ∇U = (∂U/∂𝓍 , ∂U/∂𝓎 , ∂U/∂𝓏)

+ Su módulo en cada punto nos da el valor de la derivada direccional máxima
+ Su dirección en cada punto nos indica la dirección de máxima variación de la función
+ Es perpendicular en todo punto a las superficies equiescalares delcampo




###  Divergence of Vector Field

∇⋅𝖵⃗ = ∂v𝓍/∂𝓍 + ∂v𝓎/∂𝓎 + ∂v𝓏/∂𝓏
☀ Fuente de campo : +   ⥈
☀ Sumidero de campo : -   →⬥←
☀ Campo  : 0   ⬱⬱




####  Tm of Divergence

 ∰[𝓋ℴ𝓁]( ∇⋅𝖵⃗ ) 𝒹𝓋 = ∯[𝛛𝓋ℴ𝓁] 𝖵⃗⋅𝒹𝓐⃗

𝛷(𝖵⃗)  = Source output 
Ψₐ(𝖵⃗) = Flux through surface






###  Curl of Vector Field

 ∇ ⨯ 𝖵⃗ = 
| 𝐱̂     𝐲̂       𝐳̂  |
| ∂/∂𝓍  ∂/∂𝓎   ∂/∂𝓏 |
| v𝓍    v𝓎      v𝓏  |

⬢ Fuente de rotación : 
  ⊙ = ⤽⟲  
  ⊗ = ⤼⟳ 

⬢ Campo conservativo : 0   ⬱⬱    

 ∇ ⨯ 𝖵⃗ ⇒ 𝖵⃗ = -∇U

####  Tm of Stokes
 ∯𝓈 ∇⨯𝖵⃗ ⋅𝒹𝐒⃗ =  ∮[𝛛𝓈] 𝖵⃗⋅𝒹𝓛⃗

####  Identities

∇⨯ ∇U =  0
∇·(∇⨯𝖵⃗) =  0

 div(grad(U)) =
 ∇²U  = ∂²U/∂𝓍² + ∂²U/∂𝓎² + ∂²U/∂𝓏²
      = ρ⁻¹· ∂ρ( ρ·∂ρ(U)) +  ρ⁻²·∂(U)/∂φ² + ∂²(U)/∂𝓏²
      = 𝐫⁻²· ∂𝑟( 𝐫²·∂𝑟(U)) + (1/𝐫·sin𝛉)·∂θ( sin𝛉·∂θ(U) ) + (1/𝐫²·sin²𝛉) ·∂²(U)/∂φ²
 
 ∇²𝓥⃗ = ∇(∇⋅𝓥⃗) - ∇⨯∇⨯𝓥⃗

∇⋅𝐔 = (∂𝐔/∂𝓍, ∂𝐔/∂𝓎, ∂𝐔/∂𝓏)
    = (∂𝐔/∂ρ, (1/ρ) ∂𝐔/∂φ, ∂𝐔/∂𝓏)
    = (∂𝐔/∂r, (1/r) ∂𝐔/∂θ, (1/rsinθ)  ∂𝐔/∂φ)



∇⋅𝓥⃗ = ∂v𝓍/∂𝓍 + ∂v𝓎/∂𝓎 + ∂v𝓏/∂𝓏
    = (1/ρ) ∂( ρ · V_ρ )/∂ρ + (1/ρ) ∂Vφ/∂φ + ∂v𝓏/∂𝓏
    = (1/r²) ∂( r² · V_r )/∂r + (1/rsinθ) ∂(V_θ · sinθ)/∂φ + (1/rsinθ) ∂Vφ/∂φ 


∇×V = ...
[ h1·u1   h2·u2   h3·u3;
  ∂u1     ∂u2     ∂u3;
  h1V1    h2V2    h3V3] · (1/(h1·h2·h3) )<
