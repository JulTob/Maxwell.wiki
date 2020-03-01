# Formulario
# 1. Eletric Field

Total electric Flux crossing a closed surface is proportional to the enclosed charge.
```Ada  
ɸₑ = ∮ È· dS' = Q /ε 
∇⋅ È = q /ε 
∇⋅Ｄ' = q_v
ɸ(D) = ∮ D'· dS' = Q 

With an electric permittivity of vacuum (or air).
ε ₀ =: 1 / 4π κ  = 8.85E-12  [C²/Nm²]


Electric Potential
On a Static Electric Field

∇ * È = 0 = ∮ È· dl'
... -∇V = È

V = -∫ È· dl`    ,p:path
∫ p₁
∫  - È· dl` 
∫ p₀

= κ q / r

dV = κ dq / r₀

-∇V = È  

Irrotacional y Conservativo
Energía potencial = Qtest · V
Momento dipolar eléctrico
p` = Q   dist`

Energía Eléctrica
wₑ = ε E² /2 = D`·E' /2 
W =  ∫ wₑ dvol

Vector desplazamiento Eléctrico
D' = ε₀ È + P` 
   = ε È  
ε = ε₀ ε_r 
ε_r = 1 +χ 

Densidad de carga de Polarización
D'  = ε₀ ' + P'
 q_s  = ℙ' · ^s^ 
 q_v  = -∇⋅ℙ'
ℙ'= χ E' 

Condiciones de Contorno
n^`· (D'₀ - D'₁) = q_s  
n^ *  (E'₀ - E'₁) = 0  
E_tan : cte
D_norm : cte

Eq de Poisson y Laplace
∇²V = - q_v / ε

L:
∇²V = 0

```
# 2.Magnetic Field
```Ada
Campo Magnetostático
∇x B'  = μ j'

∇· B'= 0


μ₀ = 4π E-7

Ley de Ampere

∮ B'·dl' = μ₀ I
∂S

Biot Savat
B' = ( μ₀ I / 4π) ∫ (1/r²) dl'x^r^  

I = ∮ H' · dl' 

Flujo Magnetico

Φ(B) = ∫ B'·dS' 
Ψ(B) = B'·S' 

Potencial Magnético

A' = ( μ₀ /4π) ∫ ( J' / r ) dr _vol

∇xA' = B'


Momento dipolar Magnético
m' = I S'

M' =   Σ m'


Densidad de corriente de Magnetizacion
superficial:
J_s' = M' x ^n^

volmetrica:
J_v' = ∇ x M'

J' = ∇ x ( B'/μ₀ - M')
  = ∇ x H'

Energia Magnética
w_m = μ H² /2 = H'·B' /2 
W_m =  ∫ w_m  dvol


Intensidad de campo Magnetico
H'  =  B'/μ₀ - M'
H'  =  B'/μ
μ = μ₀ μ_r =  μ₀(1+χ_m)

```

# 3.Cargas
```Ada
q 
e⁻ = -1.6 E–19 [C]
q_v = -e⁻·N
  ---   Densidad de Carga   [C/m^x]
  dq = dQ = ρ_v dv  = ρ_s ds = ρ_l dl = q_l dl = q_a da = q_v dv

Corriente
dq = I dt
I =  dq/dt   = Q/t   =  Ψ('J)   = ∫ 'J·'dA = J·S

[C/s=Amp]
Conservación de la Carga eléctrica
∇·J' = - ∂t(q_v) 
    = - ∂t(e-)

J_v' = s^  I/S 
J_s'  = l^  I/L 

I = ∫ J_v' · ds'  --s--
I = ∫ J_v' · dl'   --l--


  = Nq qe-  'ʋ¹·'Ａ²     

---   Current Density [A/m2]
J' = I/surf 'ul   = dI/ds ul'  = q_v 'ν  [A/m²]  -- 'ν :νelocity
J = I Ａ² = Nq  qe-  ʋ¹     = ρ ʋ¹    = σ E            –∇·J= dρ/dt   [A/m3]

  -- Eq de Continuidad 
  ∇·J' =  - ∂ q_v /∂t

  --  Conductividad
  J' = σ E'

--  Densidad superficial de corriente
 ｊ' = I  / L    'L    = d I /dℓ  'uℓ 

--  Corrientes estacionarias 
∇·J= 0     ∮<∂ｖ³ >  J ⋅dａ²=0        ∇ × E = 0    ∮∂Ａ²  E⋅dℓ =0

```

# 4. Condiciones de Contorno
```Ada
Condiciones de Contorno Electrico
n^  · (D₀' - D₁') =  q_s  
n^ x (E₀' - E₁') =   
E'tan : cte
D'norm : cte

Condiciones de Contorno Magnetico
n^ x (H₀' - H₁') = J_s'  
n^  ·(H₀' - H₁') = 0
H'tan : cte
B'norm : cte

```

# 5. Fuerzas
```Ada
Lorentz
F' = q (E' + vel' x B')

Fuerza Magnética

F' = q  vel' x B'
    =  I  vel' x B'

```

# A. Maxwell Eq
```Ada
∇⋅ E' = q_v /ε 
     ∇⋅Ｄ' = q_v

∇⋅B' = 0
   B' =  ∇xA'

∇ x E' = -B'º˙
    = - ∂t(B')

∇ x H' = J'˙+ D'º
     = J' + ∂t(D')

J' = σ E'  

Potencial
E'  = -∇V - ∂t(A')
∇A' = 0

∇²A' = - μ J'

A'(r)=  (μ₀/4π) ∫ ( J' / r ) dr



c = 3E8 [m/s]
c = 1/√ε0·µ0
  ---   Permeabilidad del vacío
  µ0 = 4πE–7 [H/m]  -- Henry/meter
  ---   Permitividad del vacío
  ε0 = 1/36π E–9  ≅8.854 E–12  [F/m]
```
# Wabe Eq
```Ada

Ecuación de onda
Potenciales retardados
∇² V + εμ Vºº = - q_v /ε
∇²A' - εμ A'ºº = - μJ' 

A' = (1/4πε) ∫ q_v(t-r/c) / r  dvol
V = (μ/4π)  𝕛⃗(t-r/c) / r dvol
c: vel de la luz

```

