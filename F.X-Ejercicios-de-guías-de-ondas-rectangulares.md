#### Una guia de ondas rectangular con dimensiones
a = 2.3 cm   
b = 1.0 cm   
está rellena con un medio de   
εr = 2.25   
μr = 1   

a) Modo : TM(1,1)
```Ada 
-- h ?  ( valor característico ) --
h = sqrt(
        (m·π / a)² + (n·π / b)² 
    ) [m⁻¹]
return h = 342,6 

-- f_corte? --
f_c = ( 1 / 2√με )
    * sqrt[ m²/a² + n²/b²]
    = 10,9 [GHz]

-- Longitud de onda ? λc --
λC = 2π / h
   = 0.0183 [m]
```




b) Si la frecuencia de operación es un 15% mayor que la frecuencia de corte.   
Suρ =poner que la guía de onda no tiene perdidas para los modos de propagación.   
Calcular :

```Ada
TM: 
Z
β
```



2. Una onda TE(1,0) a 10GHz se propaga en una guía de ondas rectangular con dimensiones internas
a = 1.5 cm   
b = 0.6 cm   
Rellena con polietileno
εr = 2.25   
μr = 1     
Determine:   
```Ada
--  constante de fase?
--  Longitud de onda de la guía?
--  La velocidad de fase?
-- La impedancia de la onda?
```

3. Una guía de ondas rectangular de 5cmx2cm rellena de aire tiene 0.8m de longitud y debe suministrar 1.2kW a una carga adaptada a 4.5GHz.   
Suponga que la cte de atenuación es de 0.05 dB/m y calcule:
a) La potencia media de entrada requerida para la guía de onda.   
b) Cantidad total de potencia disipada en las paredes de la guía.   
c) Elvalor máximo de la intensidad eléctrica dentro de la guía.


### Guia de onda rectangular
```Ada
Medio => Aire;
a => 5 cm = 0.05 [m]
b => 2 cm = 0.02 [m]
longitud => 0.8 [m]
suministro => 1.2 [kW] = 1200 [W]
f_carga => 4.5 GHz = 4.5E9 [Hz]
cte_atenuacion = 0.05 dB/m
--- potencia media de entrada ? ---
  -- fc de modo dominante --
  fc10 := c/2a  -- Solo en este modo
          = 3E8 /2·0.05 
          = 3E9 
          = 3 [GHz]
  -- Los siguientes odos que siguen al fundamental son el TE01 y el TE20 
  fc01 = (1/ 2√μºεº )
       * sqrt( 0 + 1/0.02²)
       = 7.5 [GHz]
  fc20 = 6 [GHz]
-- Para que un modo se propague f>fc. Luego solo se propagan a 4.5GHZ el modo TE10
-- Pasamos la cte de atenuación a Np/m --
  1 Np/m = 8.686 dB/m
 cte_a = 5.75E-3 Np/m

P_entrada = P_carga · e(2·cte_a·long)
          = 1200·e(2·5.75E-3·0.8)
          =1211W

-- Potencia disipada? --
P_entrada - P_carga = 1211 - 1200 = 11 [W]


-- Valor máximo de la intensidad del campo electrico dentro de la guía 
  --- Las  expresiones fasoriales de las componentes de los campos transversales para el modo TE01 pueden escribirse a partir de: 
Ey = (ωμa / π ) H0 sen(x·π/a) sen(ωt - z·β10)
Hx = (-β10^a / π ) H0 sen(x·π/a) sen(ωt - z·β10)
Eyº = E0 sen(x·π/a)
Hxº = - (E0/η0)· sen(x·π/a) 
      · √(1 - (fc/f)² )
η0 = √ μ0/ε0
---  Puesto que los campos máximos ocurren en el extremo de entrada:
P_ent = (-1/2) *
      ∫<0,b> ∫<0,a> 
        Eyº·Hxº 
      dx dy
    = E0²·a·b / 4η0 
    · √(1 - (fc/f)² )
|P_in| = E0² · 5E-2 · 2.5E-2 / 4·120·π
        · √(1 - (3/4.5)² )
>> E0 = 444_283 V/m

```






### T7.X3
```Ada
--  Banda de utilización
σ := 6.17E7
a := 0.86 mm
b := 0.43 mm

-- Solo se propaga en el modo dominante => Monomodal a>b
--  El modo dominante de una guía rectangular es el TE10, el superior es el TE01

fc
   := ( 1 / 2π √με) 
    * √( (m/a)² + (n/b)² ;
fc_TE10 
   := ( 1 / 2π √μºεº) 
      * √( (1/a)² + (0/b)² ;
    := 1.74E11 ; 
fc_TE01 
   := ( 1 / 2π √μºεº) ;
    :=   3.48E11 ; 
```

 

### T7.X4
```Ada
--   Guia cuadrada axa :{x,y}
E_z 
   := sen( x· m·π/a)
        * sen( y· n·π/a)
    + C· sen( y· n·π/a)
        * sen( y· m·π/a)

```