# Penetración de onda
> Una capa de pintura de Plata tiene un grosor de   
> `0.1mm`   
>  si queremos aislar la de señal del interior, ¿es suficiente?
```Ada
--- Grosor
d := 0,1
--- Resistividad de plata [Ag]
σ[Ag] := 3x10[7] s/m

distancia_de_penetración := 
   1/
   / √ π ƒ σ μº
 =
  1/√(π·f·3*10^7·10^9)

freq_limite = 1.06103 E-9
```
## Aisla para frecuencias superiores a 1.06 E-9, ~1 nano-Hertz

> ### Una onda de alta frecuencia incide sobre tierra humeda
```Ada
σ = 1 E-2
ε_tierra = 10

Es conductor si 
σ >> ωε
y aislante si
σ << ωε

0.01 ~ ω 10
ω ~ 0.001 
-- Frontera de comportamiento