#  X.1 Vector Calculus
```Ada
Vector Calculus
Vector
V̄  =  Vx x̑  + Vy ŷ + Vz z̑
 
Scalar Field
 U (x,y,z) 

Vector Field
 V̄(x,y,z) = x̑ Vx(x,y,z)  + ŷ Vy(x,y,z) + z̑ Vz(x,y,z)

Scalar Dot Product
V̄·W̄
 V̄·W̄ = V W cosα
     =  vx wx + vy wy + vz wz

Vectorial Cross Product
V̄ × W̄
= V W sinα
= 
| x̑      ŷ       z̑ |
| Vx   Vy    Vz |
| Wx  Wy  Wz |

Gradient of Scalar Field
Dirección vector de máximo crecimiento de un campo escalar.
 ∇U = (∂U/∂x,∂U/∂y,∂U/∂z)

⊿ Su módulo en cada punto nos da el valor de la derivada direccional máxima
⊿ Su dirección en cada punto nos indica la dirección de máxima variación de la función
⊿ Es perpendicular en todo punto a las superficies equiescalares delcampo
Divergence of Vector Field
∇⋅V̄ = ∂vx/∂x + ∂vy/∂y + ∂vz/∂z

 Fuente de campo : + 
 Sumidero de campo : -  
 Campo : 0 

Tm of Divergence
∮[vol](∇⋅V̄ ) dv = ∮[∂vol] V̄⋅dS'

ɸ(V̄)  = Source output 
Ψs(V̄) = Flux through surface

Curl of Vector Field
 ∇× V̄ = 
| x̑      ŷ        z̑  |
|∂x  ∂y    ∂z |
| vx    vy      vz  |


Tm of Stokes
 ∮s ∇× V̄ ⋅dS' =  ∮[∂s] V̄ · dL'

Identities
∇× ∇U =  0
∇·(∇× V̄) =  0

Laplacian
 ∇²U  = ∂²U/∂x² + ∂²U/∂y² + ∂²U/∂z²
      = ρ⁻¹· ∂ρ( ρ ·∂ρ(U)) +  ρ⁻²·∂(U)/∂φ² + ∂²(U)/∂z²
      = r⁻²· ∂r( r²·∂r(U)) + (1/r·sinθ)·∂θ( sinθ·∂θ(U) ) + (1/r²·sin²θ) ·∂²(U)/∂φ²
 
 ∇²V̄ = ∇(∇⋅V̄) - ∇×∇× V̄

∇⋅U = (∂U/∂x, ∂U/∂y, ∂U/∂z)
    = (∂U/∂ρ, (1/ρ) ∂U/∂φ, ∂U/∂z)
    = (∂U/∂r, (1/r) ∂U/∂θ, (1/rsinθ)  ∂U/∂φ)



∇⋅V̄ = ∂vx/∂x + ∂vy/∂y + ∂vz/∂z
    = (1/ρ) ∂( ρ · V_ρ )/∂ρ + (1/ρ) ∂Vφ/∂φ + ∂vz/∂z
    = (1/r²) ∂( r² · V_r )/∂r + (1/rsinθ) ∂(V_θ · sinθ)/∂φ + (1/rsinθ) ∂Vφ/∂φ 


∇× V̄ = ...
[ h1·u1   h2·u2   h3·u3;
  ∂u1     ∂u2     ∂u3;
  h1V1    h2V2    h3V3] · (1/(h1·h2·h3) )
```


# X.2.Coordenade Systems
```Ada

P'  
  = x·ux + y·uy + z·uz
  = ρ·uρ + φ·uφ + z·uz
  = r·ur + θ·uθ + φ·uφ


 Diferencial de linea  
dl'
   = dx·ux + dy·uy + dz·uz = (dx,dy,dz)
   = (dρ, ρ·dφ, dz)
   = (dr, r·dθ, r·sin(θ)·dφ )

 Diferencial de superficie  

dS  
   = us · (dydz,dxdz,dxdy)
   = us · (ρ·dφ·dz, dρ·dz, ρ·dφ·dz)
   = us · (r²·sinθ·dθ·dφ, r·sinθ·dφ·dr, r·dr·dθ )

 Diferencial de volumen  
dv
   =  dxdydz
   =  ρ·dρ·dφ·dz
   =  r²·sinθ·dr·dθ·dφ

 Cambio de coordenadas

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
[Vθ]  = [-cos(θ)cos(φ),  cos(θ)sen(φ),  -sen(θ)]*[Vy]
[Vφ]    [      -sen(φ),        cos(φ),        0]*[Vz]

ur =  cosθ·uz + sinθ·uρ   
uθ = -sinθ·uz + cosθ·uρ
uρ =  cosθ·uθ + sinθ·ur 
   =  cosφ·ux + sinφ·uy 
uφ = -sinφ·ux + cosφ·uy
ux =  cosφ·uρ - sinφ·uφ 
uy =  sinφ·uρ + cosφ·uφ 
uz =  cosθ·ur - sinθ·uφ 

 x = ρ·cosφ
 y = ρ·sinφ
 z = r·cosθ     
 ρ = r·sinθ  = √(x²+y²)
 θ = cos⁻¹(z/r) =  arcos(z/r)
 φ = tg⁻¹(y/x)  =  arctg(y/x)  = x ∡ y 
 r = |(x,y,z)|  =  √(x²+y²+z²) = √(ρ²+𝑧²)
```
****
# Campos Electromagnéticos

###  Carga  `[Coulomb] = [C]`
```Ada
Carga
q
ε⁻ = -1.6 E–19 [C]

[Coulomb] = [C]
Densidad de Carga
dq = ρv dv = ρs ds = ρℓ dℓ

Corriente [C/s=Amp]
dq = I dt
Current Density [A/m2]
J = I â
Electric Intensity
E [V/m]
Electric Density
D [C/m2] =ε E
Magnetic Intensity
H [A/m]
Magnetic Density
B [Tesl] =µH
Velocidad de la Luz
c=3E8
Permeabilidad del vacío
µ0=4πE–7
Permitividad del vacío
ε0=1/36π E–9 ≅8.854 E–12
c=1/√ε0·µ0 =3ᴇ8


q 
e⁻ = -1.6 E–19 [C]
q_v = -e⁻·N
  ---   Densidad de Carga   [C/m^x]
  dq = dQ = ρ_v dv  = ρ_s ds = ρ_l dl = q_l dl = q_a da = q_v dv

ʋ¹: velocidad de electrones    𝓈²: superficie corte que atraviesa    𝓉: tiempo Nq: Número de cargas     𝟈: dens. carga libre (de moverse)    𝞼: Conductividad



```

###  Velocidad de la Luz
```Ada
c = 3E8 [m/s]
c = 1/√ε0·µ0
  ---   Permeabilidad del vacío
  µ0 = 4πE–7 [H/m]  -- Henry/meter
  ---   Permitividad del vacío
  ε0 = 1/36π E–9  ≅8.854 E–12  [F/m] 
```

###   Corriente `[C/s=Amp]`
```Ada
dq = I dt  
I =  dq/dt   = Q/t   =  Ψ('J)   = ∫ 'J·'dA = J·S
  = Nq qe-  'ʋ¹·'𝓈²     
---   Current Density [A/m2]
J' = I/surf 'ul   = dI/ds ul'  = q_v 'ν  [A/m²]  -- 'ν :νelocity
J = I 𝒜² = Nq  qe-  ʋ¹     = 𝟈 ʋ¹    = 𝞼 E            –∇·J= d𝟈/d𝓉   [A/m3]
  -- Eq de Continuidad 
  ∇·J' =  - ∂ q_v /∂t
  --  Conductividad
  J' = σ E'
--  Densidad superficial de corriente
 𝒿 = I  / L    'L    = d I /dℓ  'uℓ 
--  Corrientes estacionarias 
∇·J= 0     ∮∂𝒱³ J ⋅d𝒶²=0        ∇ × E = 0    ∮∂𝒜²  E⋅dℓ =0

```







