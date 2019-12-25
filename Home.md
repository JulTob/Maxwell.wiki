# Campos Electromagnéticos

####   Carga  `[Coulomb] = [C]`
```math
q 
e⁻ = -1.6 E–19 [C]
q_v = -e·N
```


####   Densidad de Carga
dq = ρ<sub>v</sub> dv
   = ρ<sub>s</sub> ds 
   = ρ<sub>ℓ</sub> dℓ

𝑑𝑄 = 𝑞ₗ 𝑑𝑙 = 𝑞ₐ 𝑑𝑎 = 𝑞ᵥ 𝑑𝓋

#### Corriente `[C/s=Amp]`
```Ada
dq = I dt  
I = dq/dt  = Q·
```

#### Current Density [A/m2]
```
J' = I â
   = dI/ds un'
   = q_v· ν'   -- νelocity
-- Eq de Continuidad
∇·J' =  - ∂ q_v /∂t
--  Conductividad
J' = σ E'
```

#### Electric Work 
```Ada
W = Q·(V_B - V_A)   
  = ∫ F'·dl'
V(r') = V0 + Q / 4π ε0 r  
V_AB = -V_BA
--  Poisson
∇²V = - q_v / ε0
```
#### Fuerza de Coulomb
```Ada
Fc' = k q1·q2 (r1'-r0') / |r1'-r0'|**3
```

#### Electric Intensity
```Ada
E    [V/m]
E' = F'/q
E = V/dist
E' = -∇V

--  de Punto
    dE' = [ q / 4π·ε0·r**2  ]·dr'
--  de Hilo
    dE' = [ q_l / 2π·ε0·ρ  ]·dρ'

--  Stokes
∮E'·dl' = 0 = ∫ ∇×E' ·ds'
  ∇×E' = 0
```
#### Electric Density
```Ada
D'    [C/m2]
    =ε E'
--  Permitividad del Medio
ε = ε_0·ε_rel
--  Flujo
Φ = Q_enc = ∮ D'·ds'
  -- Tma de Divergencia
  ∮ D'·ds' = ∫ ∇·D' dv
  Q = ∫ q_v dv
    ∇·D' = q_v
--  Puntual
D' = ur' · Q / 4π r²
--  Lineal
D' = uR' · q_l / 2π R
--  Planal
D' = ud' · q_s / 2
```
#### Current Induction
```
u' = -er/m  ·E'
```
##### Resistencia de un conductor
```
R = length / σ_resistivity·Surf
```
##### Condensador
```
C = Q / V
```

#### Magnetic Intensity
```Ada
H    [A/m]
-- Biot_Savant
dH' = I dl'×uR' / 4π R²
   = I dl'×R' / 4π R³
```
#### Magnetic Density
B    [Tesl]
    =µH
#### Velocidad de la Luz
c=3E8
#### Permeabilidad del vacío
µ0=4πE–7
#### Permitividad del vacío
ε0=1/36π E–9  ≅8.854 E–12

c=1/√ε0·µ0 =3ᴇ8

### Maxwell
```math
∇·D = q_v
∇·B = 0
∇×E = - B'
∇×H = J + D'
```


