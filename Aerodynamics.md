This section concerns itself with the function `coefficients` in the [aircraft dynamics](https://github.com/wgrosche/AIrcraft/blob/main/src/aircraft/dynamics/aircraft.py). 

Aerodynamic coefficients formalise the dependence of the aerodynamic forces and moments on the [dynamic pressure](https://en.wikipedia.org/wiki/Dynamic_pressure) and the reference area. An example can be found in the page on the [lift coefficient](https://en.wikipedia.org/wiki/Lift_coefficient).

We derive forces from the coefficients as:

$F_i = \bar{q}SC_i$

And moments:

$M_i = \bar{q}SC_ir$

Where r is the moment arm for the lifting surface (span for roll and length for pitch and yaw)


We implement 3 approaches for modelling aerodynamic coefficients.

## [Linear](https://github.com/wgrosche/AIrcraft/blob/main/main/linear_coefficients.py)

In the linear case we model aerodynamic coefficients as functions $C_i(\bar{q}, \alpha, \beta, \delta a, \delta e) = a_1\bar{q} + a_2\alpha + a_3\beta + a_4\delta a + a_5 \delta e$. 

Drag is modelled separately as $C_D = C_{D,0} + kC_L^2$ to capture the quadratic lift dependency.

## [Polynomial](https://github.com/wgrosche/AIrcraft/blob/main/main/polynomial_model.py)

Allows higher order terms in the expansion and neglects contribution of the dynamic pressure $\bar{q}$. The force dependence on the dynamic pressure should mostly be captured by the definition of the aerodynamic coefficients and we are likely capturing undesirable dataset fluctuations that do not extrapolate beyond the fairly narrow band of velocities for which data are available.

## [Neural Surrogate](https://github.com/wgrosche/AIrcraft/blob/main/main/train.py)

Here the coefficients are modelled by a small mlp. Due to the difficulties in integrating larger models with traditional MPC only fairly limited work has been done on developing this model. Further work will be necessary to embed shape information at a later date.

# 