# Electrostatica
```Ada
--  Fuerza de Coulomb
Fc' =  'ur k q·Q / |r|**2   =   k q1·q2 (r'-r0') / |r'-r0'|**3
--  Cte Electrica
k = 1 / 4π·ε
   k0 = 9E9 [Nm2/C2]  -- En el vacio

-- Electric Intensity     [V/m] = [N/C] 
E' = Fc'/q  = -∇V   = –dV/dr
E = -V/dist

---  Calculo de Campos E
  'dE = ê k dQ /r^2  >>>  'E = k ∫ 'ur q_x / r^2  dx 
  ----  de Punto
   dE' = [ q / 4π·ε0·r**2  ]·dr'  >>> 'E = 'ur q / 4π·ε0·r**2   = 'ur k q /r^2  
  ----  de Hilo
    dE' = [ q_l / 2π·ε0·ρ  ]·dρ'  >>> 'E = 'uρ  q_l / 2π·ε0·ρ  
  ---- E a la mediatriz de una carga lineal 
    'E = r' 2k q_l senα /r
  ---- E campo en la mediatriz de una carga lineal infinita
    'E = 2k q_l / r
  ---- Campo en el eje de un anillo de radio a
    'E = k Q x / (x²+a²)**(3/2)
  ---- Campo en el eje de un disco de radio a
    'E = 2π k q_s ( 1-  x/ (x²+a²)**(1/2) )
  ---- Campo en la vecindad de un plano infinito
    'E = 2π k q_s  =  'un  q_s / 2·ε0  
 
--  Electrostática EN el Espacio libre
---  Stokes
Ω(E) = ∮E'·dl' = 0 =  ∫ ∇×E' ·ds' 
  ∇×E' = 0  
  Ω(E) = 0
---  Electric Flux
Φ(E) = ∮ E'·ds' = q ε0 
---  Gauss
dΦ(E) = 'E·d'∂Vol = 'E·'dArea = E cosφ dArea     
Φ(E)  =  Q/ε

  -- Coulomb
  ∇·'E = q_v / ε   ;   ∇·'D = q_v
  Φ(E) = Q_in/ ε   ;   Φ(D) = Q
             'D = ε 'E

--> in materials
--Polarización: 
'P= 𝜒 'E =  'D – ε0 'E = ε0(εr–1) 'E

-- Desplazamiento Electrico  [C/m2]   
D' =  ε E'    =  P+ε0 E
  --  Permitividad del Medio
  ε = ε_0·ε_rel
  𝜒=ε–ε0       𝜒r=𝜒/ε0=εr–1

--  Flujo
Φ(D)   =   Q_enc   =    ∮ D'·ds'

-- Tma de Divergencia
∮ D'·ds'   =   ∫ ∇·D' dv
    Q = ∫ q_v dv
    ∇·D' = q_v

  --  Puntual
    D' = ur' · Q / 4π r²
  --  Lineal
    D' = uR' · q_l / 2π R
  --  Planal
    D' = ud' · q_s / 2

-- Momento dipolar electrico
p' = q·'d

P' = χe·ε0·E'
   χe = εr - 1
  q_ps = P'·un'  -- Densidad Superficial de polarizacion
  q_pv = -∇·P'  --  Volumetrica
  Q_ps =  ∫ q_ps ds;  Q_pv =  ∫ q_pv dv; 
  Q = Q_ps + Q_pv = 0
   
-- Electric Field in Medium
E0: Initial Electric field        
  E0 =causa> E_reactivo      
  E0 –> E_total    
  E = E0 + E_reactivo
--- En conductores
E_reactivo = – E0 => E  = 0
--- En Materiales 
 εr = E0 / E        ε = εr ε0      E_tangencial = en ambos medios      ( 'D2 – 'D1 ) · '𝒶² = - qs
Eout * sen( θout) = Ein * sen( θin)        
εout *  Eout * cos( θout) = εin * Ein * cos( θin)
  tan( θout ) /  tan( θin )  = εout / εin

```




#### Potencial Electrico y energia potencial electrostatica
```Ada
-- Potencial electrico , 
'E   =   -∇V   =   -'grad(V)   =   -dV/dr
V_AB   =   – ∫<B,A> 'E·'dl
  ---- Campo escalar continuo
  ---- E va de potenciales mayores a menores

V = ∑Vi --Superposicion

-- de carga puntual respecto a V(infinito)=0
V = k Q / r     [volt] 

-- diferencial de potencial
dV = k dQ / r    -- r = p-p0
   = dQ/4π·ε·r
V = k ∫ q_x/r  dx
 
-- de momento dipolar electrico
V = 'p·'ur k / r²
  -- 'p = q·'d


-- Potencial desde el campo electrico
V(A)-V(B) = V_AB 
   = -∫<B,A> E dr

Energia_potencial = q V

-- Energia Electrostatica
we = 'E·'D /2 = εE² /2 [J/m3]  -- Densidad de @
We = ∫∫∫ we dv [J]
We = C·V² /2 

-- Energia Potencial 
dE_p= K Q dq /r  = Q dV
```




#### Electric Work 
```Ada
-- Work  
F_q= –∇·W_e
  -- The elementary work dW that is done by the electric field E in moving a charge q by a displacement dl under the influence of the force Fe is equal
 dW = 'F_e⋅'dl  = q 'E⋅'dl  =  q_v V dʋ³ / 2  =  ∇·'D·Volt dʋ³ / 2  =  'D·'E dʋ³ / 2  =  εE2 dʋ³ / 2
--   Work to move charge from p1 to p2
  W/q = - ∫<p1,p2>'E⋅'dl    [J/C o Volt]    = ∫p1p2  ∇V⋅dℓ     =V2–V1 
 W1,2= K·Q q (1/r2 − 1/r1)    =q(K·Q/r2 − K·Q/r1)    =q(ɸ2−ɸ1)    =q(V2–V1)    =U2− U1


dW = 'F·'dl
'F = ∇W
W = Q·(V_B - V_A)   
  = Q·ΔV
  = ∫ F'·dl'
  = Δ·Ec
V(r') = V0 + Q / 4π ε0 r  
V_AB = -V_BA
--  Poisson
∇²V = - q_v / ε

F_em = q(E+ ν×B) 
F_m = ∫ I dl' × B'
F1' = (μ·I1·I2/4π) ∫∫ dl1×dl2×ur'/r² ; r=r21

Electric Potential
ɸ = K·Q/r    ɸ_∞ = 0        W_1,∞= q ɸ1 = U1 = q E r    W_∞1 = − W_1∞     E = V/d
```





#### Conductores
```Ada
qsuperficial=∀q    Esuperficial=qs/ε normal a la superficie     Einterior=0
--  La carga de un conductor se situa en la frontera del medio conductor q_vin = 0
--  El campo electrico en el interior se anula Ein = 0
--  El potencial en el interior es igual al de la superficie
--  En la superficie el campo electrico es normal a la superficie y modulo E = q_s / ε_ext
```




#### Current Induction
```
u' = -er/m  ·E'
```




##### Resistencia de un conductor
```
--  Resistencia
R = length / σ_resistivity·Surf
 = l / σS

 = V/I
 = -∫<L> 'E·'dl 
 / ∫<S> 'J·'ds 
 = -∫<L> 'E·'dl 
 /  σ ∫<S> 'J·'ds 

Flujo en alambre
J dʋ³ = J 𝒮 dℓ = Idℓ


Displacement current
  when a current flows in the circuit, a magnetic field is generated between the capacitor plates
𝒿ds=∂D/∂t.

--  Conductance
G = 1/R 

-- Densidad de Potencia
P = ∫<v>  'E·'J dv [W]  = I²R   = V·I
```




##### Condensador
```Ada
C   =   Q / V   =   ∫<S> 'D·'ds / -∫<L> 'E·'dl
  C = ε S / d    ; ∇·J' = 0
 Energia Almacenada: WE  =  C·V**2 /2  =   Q**2/C·2   =   Q*V/2
-- Condensador cambiado:
C=Q/V=εSurf/dist=εrC0    
Q1=Q2 := V2=V1/εr , E2=E1/εr 
V2=V1 :=εrQ1=Q2 , V2=V1  

```



