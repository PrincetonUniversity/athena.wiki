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

[ode_solver] is the choice of the [ODE solver](#ODE-Solvers).

## Input File
Sample input files are in the `input/chemistry/` directory. 

## Regression Tests
There is a set of regression tests available for chemistry. Exploring the regression tests is also a good way to get familiar with the chemistry module. You can run the regression tests in the `tst/regression` directory:

`python run_test.py chemistry` for all chemistry regression tests, or

`python run_test.py chemistry/[test_name]` for one specific test.

Most tests (except for `chem_H2` and `read_vtk`) require installing the [CVODE library](##CVODE). Below I describe the existing tests briefly. 

### Chemistry Only
The simplest test `chem_H2` uses a 2-species [HI-H2 reaction network](###H2) without hydrodynamics. It compares the numerical results of chemical evolution with the existing analytic solution. The simple [forward Euler](##Forward-Euler) ODE solver is used.

### Chemistry + Hydro

The test `chem_H2_gaussian` combines chemistry with hydrodynamics. An initial Gaussian profile of HI is advected and converted to H2 through [the HI-H2 reaction network](###H2). The test is run at different numerical resolutions, checking the numerical error and convergence.

### Chemitry + Radiation
Several tests run chemistry with radiation. They all use the [GOW17](###GOW17) network appropriate for the ISM chemistry and heating/cooling. These tests do not have an analytic solution and use a numerical result as a reference solution. The `chem_gow17` and `chem_kida_gow17` tests use a [constant radiation field](##Constant-Radiation). The later uses the general [KIDA](###KIDA) network format to implement the [GOW17](###GOW17) chemistry. The `chem_six_ray` and `chem_pdr_static` uses the [six-ray](##Six-ray) radiation in 3D and 1D setup, respectively. The `read_vtk` actually does not include chemistry, and only is used as a demonstration for reading vtk files, which is useful for chemistry post-processing of numerical simulation outputs (see also the `chem_six_ray` test).

# Chemistry

## Existing chemical networks

### H2

### GOW17
[Gong, Ostriker and Wolfire (2017)](https://ui.adsabs.harvard.edu/abs/2017ApJ...843...38G/abstract)

### KIDA

## write your own chemistry network
See example of `H2.hpp` and `H2.cpp` in the directory `athena/src/chemistry/network/`. You must also add the configure option and number of species in the `configure.py` file.

## timestep
Currently, the chemical timestep is the same as the hydro timestep: the ODE solver advances the chemical abundances and energy for a single hydro timestep. Note that the ODE solver itself uses sub-cycling to make sure the solution converges, but this process is hidden from the user. In some applications, the user may want to limit the hydro timestep so that some chemical abundance or gas temperature does not change too much in a single timestep. Because this very much depends on the application, we leave the implementation to the user, and do not provide a general chemical timescale estimation. The user can [provide timestep criteria in the problem generator](https://github.com/PrincetonUniversity/athena/wiki/Problem-Generators#user-defined-time-step).

# Radiation
Configure option `--radiation=[radiation]`

## Constant Radiation

## Six-ray

# ODE Solvers
Configure option `--cvode_path=[cvode_path]`

## Forward Euler

## CVODE
The chemistry module uses the CVODE library, which the user must install on their system:
https://computing.llnl.gov/projects/sundials/cvode

Version

Environment $CVODE_PATH for regression tests

