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
Dfase= - pi/2 
Circular levogira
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
  Δφ = 30º
return eliptica dextrogira
```
```Ada
E(y,z) = [(2|30º  ûx + 2|π/2·ûy ] e(-j20·pi·(z/3))  [V/m]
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