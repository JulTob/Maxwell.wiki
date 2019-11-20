```math
cil : ( r ,a , z)
∇ ⨯ E = - mu 2H / 2t
      = -jw mu H
∇ ⨯ H = eps E' = jw eps E

jw eps E_r = (1/r) 2 Hz / 2a   
           + j b H_a


jw eps E_a = - 2 Hz / 2r 
           -j b H_r

jw eps E_z = (1/r) 2 Hz / 2a   
           + j b H_a

/-----------------------------------------
- jw mu H_r = (1/r) d E_z / da   + jbE_a
jw eps E_a = - diff(E_z,a) - j b H_r
\-----------------------------------------
 

/===================================               
E_r = (-j / k_c^2) 
     *[ (w mu/r) (d Hz /da) 
        + b dE_z / da        ]
 
E_a = (-j / k_c^2) 
     * [ (w mu) (d Hz /da) 
         - (b/r) dE_z / da   ]

Hr = (j / k_c^2) 
     *[ (w eps/r) (d Ez /da) 
        - b dH_z / dr        ]
Ha = (-j / k_c^2) 
     *[ (mu/r) (d Hz /dr) 
        - w eps dE_z / da        ]
\===================================
```