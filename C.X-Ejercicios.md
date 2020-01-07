```Ada
E' = (–'ux–2√3'uy+√3'uz) · e(-𝓳0.04π(√3x-2y-3z))
Lineal
```

```Ada
E(r,t) = 3 sen(wt -Bz) ê1 
       + 6 sen(wt -Bz + 75º) ê2
-- ? --
p = 6/3
Δφ = 75º
return "Elíptica Dextrógira"
```
```Ada
Ey' (x,t) = 0.4 cos(3πE7(t-x/c) )
Ez' (x,t) = 0.4 sen(3πE7(t-x/c) )
          = 0.4 cos(3πE7(t-x/c) - π/2 )
-- ? --
p = 0.4 / 0.4 = 1
Dfase= - pi/2 = -90º
return "Circular levogira"
```


```Ada
E(x,y) = [ (2-j)ûx - (2-j)ûy ] e(-jxy/sqrt(2))  [V/m]
-- C(ê1 + p{Δφ}ê2)
  = (2-j)[ ûx - ûy]
  p = 1
  Δφ = π
return Lineal Dextrogira
```


```Ada
E(y,z) =(1+j) [ ûy + ûz ] e(-j20·pi·(y-z))  [V/m]
-- C(ê1 + p{Δφ}ê2)
  p = 1
  Δφ = 0
return Lineal Dextrogira
```


```Ada
E(y,z) = [(√3+j)  ûx + 2j·ûy ] e(-j20·pi·(z/3))  [V/m]
-- C(ê1 + p{Δφ}ê2)
  p = √[(√3^2)+1^2]/√[2^2] =  √[(3)+1]/2 = 2/2 = 1 
  Δφ = 30º = 2π/3
return "eliptica dextrogira"
```


```Ada
E(y,z) = [(2{30º}  ûx + 2{π/2}·ûy ] e(-j20·pi·(z/3))  [V/m]
-- C(ê1 + p{Δφ}ê2)
  p = 1
  Δφ = 60º
return circular dextrogira
```


```Ada
Eº(z,t) = 3·sen(ωt-βz)·6·sen(ωt-βz+75º) [V/m]
 p = 6/3 = 2
 Δφ = 75º
 return Eliptica
```


```Ada
Eº(y,z) = (1+j)(uy+uz)e·(-j20π(y-z) [V/m]
 p = 1
 Δφ = 0
return Lineal
```


```Ada
Eº(x,y) = [(2-j) ux - (2-j) uy] e(-j(x+y)/√2) [V/m]
 p = 1
 Δφ = 180º
return Lineal
```


```Ada
E~(y,z)= (1+𝓳)(y+z)e(-𝓳20π(y-z))
    Ec=C(       e1 +𝓅 e(𝓳Δφ) e2 ) 
    𝓅=1    Δφ=0
    Lineal

```

```Ada
Ey(x,t)= 0,4 cos (3π107(t-x/c) )
Ez(x,t)= 0,4 sen  (3π107(t-x/c) ) = 0,4 cos (3π107(t-x/c) –90º)
Ec=C(       e1 +𝓅 e(𝓳Δφ) e2 ) 
𝓅=1 Δφ=-90º  
    Circular Levogira
E~(z)= (√3+𝓳)x+2𝓳z)e(-𝓳20πz/3)
    Ec=C(       𝓅 e(𝓳Δφ)  e1 +e2 ) 
    𝓅=(√3+𝓳)/2𝓳=1∡2π/3     Δφ=2π/3
    Elíptica Dextrógira
E~(r)= E0 e(𝓳π)(x+𝓳y)e(-𝓳kz))
    Ec=C(       ê1 +𝓅 e(𝓳Δφ) ê2 ) 
    𝓅=1    Δφ=90º
    Circular dextrogira
E(r,t)= A[('x+'y)·cos(wt –1/√2 k(x-y)+π/4) + 'z cos(wt –1/√2 k(x-y)+π/4) ]
    Ec=C(       ê1 +𝓅 e(𝓳Δφ) ê2 ) 
    𝓅=1/2    Δφ=0º
return "Lineal"

E(r,t)= A[(x+y)/√2cos(wt –1/√2 k(x-y)+π/4) + z sen(wt –1/√2 k(x-y)+π/4) ]
    sen(wt –1/√2 k(x-y)+π/4)= cos(* +90º)= cos* · 1
    Ec=C(       ê1 +𝓅 e(𝓳Δφ) ê2 ) 
    𝓅=1    Δφ=90º
return "Circular dextrogira";

E~(x,y)= ((2–𝓳)·'ux–(2–𝓳)·'uy)e(-𝓳(x+y)/√2)
    Ec=C(       ê1 +𝓅 e(𝓳Δφ) ê2 ) 
    𝓅=1    Δφ=180º
return    "Lineal";


```
```Ada
'H=('ux(√3+𝓳)+'uy(1–𝓳√3))e(-𝓳·10πz)
   C( ê1 +𝓅 e(𝓳·Δφ) ê2 ) 
    𝓅=1    Δφ=90º
    "Circular"
```
```Ada
E=√2(2√3-j)(x-y)-z(4–𝓳2√3))e-𝓳√2(x+y)/2
         C(ê1 +𝓅 e(𝓳·Δφ) ê2 ) 
   𝓅=13.5    Δφ=56º
   "Elíptica"
```