#Magnetostatics
#### Magnetic Intensity H and Density B
```Ada
∇·'B = 0   ∇×H' = J'
H    [A/m]   
μ    [H/m]
B    [T]

B = μH

Φ(B) = 0        -- ∮B'·ds'
--  Ampere  -- Stokes
Ω(H)   =   I_enc   =   ∮H'·dl'   =   ∫'J·'ds


-- Potencial Vectorial Magnetico
∇×A = B
∇×∇×A = μJ     -- ∇(∇·A) - ∇²A 
∇²A = -μJ      -- We set ∇(∇·A) = 0

A' = (μ/4π) · I ∫ dl'/R   = (μ/4π) ·∫ J'/R dv  
   --  B' = (μ/4π) · I ∮ ∇×(dl'/R) 
   --  ∇×(dl'/R)  = dl'×ur' / R2

-- Flujo Magnetico [Wb]
Φ(B) = 0        -- ∫B'·ds' 
Ψ(B) = Ω(A)     -- ∫∇×A'·ds' = ∮A'·dl' 



-- Biot Savant
H = ∮<Loop>dH
dH' = I dl'×uR' / 4π R²
    = I dl'× R' / 4π R³
B'   =  κm q  'ʋel¹ × 'ρ /|ρ³|    
dB  =   κm I dℓ × ρ/ |ρ³|   =   κm I sin α  dℓ × ρ/ |ρ³|  
--  ρ is the vector directed from the wire segment to the observation point dℓ’ is a vector of magnitude dℓ that has the direction of the current   


--  Espira centrada en z
H' = 'uz  μ·I r_esp² /( z² + r_esp²)**(3/2)
--  Campo Solenoidez
B_in=µ n_esp I  'uz
--  Hilo en el plano a R radial
H' = uφ' I / 4π R [cos(α+) - cos(α-)]
-- Hilo infinito
  H' = uφ' I / 2π·R  
  --  A de hilo de Alambre    
  A = κm I ∮∂𝒜² 1/ρ_I ⋅'dℓ
--  Campo de un Cable
B(r) = 'uφ (senθ2-senθ1)µ I /4πr 



--  Plano Inf
H'  = κ'×R' /2


--Torque = momento
τ' = r' × F' = m'×B'

-- Momento dipolar magnetico
m' = I·S_area·un'
 'A = μ 'm×'ur / 4π·r²

B = (m·μ0/4π·r³) (2·cos(θ)ur' + senθ uθ' )  --  Dipolo magnetico

B = μH
m' = χm·H'
μr = 1+χm
μ = μ0·μr

```













#### Magnetic Density   [Tesla]
```Ada
B  =   µH   =   µ0 ('H+'M)
--  Flujo Magnetico
Ψ(B)   =   ∫ B' · ds'   =   ∫ ∇×A' · ds'   =   ∮ A' · dl' 
   ---   Inducción Magnética
 B    ∇·B=0    ∮<∂𝒱³> 'B⋅'d𝒶² = 0
-- Campo Magnético: H     
∮H·dℓ = I    ∇×H= 𝒿

-- Ampere
 I_T   =   ∮ 'H·'dl     =   ∮ 'B·'dl /µ
∇×B  =   µJ    
∮B·dℓ = µ I   
B=(µ/4π)∮<∂C> I /r**2 dℓ 'uθ
 
-- Biot Savart
'dB = (µ0/4π) I 'dl×'r / r³  = µ I· 'dℓ×'r /4π·r^3



--- Campos B usuales
----  cable infinito a distancia r
'B(r) = 'uφ µ I / 2π r
----  cable finito
'B(r) = 'uφ (sinα1-sinα2) µ I / 2π r
----  Espira
'B(z) = 'uz µ I ( a²/ (a²+z²)^(3/2)
--  Solenoide inf
'B = uz' n µ I 
```

# Electrodinamica
#### ΕM Force
```Ada
--  Lorentz: 
F= Q( E +𝓋el×B )

--  Fuerza Magnética
Fm   =   Q·(𝓋el×B)   =   I(ℓ×B)    
dFm  =   I(dℓ×B)sobre un hilo de corriente


Ε = -N dΦm/dt
∇×E ~= - dB/dt
Ω(E) = -Ψ(Bº) = d(-Ψ(B))/dt
V = Π(E) + Fem
Fem =  -d(Ψ(B))/dt

∇×Em = ∇×(u'×B')
∇×E ~= - dB/dt + ∇×(u'×B')
-- FUerza Electromotriz
emf = -dΦm/dt [V]
-- Flujo Magnetico
 Φm = ∫'B·'dA 

-- Fuerza sobre una carga en campo EM
'F = q('E+'ν×'B) [N]
'dF = I('dl×'B)  --Sobre un diferencial de longitud con corriente

-- Fuerza electromotriz cinetica
Fem = Ω('ν×'B)·'dl

--Moving Particle In B Field
  Radius = mass vel / q B         ω_ciclotr = q B/ mass

```

#### Magnetizacion
```Ada
-- momento dipolar magn
'm = I·'S [A·m2]
'M = 𝛴'm / 𝜐ol
'M = χm 'H [A/m] --Imanacion
---   Corrientes de magnetización 
𝒿m = M×n    Jm = ∇×M


'H = 'B/μ0  - 'M
'H = 'B/μ


B=µH=µ0µrH=µ0(M+H)= µ0 (1+𝜒m) H = µ0 H + µ0 𝜒m H     B=B0+Breact    µ0=4πE-7[N/A2]      κm0 = µ0 / 4π     κm= B/B0    M=𝜒m    H    µ= µ0 µr =µ0(1+𝜒m)     κm=µr 


'J = ∇×'H
Ω(H) = I   -- ∮'H·'dl 
∮H×dℓ=I     dH=(Iℓ×r)/4πr3    ∮∂𝒜² B⋅dℓ =  µ I     ∮∂𝒜² H⋅dℓ= µ ∫𝒜² J⋅d𝒶² = I    


µ = µ0 (1+ χm) 
  µr = 1+ χm = µ/µ0
-- χm : susceptibilidad magnetica
---  Diamagnetico µr <= 1
---  Paramagnetico µr >= 1
--- Ferromagnetico  µr >> 1


'Jsm = 'M × 'n -- COrriente superficial de magn
'Jvm = ∇×'M  -- COrriente volum de magn



-- Energia magnetostatica
wh = µ H²/2 = 'B·'H/2 =  B²/2µ    -- densidad ...
Wh = ∫∫∫ wh dv


--  Potencial Magnético:    
∇×A = B   ∮A·dℓ=ΦB
∇²'A=–µ'J               'A=  –µ/4π  ∫'J/|r|dr    'A= κm  ∫𝒱³  J / ρ_I  dʋ³
   ---   Vector de Magnetizacion  
   dA = κm 'M×'r/r²  dʋ³


--  Flujo Magnético 
Ψ=B·Surf     Φ=∮B·dSurf    dΦ=B·dSurf = ∇ × A ·dSurf = A⋅dℓ 

--  Magnetic Mediums     
∮∂𝒜² B⋅dℓ = µ  (Imacro+Imicro)    Imicro=∮∂𝒜² M⋅dℓ    ∮∂𝒜² (B/µ0−M)⋅dℓ=Imacro

--  Densidad de Corriente de Magnetizacion   
∇ × B= µ0( J + Jm)= µ0( J + ∇ × M)  ∇ × ( B/ µ0 – M) = J 

--  Intensidad de campo Magnético  
H = B/ µ0 – M        ∇ × H=J    ∮∂𝒜² H⋅dℓ = I     𝞨(H)= I

 κm:  ≤ 1 Diamagnético    ≥ 1 Paramagnético  >> 1 Ferromagnético

-- Statics
∇×E = 0    ∇·D = qv    ∇·B = 0    ∇×H = J

```

