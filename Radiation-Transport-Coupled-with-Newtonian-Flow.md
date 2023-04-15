## Governing equations
Two separate radiation transport modules (enabled with `-radiation` or `-implicit_radiation`) are supported, which solve the time dependent evolution equation for specific intensities alone discrete angles. The equations and numerical algorithms are described in Jiang (2021, ApJS, 253, 49), Jiang (2022, 263, 4) as well as an earlier paper Jiang et al. (2014, ApJS, 213, 7).

We describe the radiation field using specific intensity $I_f(t,k,j,i,n)$, which is a function of time $t$ , spatial locations $k,j,i$, 
angular direction $\hat{n}$ and frequency group $f$. It is defined as frequency integrated specific intensity over each frequency group 
$I_f\equiv \int_{\nu_f}^{\nu_{f+1}} I_{\nu} d\nu.$ If there one frequency group, the integral will be from $0$ to $\infty$ and it will be the gray approximation. 

The modules solve the following radiation transport equation
$$\frac{\partial I_f}{\partial t}+c\symbf{n}\cdot\nabla I_f=c(\eta_f-\chi_c I_f).$$
Here $I_f$, emissivity $\eta_f$ and opacity $\chi_f$ are all defined in the lab frame. We transform them to the 
co-moving frame and source terms take the format
$$\rho(\kappa_s+\kappa_{af})(J_{0,f} - I_{0,f}) + \rho\kappa_{pf} \epsilon_{0,f} - \rho\kappa_{pf,e} J_{0,f}.$$
Here the co-moving frame opacities $\rho\kappa_s$, $\rho\kappa_{af}$, $\rho\kappa_{pf}$ and $\rho\kappa_{pf,e}$ correspond to $\sigma_s$, $\sigma_a$, $\sigma_p$ and $\sigma_{pe}$ arrays in the code. In the case of one frequency group, the emissivity $\epsilon_(0,f)$ will be 
just blackbody emission based on local gas temperature $a_rT^4/4\pi$.  

The source terms are always solved implicitly. When `-radiation` is enabled, we also solve the transport term $c\symbf{n}\cdot\nabla I_f$ 
explicitly so that the time step is limited by the speed of light. When `-implicit_radiation` is enabled, we solve the whole equation implicitly so that the time step is not limited by the speed of light. This typically requires iterations to converge. 




## Features and Limitations
* Currently only works for Newtonian flow.
* Can work with shearing box, but no orbital advection
* Can work with SMR/AMR and all coordinate systems in 1D/2D/3D


### Configuration
use -radiation to turn on the explicit radiation transport module 
use -implicit_radiation to turn on the implicit radiation transport module

### Input File
The default shearing box setup requires the `x1` (radial) direction to be shearing periodic, i.e.<var> f (x, y, z)</var> = <var> f (x + L<sub>x</sub>, y - q<var>&Omega;</var><sub>0</sub> L <sub>x</sub>t, z)</var>, where <var>f (x, y, z)</var> is a given variable, <var>L<sub>x</sub></var> is the `x1` (radial) extent of the computational domain, <var>q</var> is the shearing rate, and <var>&Omega;</var><var><sub>0</sub></var> is the local orbital frequency. It also requires the `x2`(azimuthal) direction to be exactly periodic with uniform grid spacing. In order to achieve that, one has to change the `<mesh>` block as follows:
```
    <mesh>
    ix1_bc     = shear_periodic   # inner-X1 boundary flag
    ox1_bc     = shear_periodic   # outer-X1 boundary flag
    ix2_bc     = periodic         # inner-X2 boundary flag
    ox2_bc     = periodic         # outer-X2 boundary flag
    x2rat      = 1.0              # X2 cell aspect ratio
```
The `x3`(vertical) boundaries may vary as the user's need. The other necessary shearing box parameters have to be specified are `qshear`, the shearing rate (<var>1.5</var> for Keplerian rotation), and local orbital frequency `Omega0`, e.g.,
```
    <orbital_advection>
    Omega0     = 1.0             # orbital frequency
    qshear     = 1.5             # shearing rate
    shboxcoord = 1               # 1: default x-y shear; 2: 2D x-z case 
```
By default, the extra parameter `shboxcoord` is set to <var>1</var>, i.e. shear in the x1-x2 (or horizontal <var>x</var>-<var>y</var>) plane; for 2D simulations in the vertical <var>x</var>-<var>z</var> plane, please set `shboxcoord = 2`, and `ix1_bc`/`ox1_bc` to `shear_periodic` boundaries (see `pgen/hb3.cpp` and `input/mhd/athinput.hb3` for example).

##### Example 1:
The 2D hydro shearing sheet test:
```
    > python configure.py --prob=ssheet --flux=hlle --eos=isothermal
```
##### Example 2:
The 2D MRI test in x-z plane (shear velocity perpendicular to the plane):
```
    > python configure.py -b --prob=hb3 --flux=hlld --eos=isothermal
```
##### Example 3:
The 3D MRI/shwave test:
```
    > python configure.py -b --prob=hgb --flux=hlld --eos=isothermal 
```
### Performance
Runs in the shearing box require additional computational cost compared to runs without the shearing box approximation. The cost comes from extra boundary calls and MPI communications of the sher periodic boundaries. We find only <var>~3%</var> slow down, when running 3D MHD problems of <var>64<sup>3</sup></var> grid points with MeshBlock size of <var>32<sup>3</sup></var>, with (`hgb.cpp`) and without (`shock_tube.cpp`) the shearing box boundary conditions. When compiling with the Intel compiler v18.0 and default optimization, and <var>8</var> processes are employed, the zone-cycles/second is <var>1.087 &times; 10<sup>7</sup></var> for the former while <var>1.115 &times; 10<sup>7</sup></var> for the latter.