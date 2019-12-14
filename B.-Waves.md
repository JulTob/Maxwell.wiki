# Ondas
Función que varía en el espacio y el tiempo
```math
Periodo
T = 2π / ω

Longitud de onda
λ = v · T
  = 2π /β 

Numero de onda
β = ω / v

Velocidad del medio
v = 1/√με

```

# Ondas planas en medios sin perdidas
```math
Campo Electrico:
E(r,t) = u' E_0 cos(ωt - β'·r' + φ)
Campo Magnetico
H' = ( k^ / η ) × E'
    H' = η H' × k^

E y H de ondas planas uniformes son perpendiculares y en fase.

Velocidad de fase:
Vf = ω/β 
  en el vacio: c = 3E8 m/s

Impedancia intrinseca:
η = √(μ/ε) 
  en el vacio = 120πΩ
```


### Ecuación de onda
#### Potenciales retardados
```math
∇²𝕍 + εμ 𝕍" = - 𝑞ᵥ/ε
∇²𝔸⃗ - εμ 𝔸⃗" = - μ𝕛⃗ 

𝔸⃗ = (1/4πε) ∫ᵥ 𝑞ᵥ(t-r/c) / r 𝑑𝓋
𝕍 = (𝛍/4π) ∫ᵥ 𝕛⃗(t-r/c) / r 𝑑𝓋
c: vel de la luz
```

# Ondas planas en medios con perdidas
La permitividad es compleja
```
ℇ_c = ε ( 1 - ⅈ σ/ωε )
    = ε (  1 - ⅈ tan(δ))
```
EN un medio con perdidas, las ondas se atenúan y los campos E y H están desfasados.   

EL campo electrico viene dado por 
```
   E(r,t) = E0 e(- a'r') cos(ωt - β'·r' + φ ) u'
   H(r,t) = (E0/|η|) · e(-a'r') cos(ωt - β'·r' - Φn ) u_t'
```
La constante de propagación viene dada por
```
γ = α + ⅈβ
  = ⅈω√(μ*ℇ_c)
```
La impedancia intrinseca es compleja 
```
η = √(μ/ℇ_c)
```
## Buen Dieléctrico
```
β = ω √(μ*ε)
α = (σ/2) √(μ/ε)
```
## Buen conductor
```
α = β = √(ω*μ*σ/2)
η = (1 + ⅈ)α/σ
```

# Flujo de Potencia
```
S' = E'×H'
⟨S'⟩ = Re{E'×H'*}/2