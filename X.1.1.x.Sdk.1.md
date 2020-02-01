# Example 1.1
```Ada
A' = 10 ux' - 4 uy' + 6 uz'
B' = 2 ux' + uy'

a) Component of A' along uy'
Ay = A'·uy' = -4

b) The magnitude of
3'A - B 
= 3( 10 ux' - 4 uy' + 6 uz') - ( 2 ux' + uy')
= 30 ux' - 12 uy' + 18 uz'  - ( 2 ux' + uy')
= 28 ux' - 11 uy' + 18 uz'
Magnitude: sqrt( 28**2 + (-13)**2 + 18**2 ) 
= sqrt(1277)
= 35.74

c) C' = A' + 2·B' unitary vector
C' =(10,-4,6)+(4,2,0) = (14,-2,6)
uc' = (14,-2,6)/sqrt(236)
=(14,-2,6)/15.36
= 0.91 ux' - 0.13 uy' + 0.39 uz'
```
# Practice Excercise 1.1
```Ada
A' = ux' + 3 uz'
B' = 5 ux' + 2 uy' - 6 uz'

a) |A'+B'|
=|(6,2,-3)|
=sqrt(36+4+9) 
=sqrt(49)
=7

b) 5'A-'B
= (0, -2, 21)

c) Component of A' on uy'
A'·uy' = 0

d) Unit vector parallel to 3'A+'B
D' = 3'A+'B 
= (3,0,9)+(5,2,-6)
= (8,2,3) 
D = sqrt(64+4+9) 
= 8.77{0.912201, 0.22805, 0.342075}
ud' = (0.912201, 0.22805, 0.342075)
```

# Examples 1.2
```Ada
Points P and Q are located at (0,2,4) and (-3,1,5)
a) Position Vector P
P' = 2'uy + 4'uz
b) Distance Vector from P to Q
D' = Q'-P' = -3'ux - 1'uy + uz'
c) distance betwen P and Q
D = |(-3,-1,1)| = sqrt(9+1+1) = 3.317
d) A vector parallel to PQ' with magnitude 10
10'uD = 10(-3,-1,1)/ 3.317 
=(-9.045,-3.015,3.015)
```

# Practice Excercise 1.2
```Ada
Given points   
P(1,-3,5)
Q(2,4,6)
R(0,3,8)
a) vector
P' = 'ux -3'uy + 5'uz
R' =      3'uy + 8'uz
b) distance QR
QR' = (-2,-1,2)
```

# Example 1.3 
A river flows southeast at 10km/hr and a boat flows upon it with its bow pointed in the direction of travel.
A man walks upon the deck at 2km/h in a direction to the right and perpendicular to the direction of the boat's movement.
Find the velocity of the man with respect to the earth.
```python
// Velocity of the boat
vb = 10 'ut
// man's relative velocity
vm = 2 'up // up = ut[+90º]
// total velocity
v = sqrt( 100 + 4) = 10.19
uv' = ut[+11º]


```

# Example 1.4
```Ada
A := 3'ax + 4'ay + 'az
B := 2'ay        -5'az
--  Find the angle between A and B
-- The angle can be found by using either dot product or cross product.
A·B = (3,4,1)·(0,2,-5) = 0+8-5
    = 3
|A| = sqrt( 3**2 + 4**2 + 1**2) = sqrt(26)
|B| = sqrt( 0**2 + 2**2 + (-5)**2 = sqrt(29)
cos_Angl = A·B/|A||B| = 3 / sqrt(26*29)
    = 0.1092
angle = 83.73º
-- Alternatively
AxB = (-20-2,0+15,6-0)
  =(-22,15,6)
|AxB| = sqrt(745)
sin_angle = |AxB| / |A||B| = 0.994
angle = asin(0.994) 
  = 83.73º
```
# Practice 1.4
```Ada
A = 'ax -3'az
and
B = 5'ax+2'ay+6'az
then find angle
angle := 
   acos( 
     |A·B| -- |(5,0,18)| 
     / 
        |A|*|B|  --sqrt(10)*sqrt(65)
   = 120.6º
```
# Example 1.5
```Ada
P = (2,-1,2)
Q = (2,0,-1)
R = (2,-3,1)
then 
(P+Q) x (P-Q)
  = p x (P-Q) + Q x(P-Q)
  = PxP - PxQ + QxP - QxQ 
  = 0 +QxP + QxP - 0
  = 2 QxP
  = 2 · (1-0,4+2,0+2)
  = (2,12,4)
Q·RxP=(2,-1,2)·(3,4,6) = 6-4+12=14
P·(QxR) 
  = Q·(RxP = 14
sin_angleQR =
  |QxR| / |Q||R| =
  |(5,2,-4)| / |(2,-1,2)||(2,-3,1)|
  sqrt(45) / sqrt(9*14) 
 = 0.5976
Px(QxR) = (2,0,-1)x(5,2,-4)
  =(2,3,4)
-- Unit vector perpendicular to Q and R
QxR =(5,2,-4)
u = (5,2,-4)/sqrt(45)
  = (0.74,0.29,-0.59)
P_q = |P| cos(angl(Q,R)) uQ
    = P·uQ  uQ
    = (P·Q)Q /Q**2
    =2(2,-1,2) / 9
    =(0.4', -0.2',0.4')
```

# Practice Excercise 1.5
```
E =      + 3'ay  + 4'az
F = 4'ax - 10'ay + 5'az
begin
--  Component E along F
E·af 'af =
 = (-30+20)(4,-10,5)/(16+100+25)
 = -10(3,-10,5)/141  
 = {-0.212766, 0.70922, -0.35461}
-- Unit vector perpendicular to E and F
ExF = ux'(15+40)+uy'(16)+uz'(-12)
    =(55,16,12)
u'g = (11/sqrt(137), 16/(5 sqrt(137)), -12/(5 sqrt(137)))
    = {0.939793, 0.273394, -0.205046}
```

# Example 1.6
```Ada
-- Derive the Cosine formula
A**2 = B**2 + C**2 - 2·B·C·cos(angl_A)

triangle := "
a _______C______ b
  \            /
    \        /
    B \    / A  
        \/
         c
"
--  A + B + C = 0
-- A = - 8 -C
--   A**2 = (B+C)(B+C) = B**2 + C**2 + 2 B·C
       = B**2 + C**2 - 2 B C cos a
-- a is the angle between b and c
```
```Ada
The area of the triangle is half of the cross product
|AxB|/2  = |BxC|/2 = |CxA|/2
A·B·sin(c) = B·C·sin(a) = C·A·sin(b)
-- Diviing throgh ABC
sin(a) / A
=
sin(b) / B
=
sin(c) / C
```