###  Electrodinámica clásica
```Ada
ℰmf    =–Φ(B)’ = – ∂ΦB/∂t  = ∇ × E 
ℰmf = ∫ <L> 'vel × 'B dℓ= – ∂Φ(B)/∂t  = – ∂'B·'S/∂t  
Φ(B)='B·'𝒜²  
--  loop with inductance L carrying a current I is  penetrated by its own magnetic flux 
Φ(B)= L I     ℰmf= – ∂Φ(B)/∂t =– ∂ L I/∂t =−(d L/dt I+ L d I/dt)
Magnetic FIeld Energy    dW= I dΦ(B)’ = L I dI’ 

--  Poynting
'S = 'E×'H
'D=ε'E        'H='B/µ

```



### Maxwell
```Ada
∇·'D = q_v      -- Gauss
∇·B = 0        -- monopolos
∇×E = - Bº     -- Lenz-Faraday
∇×H = J + Dº   -- Ampere Maxwell
  ∇·J = -q_vº
  A_H =–1/4π  ∫(J/|r|)dr
  E =–∇V–A’

∮'D·'ds = Q
∮B·ds = 0
∮E·dl = -∫ ∂B/∂t ·ds  = -∂ ∫B·ds /∂t
∮H·dl = ∫( J + ∂D/∂t )·ds

Φ(E) = Q
Φ(B) = 0
Θ(E) = Ψ(Bº)
Θ(H) = Ψ(J+Dº)

Id = ∫ Jd ds 
   = ∫ Dº ds
F' = q(E+ ν×B)
∇²V = - q_v / ε

-- Fasorial
∇·E = q_v/ε   
∇·H = 0       
∇×E = -jωμ H
∇×H = J + jωε E
  -- Diferencial
  ∇×B = μJ + εμ ∂E/∂t
```

#### Condiciones de contorno
```Ada
'n·('D1 - 'D2) = q_s
'n×('E1 - 'E2) = 0
'n·('B1 - 'B2) = 0
'n×('H1 - 'H2) = 'Js

Et,in=Et,out    Dn,in=Dn,out
n×(H_out–H_in)=𝒿 =H_out_tang–H_in_tang    n·(B_out–B_in)=0        Bn_out=Bn_in 
Ht1-Ht2=𝒿s    Bn1=Bn2    Et1=Et2        Dn1=Dn2

```
****


####  Onda Planas
```Ada
--  Periodo
T=2π/ω     
--  Longitud de Onda 
λ=𝓋·T=2π/𝓀    =𝓋/ƒ    
--  Número de onda 
𝓀=ω/𝓋  𝛽 =2𝜋/𝜆    
--  𝓋elocidad del medio =
c=1/√εµ=ω/𝓀    
--  Impedancia intrinsica: 
η=√µ/ε]  η0=120π

--En Medios Sin Pérdidas
E(r,t)= E0 cos(ωt–'𝓀·'r +φ) ê
H(r,t)= 𝓀 /η × E    E= η H(r) ×  𝓀 

--  En Medios Con Pérdidas 
ε_c=ε(1-𝓳σ/ωε)=ε(1-𝓳 tan δ)
E'(r',t)= E0 e(–'a·'r) cos(ωt–𝓀·r +φ) ê
H'(r',t)= E0/|η|  e(–'a·'r) cos(ωt–'𝓀·'r –φ) ê’
   γ=a+𝓳𝓀=𝓳ω√µεc     η=√µ/εc 

--- Dieléctrico
 𝓀=ω√µεc      a=σ/2 ·√µ/ε
--- Conductor 
a=𝓀=√ωµσ/2       η=(1+𝓳)a/σ
```

