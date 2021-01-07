### Rotating System
Considering a system rotating at the angular velocity <var>&Omega;<sub>0</sub></var> in the polar coordinates, one has to take the Coriolis and centrifugal forces and the energy source from the centrifugal force into account.

In cylindrical coordinates, the rotation direction is the `x2` direction. The extra forces are described as <var>F<sub>1</sub> = 2 &Omega;<sub>0</sub> v<sub>&phi;</sub> + R &Omega;<sub>0</sub><sup>2</sup></var> in the `x1` direction and <var>F<sub>2</sub> = -2 &Omega;<sub>0</sub> v<sub>R</sub></var> in the `x2` direction. The extra energy source is described as <var>S = &rho; R &Omega;<sub>0</sub><sup>2</sup> v<sub>R</sub></var>.

In spherical polar coordinates, the rotation direction is the `x3` direction. The extra forces are described as <var>F<sub>1</sub> = 2 &Omega;<sub>0</sub> </var>sin<var>(&theta;) v<sub>&phi;</sub> + r (&Omega;<sub>0</sub> </var>sin<var>(&theta;))<sup>2</sup></var> in the `x1` direction, <var>F<sub>2</sub> = </var>cot<var>(&theta;) (2 &Omega;<sub>0</sub> </var>sin<var>(&theta;) v<sub>&phi;</sub> + r (&Omega;<sub>0</sub> </var>sin<var>(&theta;))<sup>2</sup>)</var> in the `x2` direction, and <var>F<sub>3</sub> = -2 </var>sin<var>(&theta;) &Omega;<sub>0</sub> (v<sub>r</sub> + </var>cot<var>(&theta;) v<sub>&theta;</sub>)</var> in the `x3` direction. The extra energy source is described as <var>S = &rho; r (&Omega;<sub>0</sub> </var>sin<var>(&theta;)<sup>2</sup> (v<sub>r</sub> + </var>cot<var>(&theta;) v<sub>&theta;</sub>)</var>.

### Configuration
Nothing to do at the configuration for the rotating system.

### Input File
The angular velocity of the rotating system is set at `Omega0` in the cylindrical or spherical polar coordinates. In order to activate the rotating system, one has to change the `<orbital_advection>` block as follows:
```
    <orbital_advection>
    Omega0     = 1.0             # angular velocity of the rotating system
```