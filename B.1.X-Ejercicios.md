9. Dónde es mayor el campo de visión (ángulo total) para un submarinista que desde el
agua (índice de refracción es 1.33) mira de forma perpendicular hacia la superficie,   
a) En el agua   
**b) En el aire**   
c) Es igual en ambos medios   
d) No es posible tener campo de visión desde el agua pues todos los rayos se reflejan
en la superficie    

10. En una interfaz entre el aire (n = 1) y un vidrio (n = 1,5)...   
a) Existe un ángulo de Brewster y un ángulo crítico en ambos sentidos.   
b) Solo existe ángulo de Brewster en un sentido pero ángulo crítico en ambos
sentidos.   
c) Hay ángulo de Brewster en ambos sentidos pero solo hay ángulo crítico
cuando la onda incide desde el lado del aire.   
**d) Hay ángulo de Brewster en ambos sentidos pero solo hay ángulo crítico**
**cuando la onda incide desde el lado del vidrio.**   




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