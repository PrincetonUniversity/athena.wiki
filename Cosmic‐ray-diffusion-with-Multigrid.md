This module solves anisotropic cosmic-ray diffusion with a fully-implicit time integrator. The code solves
$$\frac{\partial e_{\rm CR}}{\partial t}+\nabla\cdot\left(e_{\rm CR}\mathbf{v}\right)=-p_{\rm CR}\nabla\cdot\mathbf{v}+\nabla\cdot\left(\mathbb{D}\nabla e_{\rm CR}\right)+Q_{\rm CR},$$
$$p_{\rm CR} = \frac{1}{3}e_{\rm CR},$$
$$Q_{\rm CR} = -\Lambda_{\rm coll}n_{\rm H}e_{\rm CR},$$
$$\mathbb{D} = D_{ab}= D_\perp\delta_{ab}+\left(D_\parallel-D_\perp\right)n_an_b,$$
$$n_{a} = \frac{B_a}{|\mathbf{B}|}.$$
This code is not very general yet. Currently it supports only single energy, and constant diffusion and absorption coefficients. Also, the velocity-related terms are not implemented, assuming they are not important.

## Configuration and compilation
To enable the Multigrid CR diffusion sovler, simply configure the code with the `-crdiff`. 
`src/pgen/cr_diffusion_mg.cpp` (with `inputs/cosmic_ray/athinput.cr_diffusion_mg`) is a simple test problem.

```
> python configure.py -b -crdiff --prob cr_diffusion_mg
> make clean ; make
```
Optionally you can enable MPI parallelization with `-mpi`.