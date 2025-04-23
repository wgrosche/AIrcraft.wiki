Preprocesses windtunnel and freestreem simulation data:
    - Loads simulation data from npz
    - Converts angles to radians
    - Flips signs of x and z axes to get from drag, lift to fx, fz (NED)
    - Flips sign of alpha to account convention differences.
    - Converts freestream simulation forces into the body frame
    - Centres control surface deflections around 0 (range -5, 5)
    - Converts from aerodynamic forces to coefficients
    - Scales velocities to account for size (Change in Reynolds)
    - Augments data by exploiting symmetries in xz-plane


NOTE:
The resulting data are inconsistent in the sideforce CY and yawing moment Cn.
A correction has been applied to account for this in accordance with my 
understanding of the definition of beta, however this is not a principled
solution to the problem.

The windtunnel data is in the wind frame whereas the freestream data is in the 
body frame.

TODO: Double-check results


CONVENTION FOR END RESULT:
    pos,    vel,    force,  omega,  moment
N   x       u       X       p       l
E   y       v       Y       q       m
D   z       w       Z       r       n

sign of moment and angular velocity -> positive right handed rotation, 
negative left handed.

alpha = atan(w / u)
beta = asin(v / |(u, v, w)^T|)

CONVENTION IN USE FOR REAL WINDTUNNEL DATA:

Signs give relation to the end result.

    pos,    vel,    force,  omega,  moment
S   -x      -u      -X      -p       -l
E   y       v       Y       -q       -m
U   -z      -w      -Z      -r       -n

alpha_r = atan(-w / u) = -alpha
beta = asin(-v / |(u, v, w)^T|) = -beta

NOTE: The results only seem to make sense when the moments are flipped

CONVENTION IN USE FOR SIMULATED WINDTUNNEL DATA:

Signs give relation to the end result.

    pos,    vel,    force,  omega,  moment
S   -x      -u      -X      -p       -l
E   -y      -v      -Y       q        m
U   -z      -w      -Z      -r       -n

alpha_r = atan(-w / u) = -alpha
beta = asin(-v / |(u, v, w)^T|) = -beta


CONVENTION IN USE FOR SIMULATED FREESTREAM DATA:

Signs give relation to the end result.

    pos,    vel,    force,  omega,  moment
S   -x      -u      -X      -p       -l
E   -y      -v      -Y       q        m
U   -z      -w      -Z      -r       -n

alpha_r = atan(-w / u) = -alpha
beta = asin(-v / |(u, v, w)^T|) = -beta