### Polarización
```Ada
Los Campos eléctrico y magnético de una onda son perpendiculares al vector de propagación.
𝒦·E(r,t,)=0    𝒦·H(r,t)=0
Uso de Base ortogonal.
𝓀·e1=0    𝓀·e2=0    e1·e2=0 
𝓀×e1=e2    e1×e2=𝓀    e2×𝓀=e1
E(r,t)= E01 cos(ωt–𝓀·r +φ1) e1
    +E02 cos(ωt–𝓀·r +φ2) e2
Fasorial:
E(r)=     (  E01 e(𝓳φ1) e1 +E02 e(𝓳φ2) e2 ) e(–𝓳𝓀·r )
E(r)=     Ec e(–𝓳𝓀·r )
Ç=E01 e(𝓳φ1)     𝓅=E02/E01        Δφ=φ2–φ1
E(r)=     Ç(  e1 +𝓅 e(𝓳Δφ) e2 ) e(–𝓳𝓀·r )
    Ec=     Ç(  e1 +𝓅 e(𝓳Δφ) e2 ) 
    Ec=     Er+Ei𝓳
H(r)= 𝓀 /η × E
    H(r)= Ç/η (  e2 +𝓅 e(𝓳Δφ) e1 ) e(–𝓳𝓀·r )
        Hc= Ç/η (  e2 +𝓅 e(𝓳Δφ) e1 )
Δφ>0: Dextrogira  Δφ<0: Levogira  
𝓅=0 OR 𝓅=∞ OR Δφ=0 OR Δφ=土π
    Polarización Lineal
𝓅=1 AND Δφ=土π/2
    Polarización Circular
𝓅=else AND Δφ=土π/2
    Polarización Elíptica 
𝓅=else AND Δφ=else
    Polarización Elíptica Girada 
Er=0 or Ei=0 or Ei∥Er
    Polarización Lineal
|Er|=|Ei| and  Ei∥Er
    Polarización Circular
|Er|≠|Ei| and  Ei∦Er
    Polarización Elíptica
(Er×Ei)·𝓀<0        Dextrogira
(Er×Ei)·𝓀>0        Levogira
```
### Flujo de potencial
```Ada
Flujo de Potencial
Vector de Poynting S=E×H
Representa el flujo de potencia por unidad de área y de tiempo. Indica la dirección de propagación de la energía de la onda.
Flujo de vector de poynting en una superficie
∫S ·ds = -d/dt ∫wem+ σ E2  dv
wem=(ε E2 + µH2)
Densidad de potencia media. Irradiancia 
〈S〉=Re{E×H}/2 [W/m2]
Campo Electromagnetico
F=Q( E +𝓋el×B )
L=E +𝓋el×B
∮∂𝒜² L⋅dℓ =  ∫𝒜 E ⋅ d𝒶²  +  ∮∂𝒜² 𝓋el×B ⋅dℓ 
∮∂𝒜² L⋅dℓ =   ∫𝒜 - ∂B/∂t⋅ d𝒶²   +  ∮∂𝒜² 𝓋el×B ⋅dℓ 
∮∂𝒜² L⋅dℓ =  - ∂ΦB/∂t  +  ∮∂𝒜²  𝓋el×B ⋅dℓ 
∂D/∂t : Densidad de corriente de desplazamiento
Potenciales
E = –∇V – ∂A/∂t
0 = –∇·A + µε ∂V/∂t
∇²A – µε ∂A/∂t = – µJ 
∇²V – µε ∂V/∂t = – qv/ε
Potencial Espaciotiempo
V(r,t)= K ∫𝒱³ qv (t-r/c)/ r dʋ³
A(r,t)= K ∫𝒱³ J(t-r/c)/ r dʋ³
c=1/√εµ    c0=1/√ε0µ0 =3ᴇ8
```
*****
### Ondas Planas en Cambios de Medios
```Ada
Incidencia sobre Conductores
Normal
 Ein(r) =E0,in y e(–𝓳𝓀·z )
 Erflx(r)=E0,in -y e(𝓳𝓀·z )
Incidencia sobre Dieléctricos
Normal
 Ein(r)  =E0,in y e(–𝓳𝓀·z )
 Erflx(r)=E0,rflx -y e(𝓳𝓀·z )
 Etrns(r)=E0,trns  y e(𝓳𝓀·z )
Hin(r)= E0,in /η1 -x e(–𝓳𝓀1·z )
η1=√µ1/ε1          𝓀1=ω√µ1ε1           E0,rflx=E0,inρ         E0,rflx=E0,in𝜏
Coef Reflex        Coef Transm
ρ=(η2-η1)/(η1+η2)    𝜏=2η2/(η1+η2)        1+ρ=𝜏        1-ρ=𝜏 η1/η2
Medios Magnéticos η=n Indice de refraccion
Reflectividad R=|ρ|2        Transmitividad T=|𝜏|2 η1/η2        R+T=1
Incidencia sobre Conductores
Oblicua
𝓀in   =𝓀(sinθy +cosθz )
 𝓀rflx=𝓀(sinθy –cosθz )
θin=θrflx
Incidencia sobre Dieléctricos
Oblicua
 Ein(r)  =E0,in  e(–𝓳𝓀·u )
 Erflx(r)=E0,rflx e(–𝓳𝓀·u )
 Etrns(r)=E0,trns e(–𝓳𝓀·u )
𝓀in   =𝓀1(sinθiny +cosθinz )
 𝓀rflx=𝓀1(sinθrflxy –cosθrflxz )
𝓀trns=𝓀2(sinθtry+cosθtrz) Transmitida=Refractada 
θin=θrflx
𝓀1sinθin=𝓀2sinθtr    n1sinθin=n2sinθtr
Ángulo de Brewster Solo hay onda incidente y transmitida
θinB=arctan n2/n1
Ángulo Crítico Reflexión total
θinC=arcsin n2/n1

A∠θ: Wave formula: Amplitude A and angle θ
   A cos (θ)   or   A exp (i θ)
   θ = 𝓀x            : Wavelength
   θ = 𝓀(x - ʋ¹t)  : con (-) va hacia ʋ¹[x›
   θ = (𝓀x - 𝜔t) 

Electromgn dependiente Armonico
E(ℛ³,t)= ∑ E(ℛ³) exp(𝐢𝜔t)
          ℰ’ :=E’∠𝜔t

∇ × ℰ’  = - 𝐢 𝜔 μ ℋ’
∇ × ℋ ‘= J” + 𝐢 𝜔 ε ℰ’
∇ · ℰ’ = ρ / ε
∇ · ℋ’ = 0

Standing Wave

Ondas planas  en medios sin perdidas(𝜎=0)
ℰ’ (r’,t)= [ʋ¹› E₀ ∠𝜔t - 𝛽’·r’+𝜑   
ℋ’= [𝓀›/𝜂 × ℰ’
    ℰ’= 𝜂ℋ’×[𝓀› ’
E’ y H’ perpendiculares y se encuentran en fase
Velocidad de fase Vf= 𝜔/𝛽  (c en el vacio)
Impedancia intrinseca 𝜂=√(μ/ε) (120𝜋 Ohms)



Ondas planas en medios con perdidas(𝜎/=0)
εⁱ=ε0(1-𝐢𝜎/𝜔ε)=ε0(1-𝐢 tan𝛿)
E’ y H’ desfasados
ℰ’ (r’,t)= [ʋ¹› E₀ exp(-𝛼’·r’) ∠𝜔t - 𝛽’·r’+𝜑   
ℋ’ (r’,t)= [ʋ¹› E₀/𝜂 exp(-𝛼’·r’) ∠𝜔t - 𝛽’·r’-𝜑ⁿ   
constante de propagacion 𝛾=𝛼+𝐢𝛽=𝐢𝜔√(μεⁱ)
impedancia intrinseca es compleja 𝜂=√(μ/ε)

Buen Dielectrico
  𝛽=𝜔√(με)
  𝛼=(𝜎/2) √(μ/ε)
Buen conductor 𝜎/𝜔ε >>1
  𝛼=𝛽=√(𝜔μ𝜎/2)
  𝜂=(1+𝐢) 𝛼 / 𝜎
Polarizacion
 ℰ’ (r’,t)= [e₁› E₀₁ ∠𝜔t - 𝓀’·r’+𝜑₁ 
              +[e₂› E₀₂ ∠𝜔t - 𝓀’·r’+𝜑₂
   p= E₀₂/E₀₁
   𝛥𝜑=𝜑₂-𝜑₁
Polarizacion lineal:
  p=0 en [e₁›  or  p=∞ en [e₂› or 𝛥𝜑=0 or 𝛥𝜑=π
Polarizacion circular
  p=1𝛥𝜑=0 or 𝛥𝜑=±π/2
Polarizacion Eliptica
  resto
A izquierdas
  𝛥𝜑<0
A derechas
  𝛥𝜑>0

Ec=C([e₁›+[e₂›p∠𝛥𝜑)
   con C = E₀₁∠𝛥𝜑
  Hc=(C/𝜂)([e₁›-[e₂›p∠𝛥𝜑)




Flujo de Potencia 

S’=E’×H’
〈S’〉= Re(ℰ’×ℋ’)/2





Ondas planas en cambios de medios
     ↑y   |z→
x↙

Incidencia normal sobre conductores perfectos
Ei : E incidente
 Ei’(r’) = E₀i [y› exp (- 𝐢 𝓀 z)
 Hi’(r’) = E₀i / 𝜂 [z›×[y› exp (- 𝐢 𝓀 z)
          = - E₀i / 𝜂 [x› exp (- 𝐢 𝓀 z)
La onda reflejada se propaga en la dirección opuesta a la onda incidente
 Er’(r’) = - E₀i [y› exp ( 𝐢 𝓀 z)
 Hr’(r’) = E₀i / 𝜂 [x› exp (𝐢 𝓀 z)

Incidencia normal sobre dielectricos
Ei : E incidente
 Ei’(r’) = E₀i [y› exp (- 𝐢 𝓀₁ z)
 Hi’(r’) = - E₀i / 𝜂₁ [x› exp (- 𝐢 𝓀₁ z)
     𝜂₁=√(μ/ε)
     𝓀₁=𝜔√(με)
La onda reflejada se propaga en la dirección opuesta a la onda incidente
 Er’(r’) = - E₀r  [y› exp ( 𝐢 𝓀₁ z)
 Hr’(r’) = E₀r / 𝜂₁ [x› exp (𝐢 𝓀₁ z)
Onda Transmitida
 Et’(r’) = E₀t  [y› exp ( 𝐢 𝓀₂ z)
 Hr’(r’) = E₀r / 𝜂₂ [x› exp (𝐢 𝓀₁ z)

E₀r=  𝝔  E₀i
E₀t=  𝝉  E₀i
𝝔 coeficiente de reflexion
  = 𝜂₂-𝜂₁ / 𝜂₂+𝜂₁
𝝉 coeficiente de transmision
  = 2𝜂₂ / 𝜂₂+𝜂₁

1+𝝔=𝝉  1-𝝔=𝝉 ( 𝜂₁ / 𝜂₂)

 En medios no magneticos 𝜂₁->> n₁
n indices de refraccion √εr
 𝝔= n₂-n₁ / n₂+n₁
 𝝉 = 2 n₂ / n₂+n₁

Reflectividad R=|𝝔|² 
Transmitividad T=|𝝉|² ( 𝜂₁ / 𝜂₂)
  R+T=1



Incidencia oblicua sobre conductores perfectos
𝓀i’=𝓀(sin θi [y› + cos θi [z› )
𝓀r’=𝓀(sin θr [y› - cos θr [z› )
   con θi = θr
Incidencia oblicua sobre dielectricos
Ei’=  E₀i’  exp (- 𝐢 𝓀₁ (sin θi y + cos θi z))
Er’=  E₀r’  exp (- 𝐢 𝓀₁ (sin θr y - cos θr z))
Et’=  E₀t’  exp (- 𝐢 𝓀₂ (sin θt y + cos θt z))
   con θi = θr
   con 𝓀₁ sinθi = 𝓀₂sin θt
   con n₁ sinθi = n₂ sin θt

Onda incidente con polarizacion lineal
…

Angulo de Brewster
  Solo onda incidente y transmitida
  θiB= arctan (n2/n1) 



y1= y0 ∠sin (𝓀x - 𝜔t)  ,  [x›
y2= y0 ∠sin (𝓀x + 𝜔t) , [-x›
y=y1+y2= 2 y0 ∠sin(𝓀x) cos(𝜔t)    ↟↡↟↡
   nodes: n 𝜆/2; 


∇² 𝓥 - (𝐢 𝜔)² ε μ 𝓥  = - ρ / ε
𝓀= 𝜔 √με  
   = 𝜔 / c
   = 2𝜋 𝑓 / c
   = 2𝜋 / 𝜆
∇² 𝓐’+ 𝓀²𝓐’= - μ 𝓙’

d𝓥(R)= k   ρ∠𝓀R  /R  dʋ³
d𝓐’(R)= κ   𝓙’∠𝓀R  /R  dʋ³

ℰ’ = - ∇𝓥- 𝐢 𝜔𝓐’
𝓑’= ∇ × 𝓐’

c² ∇²E’ = ∂E’/∂t
c² ∇²H’ = ∂H’/∂t
∇²E’ = -𝓀² E’
∇²H = -𝓀² H’




Ondas Planas
 medios sin perdidas
  ∇²E’ + 𝓀² E’= 0
      (∇² + 𝓀²) Ex= 0
      (∂²/∂x² + ∂²/∂y² + ∂²/∂z² + 𝓀²) Ex = 0

```
***
### Guías de ondas
```Ada
Transmisión de ondas EM confinadas entre 2 puntos. Se emplean frecuencias de 300MHz-300GHz
Solo se propagan: 
    Ondas TE
    Ondas TM
Rectangulares
Estudio de modos (conjunto de ondas electromagnéticas que se pueden propagar por una guía de ondas). 
Ez=0
Modos TE: 
Ez(x,y)=0
Hz(x,y)= X(x)+Y(y)
X(x)=A sen(kx x) + B cos(kx x)
Y(x)=C sen(ky y) + D cos(ky y)
Hz(x,y)= H0 cos( mπ/a x ) cos(nπ/b y)
kx= m∏/a x     ky= n∏/b y
 Modos TM: 
Hz(x,y)=0
Ez(x,y)= E0 sen( kx x ) cos(ky y)
kx= mπ/a x     ky= nπ/b y
Dispersión de la guía
ßmn=√[k2–kx2–ky2]= 
      =√[ω2µε–(mπ/a)2–(nπ/b)2]
Si ßmn  Real: La onda se propaga
    Complejo: La onda es evanescente (se disipa)
    Cero= Límite de propagación
Frecuencia de corte: frecuencia mínima a la que ß pasa a ser imaginario y el modo no se propaga
ƒc mn= 1/2√µε[m2/a2+n2/b2] 1/2
Longitud de onda guiada
λg mn =2π/ßmn = λmedio / √1–(ƒc/f)2]
Velocidad de Fase
𝓋g=𝓋/√1-(ƒc/ƒ)2    𝓋=c/√εr
Modo Fundamental Dominante     menor fc
La frecuencia de corte se propaga en TE10
a≥b
Atenuación 
a=aconduct +adielect
adielect min=σR / 2√1-(fc/f)2=ε’’/ε’ 27.27/λ λg/λ
 Modos TM
Rs=√ πµε/σ
ac min=(2Rs/a b  η √1-(fc/f)2)· (m2b3 + n2a3)/(m2b2+n2a2)
 Modos TE


```






