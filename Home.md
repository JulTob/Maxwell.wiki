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
```Ada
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
  = Q·ΔV
  = ∫ F'·dl'
  = Δ·Ec
V(r') = V0 + Q / 4π ε0 r  
V_AB = -V_BA
--  Poisson
∇²V = - q_v / ε0

F_em = q(E+ ν×B)
F_m = ∫ I dl' × B'
F1' = (μ·I1·I2/4π) ∫∫ dl1×dl2×ur'/r² ; r=r21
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

P' = χe·ε0·E'
   χe = εr - 1
  q_ps = P'·un'  -- Densidad Superficial de polarizacion
  q_pv = -∇·P'  --  Volumetrica
  Q_ps =  ∫ q_ps ds;  Q_pv =  ∫ q_pv dv; Q = Q_ps + Q_pv = 0
   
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
```Ada
C = Q / V
C = ε dS / dl    ; ∇·J' = 0
```










#### Magnetic Intensity
```Ada
H    [A/m]
--  Ampere
∮H'·dl' = I_enc
-- Stokes
I_enc = ∮H'·dl' = ∫ J' ds
∇×H' = J'

-- Biot Savant
dH' = I dl'×uR' / 4π R²
   = I dl'×R' / 4π R³
--  Hilo en R radial
H' = uφ' I / 4π R [cos(α+) - cos(α-)]
-- Hilo infinito
H' = uφ' I / 2π R  
--  Plano Inf
H'  = κ'×R' /2

--Torque = momento
τ' = r' × F' = m'×B'
-- Momento dipolar magnetico
m = I·S_area·un'

-- Potencial Vectorial Magnetico
A' = (μ/4π) · I ∫ dl'/R
B = (m·μ0/4π·r³) (2·cos(θ)ur' + senθ uθ'

m' = χm·H'
B = μH
μr = 1+χm
μ = μ0·μr

```













#### Magnetic Density
```Ada
B    [Tesl]
    =µH
--  Flujo Magnetico
Ψ = ∫ B' · ds' 
  = ∫ ∇×A' · ds' 
  = ∮ A' · dl' 
```

#### Εm FOrce
```Ada
Ε = -N dΦm/dt
∇×E ~= - dB/dt
∇×Em = ∇×(u'×B')
∇×E ~= - dB/dt + ∇×(u'×B')
```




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
∇×E = - Bº
∇×H = J + Dº

∮D·ds = Q
∮B·ds = 0
∮E·dl = -∂ ∫B·ds /∂t = -∂ ∫B·ds /∂t
∮H·dl = ∫( J + ∂D/∂t )·ds

Φ(E) = Q
Φ(B) = 0
Θ(E) = Ψ(Bº)
Θ(H) = Ψ(J+Dº)

Id = ∫ Jd ds 
   = ∫ Dº ds
F' = q(E+ ν×B)
```


