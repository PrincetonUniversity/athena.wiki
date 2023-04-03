Currently, the chemistry module is on the developing branch "chemistry_scalar". It is still under heavy development, and has not been fully tested nor completely compatible with the master branch. We are planning to merge the chemistry module into the master branch and publish an accompanying code paper in the near future.

**Right now, if you wish to use it, please first contact the author Munan Gong, munan@mpe.mpg.de.**

# Formulation
![](https://i.imgur.com/JnpD8qM.png)
Chemistry uses the basic functionality of the passive scalar module. The reaction rates act as a source term for the passive scalars. It can also interact with other parts of the code, e.g. heating and cooling rates in the energy equation, the mean molecular weight, opacity in radiation transfer, etc. 

# Solving Chemistry
Because the chemical reaction rates for different species often differ by orders of magnitude, implicit solvers are better suited to solve the rate equations. We use the operator split method: at the last stage of the passive scalar flux integration task, before the conserved to primitive conversion, we advance the chemical abundances and the internal energy for the hydrodynamic time step dt, by solving a set of coupled ODEs of chemical rate equations and heating/cooling implicitly:

$$\frac{\mathrm{d} x_s}{\mathrm{d} t} = \mathcal{C}_s$$

$$\frac{\mathrm{d} e}{\mathrm{d} t} = n(\Gamma - \Lambda)$$

In the code, the reaction rate $\mathcal{C}_s$ is referred to as the RHS (right-hand-side) and the de/dt (heating and cooling) is refered to as Edot. Because the chemical reaction rate $\mathcal{C}_s$ usually depends on the temperature T, the user often need to have some expression of T as a function of the internal energy e in their RHS. Currently, chemistry works with a simple isothermal or adiabatic equation of state with a fixed adiabatic index of 5/3. General EOS dependence on chemistry has not been included yet.

Note that the passive scalar advection (and diffusion) is solved separately prior to the chemical rate equations. This operator split method is only first-order accurate. No conservation of elemental abundances (such as by rescaling the flux of different species) has been implemented yet. 

# Running the Code

## Configuruation
`./configure.py --prob=[problem] --chemistry=[network] --ode_solver=[ode_solver]`

[network] is the name of the chemical network in `src/chemistry/network/` directory.

[ode_solver] is the choice of the ODE solver, see Section [ODE Solvers](#ODE-Solvers).

## Input File
Sample input files are in the `input/chemistry/` directory. 

## Regression Tests
python run_test.py chemistry

Some needs CVODE library installed.

### Chemistry Only
chemistry, heating and cooling

chem_H2

### Chemistry + Hydro

chem_H2_gaussian

### Chemitry + Radiation

const: chem_gow17, chem_kida_gow17

six-ray: chem_six_ray (read_vtk) chem_pdr_static

Currently, there are two chemistry regression tests: One of them tests the equilibrium solution of the chemical network in [Gong, Ostriker and Wolfire (2017)](https://ui.adsabs.harvard.edu/abs/2017ApJ...843...38G/abstract). The other compares the analytic solution to the numerical one in a simple H2 formation network (figure below).
![](https://i.imgur.com/9liKyNo.png)

The regression test can be run from:

`~/athena/tst/regression$python run_test.py chemistry`

In order to run the regression test successfully, one needs to configure the $CVODE_PATH environment variable. This can be done by adding the environmental variable in the `~/.bashrc` file

`export CVODE_PATH=/usr/local/sundials (or another path where CVODE is installed)`

![](https://i.imgur.com/ljkJGpG.png)
Another interesting regression test is the convergence test (Figure above, regression test chem_H2_gaussian). On the left panel, the relative tolerance for the chemistry ODE solver (reltol) is set to be very small (1e-15). Thus, the passive scalar advection calculations dominate the error. On the right panel, reltol is set to a larger value (1e-5), and the ODE solver error dominates at large N (high resolution). Interestingly, the L1 error increases slightly with resolution in this case. This is perhaps due to the fact that passive scalar does not guarantee the elemental abundance conservation (yellow line). Future implementation of elemental abundance conservation will be tested to see whether this issue can be improved.

# Chemistry

## Existing chemical networks

## write your own chemistry network
See example of `H2.hpp` and `H2.cpp` in the directory `athena/src/chemistry/network/`. You must also add the configure option and number of species in the `configure.py` file.

## timestep
Currently, the chemical timestep is the same as the hydro timestep: the ODE solver advances the chemical abundances and energy for a single hydro timestep. Note that the ODE solver itself uses sub-cycling to make sure the solution converges, but this process is hidden from the user. In some applications, the user may want to limit the hydro timestep so that some chemical abundance or gas temperature does not change too much in a single timestep. Because this very much depends on the application, we leave the implementation to the user, and do not provide a general chemical timescale estimation. The user can [provide timestep criteria in the problem generator](https://github.com/PrincetonUniversity/athena/wiki/Problem-Generators#user-defined-time-step).

# Radiation
Configure option `--radiation=[radiation]`

# ODE Solvers
Configure option `--cvode_path=[cvode_path]`

## CVODE library
The chemistry module uses the CVODE library, which the user must install on their system:
https://computing.llnl.gov/projects/sundials/cvode

