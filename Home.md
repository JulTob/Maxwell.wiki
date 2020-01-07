# Campos Electromagnéticos

###  Carga  `[Coulomb] = [C]`
```Ada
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
J' = I â   = dI/ds un'  = q_v 'ν  [A/m²]  -- 'ν :νelocity
J = I 𝒜² = Nq  qe-  ʋ¹     = 𝟈 ʋ¹    = 𝞼 E            –∇·J= d𝟈/d𝓉   [A/m3]
  -- Eq de Continuidad 
  ∇·J' =  - ∂ q_v /∂t
  --  Conductividad
  J' = σ E'
--  Densidad superficial de corriente
 𝒿 = I  / L    L    = d I /dℓ  ℓ 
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
Ω(H) = I_enc    -- ∮H'·dl' 
     = ∫'J·'ds


-- Potencial Vectorial Magnetico
∇×A = B
∇×∇×A = μJ     -- ∇(∇·A) - ∇²A 
∇²A = -μJ      -- We set ∇(∇·A) = 0

A' = (μ/4π) · I ∫ dl'/R
   = (μ/4π) ·∫ J'/R dv  
   --  B' = (μ/4π) · I ∮ ∇×(dl'/R) 
   --  ∇×(dl'/R)  = dl'×ur' / R2

-- Flujo Magnetico [Wb]
Φ(B) = 0        -- ∫B'·ds' 
Ψ(B) = Ω(A)     -- ∫∇×A'·ds' = ∮A'·dl' 



-- Biot Savant
H=∮<Loop>dH
dH' = I dl'×uR' / 4π R²
    = I dl'× R' / 4π R³

-- Espira centrada en z
H' = 'uz  μ·I r_esp² /2( z² + r_esp²)**(3/2)
--  Hilo en el plano a R radial
H' = uφ' I / 4π R [cos(α+) - cos(α-)]
-- Hilo infinito
H' = uφ' I / 2π R  
--  Plano Inf
H'  = κ'×R' /2


--Torque = momento
τ' = r' × F' = m'×B'

-- Momento dipolar magnetico
m = I·S_area·un'
 'A = μ 'm×'ur / 4π·r²

B = (m·μ0/4π·r³) (2·cos(θ)ur' + senθ uθ' )  --  Dipolo magnetico

B = μH
m' = χm·H'
μr = 1+χm
μ = μ0·μr

```













#### Magnetic Density
```Ada
B    [Tesla]
    = µH
    = µ0 ('H+'M)
--  Flujo Magnetico
Ψ = ∫ B' · ds' 
  = ∫ ∇×A' · ds' 
  = ∮ A' · dl' 
-- Ampere
 I_T = ∮ 'H·'dl
     = ∮ 'B·'dl /µ
-- Biot Savart
'dB = (µ0/4π) I 'dl×'r / r³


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
```

#### Magnetizacion
```Ada
-- momento dipolar magn
'm = I·'s [A·m2]
'M = χm 'H [A/m] --Imanacion
'H = 'B/μ0  - 'M
'H = 'B/μ

'J = ∇×'H
Ω(H) = I   -- ∮'H·'dl 


µ = µ0 (1+ χm) 
  µr = 1+ χm = µ/µ0
-- χm : susceptibilidad magnetica
---  Diamagnetico µr <= 1
---  Paramagnetico µr >= 1
--- Ferromagnetico  µr >> 1


'Jsm = 'M × 'n -- COrriente superficial de magn
'Jvm = ∇×'M  -- COrriente volum de magn



-- Energia magnetostatica
wh = µ H²/2 = 'B·'H/2 =  B²/2µ 
Wh = ∫∫∫ wh dv
```





### Maxwell
```Ada
∇·'D = q_v      -- Gauss
∇·B = 0        -- monopolos
∇×E = - Bº     -- Lenz-Faraday
∇×H = J + Dº   -- Ampere Maxwell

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

### Vactorial algebra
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

```