*****
#### Figuras comunes
```Ada
L_circunferencia = 2πr
L_arco = θR
A_circulo = πr²
A_arco = θr²/2
V_esfera = 4πr³/3
A_esfera = 4πr²
V_cilindro = πr²h
A_lat_cilindro = 2πrh

-- Integracion en un disco mazizo
∫∫<S> f(r) dS = ∫ f(r)·2πr dr
-- Integracion en un cilindro mazizo
∫∫∫<v> f(r) dV = ∫ f(r)·2πr·h· dr
-- Integracion en una esfera maziza
∫∫∫<v> f(r) dV = ∫ f(r)·4πr² dr

∫<L>dl = L
∫∫<S> ds = S
∫∫∫<V> dv = V
```

#### Trigonometria circular
```Ada
h /| s
∠θ_|
 c

sen θ = s/h
cos θ = c/h
tng θ  = s/c  = senθ / cosθ

csc θ = 1/senθ = h/s 

sec θ = 1/cosθ = h/c
ctg θ = 1/tgθ  = c/s = cosθ/senθ = 1/tngθ
h² = c² + s²
cos²θ + sen²θ = 1

Anglº | Rad | sen A | cos A | tg A
0º    | 0   | 0     | 1     | 0
30º   | π/6 | 1/2   | √3/2  | √3/3 
45º   | π/4 | √2/2  | √2/2  | 1 
60º   | π/3 | √3/2  | 1/2   | √3
90º   | π/2 | 1     | 0     | inf
120º  | 2π/3| √3/2  | -1/2  | -√3
180º  | π   | 0     | -1    | 0

\  | -A  |A+90º|A+180º|90º-A|180º-A|A+270º|A-270º|
sen|-senA| cosA|-senA |cosA | senA |-cosA |-cosA
cos| cosA|-senA|-cosA |senA |-cosA | senA |-senA
tng|-tngA|-ctgA| tngA |ctgA |-tgA  |-ctgA | ctgA

sen(A+B) = senA cosB + cosA senB
cos(A+B) = cosA cosB - senA senB
sen(A-B) = senA cosB - cosA senB
cos(A-B) = cosA cosB + senA senB
sen 2A = 2 senA cosA
cos 2A = cos²A-sen²A
sen² A/2 = (1-cosA)/2 
cos² A/2 = (1+cosA)/2 
e(iA) = cosA + jsenA
e(-iA)= cosA - jsenA
 cos A = (e(iA) + e(-iA)) /2
 sin A = (e(iA) - e(-iA))/2j
 2 cosA=e(𝓳A)+e(–𝓳A)    
 2𝓳 senA=e(𝓳A)–e(–𝓳A)

senAsenB = ( cos(A-B) - cos(A+B) )/2
cosAcosB = ( cos(A-B) + cos(A+B) )/2
senAcosB = ( sen(A-B) + sen(A+B) )/2

senA + senB = 2 sen( (A+B)/2 ) cos( (A-B) /2 )
senA - senB = 2 cos( (A+B)/2 ) sen( (A-B) /2 )
cosA + cosB = 2 cos( (A+B)/2 ) cos( (A-B) /2 )
cosA - cosB = 2 sen( (A+B)/2 ) sen( (A-B) /2 )
```

