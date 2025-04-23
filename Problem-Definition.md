Variables


### State
- **Inertial Position**  
  $\vec{\mathstrut p_{I}} \in \mathbb{R}^3$



- **Inertial Velocity**  
  $\vec{\mathstrut v_{I}} \in \mathbb{R}^3$


- **Orientation**  
  $q_{B}^{I} \in SU(2)$

- **Angular Velocity**  
  $\vec{\omega}_{B}^{I} \in \mathbb{R}^3$


Reference Frames
------

We are working with a 6 degree of freedom (6DOF) model, these being the position and orientation of the aircraft. 

We define two reference frames, an inertial $R_I = NED$ and a body frame $R_B = FRD$. Both frames are right handed and denoted NED (North-East-Down) and FRD (Front-Right-Down) in accordance with their axis orientations. 

Conversions between reference frames are performed: $v_{I} = q_{B}^{I} (v_{B}^T, 0)^T \left(q_{B}^{I}\right)^{-1}$

This model makes the simplifying assumption of a non-rotating earth. Extension to this introduces the coriolis force but is not otherwise a problem. We disregard it here as it is not relevant to the problem at hand.

Useful Additions
------

- Relative Airspeed: 

$q^{-1} \vec{v} q$

- Dynamic Pressure

- Angle of Attack: 

$\alpha = \arctan \left(\frac{v_{B}^{I} \cdot e_{B}^{Z}}{v_{B}^{I} \cdot e_{B}^{X}}\right)$

- Angle of Sideslip

- Angle of Roll

- Derivative of Angle of Roll

- Angle of Pitch

- Derivative of Angle of Pitch

- Angle of Yaw

- Derivative of Angle of Yaw


Controls
===

Surfaces
-----

- Aileron ($\delta a \in [-5, 5]$)
- Elevator ($\delta e \in [-5, 5]$)
- Rudder ($\delta r \in [-5, 5]$)

Power
-----

- **Thrust** — $\displaystyle \vec{T} \in \mathbb{R}^3$



Problem Extensions
-----

- External Wind
- Rotating Earth