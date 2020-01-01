Vector Genérico
```
P' = ρ uρ' + φ 'uφ + z uz'

ρ = 0 .. ∞
φ = 0..π

x = ρ cosφ
y = ρ sinφ

ρ = √ x²+y²
φ = atan(y/x)

∇U = ∂ρ(U) uρ' +  ∂φ(U) uφ'/ρ +  ∂z(U) uz'
∇·V' =  ∂ρ( ρ Vρ) /ρ 
     +  ∂φ(Vφ) /ρ 
     +  ∂z(Vz)

∇xV' = 1/ρ (
          [∂ρ(ρVφ) - ∂φ(Vρ)]z> +  
          ρ·[∂z(Vx) - ∂ρ(Vz)]φ> +
          [∂φ(Vz) - ∂z(Vφ)]ρ>


∇²U = ∂²x(U) +  ∂²y(U) +  ∂²z(U)
dl = dρ 'uρ + ρ dφ 'uφ + dz 'uz
ds = ρ dρ dφ uz = dρ uφ dz = uρ ρ dφ dz
dv = ρ  dρdφdz