# Vectors
```Ada
'A = A â          A=|A|        â=A/A
A'-B'=De A' a B'
c·'A= â (cA)
'A·'B= A B cos∡AB
'A×'B= A B sin∡AB n
'A·'A= A²
('A+'B)²=A²+B²–2·'A·'B
A'·B'=B'·A'
cos∡AB= 'B·'A /AB
'A·('B+'C)='A·'B+'A·'C
'A×'B = –'B×'A
'A×('B+'C)='A×'B+'A×'C
'A·('B×'C)='B·('C×'A)='C·('A×'B)
'A×('B×'C)='B('A·'C)–'C('A·'B)
Flujo: dΨ = 'A·d'Surf
dΦ='A·d'∂Vol

Campos:
Escalares: U (t,x,y,z)
Vectoriales: V :=[Vx (t,x,y,z)
                 ,Vy (t,x,y,z)
                 ,Vz (t,x,y,z) ]


```


### Vactorial calculus
```Ada

P'  
  = x·ux + y·uy + z·uz
  = ρ·uρ + φ·uφ + z·uz
  = r·ur + θ·uθ + φ·uφ


 Diferencial de linea  
dl'
   = dx·ux + 𝑑y·uy + dz·uz = (dx,dy,dz)
   = (dρ, ρ·dφ, dz)
   = (dr, r·dθ, r·sin(θ)·dφ )

 Diferencial de superficie  

dS  
   = us · (dydz,dxdz,dxdy)
   = us · (ρ·dφ·dz, dρ·d𝑧, ρ·dφ·dz)
   = us · (r²·sinθ·dθ·dφ, r·sinθ·dφ·dr, r·dr·dθ )

 Diferencial de volumen  
dv
   =  dxdydz
   =  ρ·dρ·dφ·dz
   =  r²·sinθ·d𝑟·dθ·dφ

 Cambio de coordenadas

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
[Vθ]  = [-cos(θ)cos(φ),  cos(θ)sen(φ),  -sen(θ)]*[Vy]
[Vφ]    [      -sen(φ),        cos(φ),        0]*[Vz]

ur =  cosθ·uz + sinθ·uρ   
uθ = -sinθ·uz + cosθ·uρ
uρ =  cosθ·uθ + sinθ·ur 
   =  cosφ·ux + sinφ·uy 
uφ = -sinφ·ux + cosφ·uy
ux =  cosφ·uρ - sinφ·uφ 
uy =  sinφ·uρ + cosφ·uφ 
uz =  cosθ·ur - sinθ·uφ 

 x = ρ·cosφ
 y = ρ·sinφ
 z = r·cosθ     
 ρ = r·sinθ  = √(x²+y²)
 θ = cos⁻¹(z/r) =  arcos(z/r)
 φ = tg⁻¹(y/x)  =  arctg(y/x)  = x ∡ y 
 r = |(x,y,z)|  =  √(x²+y²+z²) = √(ρ²+𝑧²)

d' = p1' - p0'   
d  = |p1' - p0'|    
d² = |p1' - p0'|² 
   = (x1-x0)² + (y1-y0)² + (z1-z0)²
   =  ρ1² + ρ0² -2·ρ0·ρ1·cos(φ1-φ0) + (z1-z0)²
    = r1² + r0² - 2·r1·r0·cos(θ1)cos(00) - 2·r1·r0·sen(θ1)sen(00)cos(φ1-φ0)


dU= ∇U · dℓ
∇ = (∂/h1∂u1, ∂/h2∂u2 , ∂/h3∂u3)
grad U = 𐊼U
    = (∂U/∂x , ∂U/∂y , ∂U/∂z)
    = (∂U/∂ρ , 1/ρ·∂U/∂φ , ∂U/∂z)
    = (∂U/∂r , 1/r·∂U/∂θ , 1/r·senθ ·∂U/∂φ)

div V = 𐊼·V
    = ∂Vx/∂x+∂Vy/∂y+∂Vz/∂z
=  1/ρ·∂(ρVρ)/∂ρ +1/ρ·∂Vφ/∂φ +∂Vz/∂z)
    = 1/r2·∂(r2 Vr)/∂r + 1/r senθ ·∂(senθ Aθ  )/∂θ + 1/r·senθ ·∂Vφ/∂φ
    =1/h1*h2*h3(∂(V1h2h3/∂u1, ∂h1V2h3/∂u2 , ∂h1h2V3/∂u3)
𝒜→0∮∂𝒜² V⋅dℓ
curl V = 𐊼×V =(∂Vz/∂y–∂Vy/∂z)x+(∂Vx/∂z–∂Vz/∂x)y+(∂Vy/∂x–∂Vx/∂y)z







Lap U = div( grad U) =∇2U= ∂2U/∂x2+∂2U/∂y2+∂2U/∂z2
𐊼·V>0 Fuente 𐊼·V<0 Sumidero

T. Stokes: ∫Superf 𐊼×V ·ds =∮მSuperf V ·dℓ
T. Divergencia: ∫Volm 𐊼·V dv =∮მSVolm V·ds 
Circulación ᛗF=F·ℒ    ᛥF=∮მSuperf F·dℓ
𐊼×𐊼U=0    If ∇×V =0 => V=-∇U    
𐊼·(𐊼×V)=0      ∇·Vb = 0 =>Vb=∇×Va
Rotacional = 0 : 𐊼×V=0
    ᛥF = 0 : Conservativo
Solenoidal: 𐊼·V=0
∫𝒜² ∇ × ∇U ·d𝒶² =∮∂𝒜²  ∇U⋅dℓ’=∮𝒞 dU=0

Flujo de V
 abierto:   𝛙:= V·𝒮²= V𝒮² cos𝛂
 cerrado:  𝚽:= ∮∂𝒱³ V⋅d𝒶²
Circulacion de V
 abierta  𝚼:= V·ℒ
 cerrada 𝞨:= ∮∂𝒜² V⋅dℓ

Teorema de la Divergencia (Gauss)
∫𝒱³ ∇·V dʋ³=∮∂𝒱³ V⋅d𝒶²  = 𝚽(V)
∫𝒱³ div(V) dʋ³=∮∂𝒱³ V⋅d𝒶² 

Teorema de Stokes
∫𝒜² ∇×V d𝒶² =∮∂𝒜² V⋅dℓ = 𝞨(V)
  =0 => Superficie cerrada

Gauss
∮(∂𝒱³) E’⋅d𝒶²’=∫(𝒱³) ∇⋅E’ dʋ³

    div(E’)=∂Ex/∂x+∂Ey/∂y+∂Ez/∂z=∇⋅E
    
    ∇⋅E’=ρ/ε
    ∮(ℒ) E’⋅dℓ’=0; ∇×E’=0
    ∇×E =| ijk ∇x∇y∇z ExEyEz |
             =i(∇yEz−∇zEy)+j(∇zEx−∇xEz)+k(∇xEy−∇yEx)
             = i(∂Ez/∂y−∂Ey/∂z)+j(∂Ex/∂z−∂Ez/∂x)+k(∂Ey/∂x−∂Ex/∂y)
             =0
Laplacian
    div(E’)=−div(grad V )=∇⋅(∇V)=∇² V
Poisson
    ∇² V= - ρ / ε
Laplace (Espacio Libre)
    ∇² V = 0




```