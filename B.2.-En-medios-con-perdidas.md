# Ondas planas en medios con perdidas


La permitividad es compleja
```
ε_c = ε ( 1 - j σ/ωε )
    = ε ( 1 - j tan(δ))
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