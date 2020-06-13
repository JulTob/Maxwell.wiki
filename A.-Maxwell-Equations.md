# Campos estáticos 
Los campos **estáticos** son **_independientes_**
```Python 
𝛁⋅D = qᵥ

𝛁×E = 0

𝛁⋅B = 0

𝛁×H = J

```

***
# Campos Dinámicos

♻️ Los campos son interdependientes. Se producen entre ellos.  

```python
𝛁·𝔼⃗ = qᵥ /𝛆₀  
   𝛁·𝔻⃗ = qᵥ

𝛁·𝔹⃗ = 0
   𝔹⃗ = ∇⨯𝔸⃗

𝛁⨯𝔼⃗ = - 𝔹⃗˙
    = - ∂ₜ𝔹⃗

𝛁⨯ℍ⃗ = 𝕁⃗ + 𝔻⃗˙ 
    = 𝕁⃗ + ∂ₜ𝔻⃗

𝕛⃗ = σ 𝔼⃗ 
```

### Potencial 
```math
𝔼⃗ = -∇𝕍 - ∂ₜ𝔸⃗
∇𝔸⃗ = 0

∇²𝔸⃗ = - 𝛍 𝕛⃗

𝔸⃗(r)=  (𝛍₀/4π) ∫ᵥ ( 𝕛⃗ / 𝑟 ) 𝑑𝑟
```



### Fasoriales
```math
E(r',t) = E cos wt 
        = Re{ E(r) · e(jwt)}

q_v(r',t) = q_0 cos(wt)
         = Re{q_v(r) · e(jwt) · e(jφ)}
∇⨯E' = -jµw H'
∇⨯H' = J' + jw ε E'   
∇·E' = q_v / ε
∇·H' = 0
```


# Lightspeed FOrmula
```python
∇⨯H' = µJ' + ∂ₜE' /c²
```
