# Reynolds Number Calculation and Type of Flow
**Quick Information:** Reynolds number is used to determine whether the flow inside the pipe is laminar, turbulent or in between (transition). The formula of Reynolds Number for a normal cylindrical pipe is
```math
\LARGE \mathrm{Re} = \frac{\rho v D}{\mu}
```

where
- $`\Large {\rho}`$ represents density of the flowing fluid (unit = $`{kg}{m^{-3}}`$)
- $`\Large {v}`$ represents average velocity of the flowing fluid (unit = $`{m}{s^{-1}}`$)
- $`\Large {D}`$ represents inner diameter of the pipe where the fluid is flowing (unit = $`{m}`$)
- $`\Large {\mu}`$ represents dynamic viscosity of the fluid (unit = $`{N}{s}{m^{-2}}`$)

The average velocity of the fluid flow is given as
```math
\LARGE {v} = \frac{4 Q}{\pi D^2}
```
where 
- $`\Large Q`$ represents the flow rate through the pipe (unit = $`{m^{3}}{s^{-1}}`$

For determining the type of flow:
- If $`\Large {Re} < 1800`$, the flow is laminar.
- If $`\Large 1800 < {Re} < 2100`$, the flow is transition.
- If $`\Large {Re} >2100`$, the flow is turbulant.

  
## Observed data from the experiment
In the experiment, water is flowing through a glass pipe of diameter 1.4 cm. We have taken seven readings for different flow rates and the type of flow observed. We have measured the flow rate through a measuring cylinder and stopwatch. The observed data are as follows.

| S.No. | Water collected (ml) | Time (s) | Type of flow (Observed) |
|-------|----------------------|----------|-------------------------|
| 1     | 100                  | 35.58    | Laminar                 |
| 2     | 210                  | 35.55    | Laminar                 |
| 3     | 380                  | 35.46    | Laminar                 |
| 4     | 390                  | 20.11    | Transient               |
| 5     | 410                  | 20.28    | Transient               |
| 6     | 450                  | 20.05    | Turbulant               |
| 7     | 600                  | 20.75    | Turbulant               |


In the excel sheet created, All the three columns above are in columns A, B, C and D respectively, taking the rows from 1 to 8.

## Necessary Calculation
For calculation of flow rate, The amount of water collected is divided with the time taken. The data of water collected is in column B and the time taken is in column C and all the data points are from row 2 to 8. And the water collected is in $`ml`$ and has to be converted to $`m^3`$. So the excel formula is 

`=(B2:B8*1E-6)/C2:C8`

The calculated flow rate is in column E and its unit is $`{m^{3}}{s^{-1}}`$.

To calculate average velocity, the above mentioned formula is used. The excel formula is

`=(4*E2#)/(PI()*POWER(0.014, 2))`

The average velocity data is in column F and its unit is $`{m}{s^{-1}}`$

Similarly, the above mentioned formula for Reynolds Number is used. The density and viscosity of water is taken as 1000 $`{kg} {m^{-3}}`$ and $`1.006 \times 10^{-6}`$ $`{Pa} {s}`$. The excel formula is

`=(1000*F2#*0.014)/(1.006E-6)`

This set of data is in column G

For determining the type for flow using the above Re comparison, the excel formula is

`=IF(G2#<1800, "Laminar", IF(G2#<=2100, "Transient", "Turbulant"))`

This data is in column H.

On doing this, The calculated data found are shown below
| Q (m^3/s) | Average Velocity (in m/s) | Reynold's Number | Type of flow (Calculated) |
| ---: | ---: | ---: | :--- |
| 2.81057E-06 | 0.018257786 | 254.0844918 | Laminar |
| 5.90717E-06 | 0.038373705 | 534.0277092 | Laminar |
| 1.07163E-05 | 0.069614372 | 968.7884837 | Laminar |
| 1.93933E-05 | 0.125981445 | 1753.220898 | Laminar |
| 2.0217E-05 | 0.131331817 | 1827.679364 | Transient |
| 2.24439E-05 | 0.145798207 | 2029.000897 | Transient |
| 2.89157E-05 | 0.187839618 | 2614.070232 | Turbulant |

The link of excel for this experiment:

[Reynolds Number Graph](REYNOLDS_GRAPH.xlsx)
