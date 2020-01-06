##### Dos compañeros desean transmitir una señal-onda de comunicación de `60Hz` a traves de un grueso cable de `100m de longitud` (`σ=5.8E7 S/m`,`μ = μº`)
¿Les hubiera resultado m'as r'apido y eficaz comunicarse a gritos?   
`V_sonido(aire) = 340[m/s]
```Ada
dp = 1 / sqrt( 
         πr μº σ f )
   = 8.53E-3
-- Con una velocidad 
νf = ω/ B     -- B =  λ = 1/dp
   = 2πf/ (1/dp)
   = 3.21[m/s]
return "Sí, en este caso la velocidad del sonido es mayor a la de la señal en el medio."
```
***
```Ada
--  Ejercicio de Clase
Onda Plana E~ = E·ŷ
frecuencia: 100[Mhz]
Direccion de propagacion: + ^x 
Modulo: E := 6E-3 [V/m]
   begin
χ = 2π/λ = ( 2π/c )·f = 2π/3
~Ex -- ?
   = Ex e(-jkx) ŷ = 6 e(-j· 2π/3 ·x) E-3 ŷ
~Ex_reflejada  -- ?
   = Ex e(+jkx) ŷ = 6 e(+j· 2π/3 ·x) E-3 ŷ
'Ex('r,t)  -- ?
   = Re{ ~E·e(-jωt)} = 6·cos(ωt- 2π·x/3)  E-3 ŷ
-- Total  E
E  = Ei + Er = 2j·6E-3·sen(2π·x/3);
H  -- ?
  := ^k/η × 'Ei = (1/120π)·6E-3 · e(-j·2π·x/3) ẑ
S -- ?
 := 'E×'H  -- Vector de Poynting
 <S> = (1/2) * Re{'E×'H * }  -- Energia


```
***
```Ada
Problema 3
H’= 10 sen (𝛽x + 𝜔t) [z›
𝑓=30 KHz
𝜔=2𝜋𝑓
𝛽=𝜔√με =2𝜋𝑓/c √(μr εr)

```


***
### p1.E6
Si tuviera que utilizar una onda EM para transmitir la mayor cantidad de información posible ¿Cuál elegirías?   
1. Onda cero 98.0 MHz.
2. Onda de TV VHF 00 MHz
3. Haz de láser rojo.
1. **Haz láser azul.**