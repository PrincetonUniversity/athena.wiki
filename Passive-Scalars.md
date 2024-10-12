### Formulation 
A passive scalar is a quantity that is transported by the fluid but does not alter the fluid's behavior such as a tracer dye. Athena++ is capable of solving the following equation (in conservation form) for the evolution of any number of passive scalar **species** <var>i</var>:

![scalar conservation](images/passive_scalar_conservation_eq.png)

where 

![scalar diffusion flux](images/passive_scalar_diffusive_flux_eq.png)

is the diffusive flux density of the <var>i</var>-th species, controlled by the passive scalar diffusion coefficient <var>&nu;</var><sub>ps</sub> (which must be equal for all species at this time).

In relativity, the evolution equation is &#8706;<sub><var>0</var></sub>&thinsp;((-<var>g</var>)<sup>1/2</sup><var>C</var><sub><var>i</var></sub>&thinsp;<var>&rho;</var><var>u</var><sup>&thinsp;0</sup>)&#8287;+&#8287;&#8706;<sub><var>j</var></sub>&thinsp;((-<var>g</var>)<sup>1/2</sup><var>C</var><sub><var>i</var></sub>&thinsp;<var>&rho;</var><var>u</var><sup><var>&thinsp;j</var></sup>)&#8287;=&#8287;0. Diffusion should not be applied to relativity.

Similar to the hydrodynamic variables, our approach to solving this governing equation requires maintaining a dual representation of the cell-centered passive scalar fields. These representations are stored in 4D `AthenaArray` memory registers within the `PassiveScalars` object member of each `MeshBlock`.
- **Conservative variables:** the densities of each species = <var>D</var> <var>C</var><sub>i</sub>, where <var>D</var> is the conserved density. Stored in `PassiveScalars::s`.
- **Primitive variables**: the density-normalized, dimensionless fractions (also known as "concentrations") of each species = <var>C</var><sub>i</sub> in [0, 1]. Stored in `PassiveScalars::r`.

Variable floors are applied to these quantities during interface reconstruction and equation of state conversions to ensure that 1) the primitive `r` remains in [0, 1] and 2) the conservative `s` is consistent with `r` and the fluid density. The default value of the floor is ~3e-18. The user can set the value of the floor in the input file sfloor=[value] in the <hydro> block.

**Note**: many applications (multimaterials, chemistry networks, etc.) may require that the sum of all concentrations <var>C</var><sub>i</sub> = 1 exactly everywhere in the domain for the lifetime of the simulation. Athena++ currently does **not** perform a renormalization step to ensure this constraint.

### Configuration and Problem Setup
To configure the code to evolve one or more species of passive scalars, run the `configure.py` script with `--nscalars=N`. This will set the internal preprocessor macro `NSCALARS` to `N`. See the [[Configuring]] page for more details. 

As mentioned within the [[Problem Generators]] page, if `NSCALARS > 0`, the required implementation of `void MeshBlock::ProblemGenerator(ParameterInput *pin)` must initialize the conservative formulation `AthenaArray<Real> PassiveScalar::s` of each type of passive scalar on every `MeshBlock`. The following code is an example created by modifying the function in `src/pgen/slotted_cylinder.cpp`:
```c++
void MeshBlock::ProblemGenerator(ParameterInput *pin) {
  AthenaArray<Real> vol(ncells1);
  Real d0 = 1.0;  // uniform fluid density across the mesh
  // initialize conserved variables
  for (int k=ks; k<=ke; k++) {
    for (int j=js; j<=je; j++) {
      pcoord->CellVolume(k, j, is, ie, vol);
      for (int i=is; i<=ie; i++) {
        // uniformly fill all scalars to have equal concentration
        constexpr int scalar_norm = NSCALARS > 0 ? NSCALARS : 1.0;
        if (NSCALARS > 0) {
          for (int n=0; n<NSCALARS; ++n) {
            pscalars->s(n,k,j,i) = d0*1.0/scalar_norm;
          }
        // ... initialize Hydro conserved variables
        }
      }
    }
  }
```
Another simple example of this initialization is provided in `src/pgen/shock_tube.cpp`.

### Compatibility with other code features 
- Passive scalars are automatically compatible with all of the built-in [[Boundary Conditions]] and their associated flags. As with the hydrodynamic variables, the boundary conditions are applied to the cell-centered primitive passive scalar quantities (dimensionless concentrations) and the conservative passive scalar variables (specieis densities) are automatically calculated from those updated values. However, [[User-Defined Boundary Conditions|Boundary-Conditions#user-defined-boundary-conditions]] are currently **unsupported** for `NSCALARS > 0` since there is no `AthenaArray<Real> &r` parameter in the function signature. We are planning on extending this feature soon.
- When `NSCALARS > 0`, the [[Outputs]] that specify either `cons` or `prim` variables will automatically include the conservative or primitive formulation of each passive scalar species, respectively. [[Restart Files|Outputs#restart-file]] for simulations with passive scalars automatically contain the conserved `s` data across the mesh.
- Passive scalars are compatible with special and general relativity.
- The treatment of passive scalars is also compatible with both [[Static Mesh Refinement]] (SMR) and [[Adaptive Mesh Refinement]] (AMR). For AMR, the user-provided `int RefinementCondition(MeshBlock *pmb)` function may be written to depend on the passive scalar variables stored within `pmb->pscalars`.
- Passive scalars can be modified via the user-enrolled explicit hydro source function; see below.
- [[Diffusion Processes]] are also supported for the passive scalars, and can be activated by setting a positive `problem/nu_scalar_iso` value in [[The Input File]] or when [[Overriding Input Parameters|Running-the-Code#overriding-input-parameters]]. 

### Example
```
> make clean; ./configure.py --prob=slotted_cylinder --eos=isothermal --nscalars=1 --nghost=4 -mpi -hdf5; make -j
> cd bin
> mpirun -n 8 ./athena -i ../inputs/hydro/athinput.slotted_cylinder2d_refined mesh/nx1=100 mesh/nx2=100 mesh/refinement=adaptive time/xorder=3 time/integrator=rk3
```

**Figure 1:** plot of the passive counter-clockwise advection of a 2D slotted cylinder scalar profile at `t=0.4` using RK3+PPM with AMR.
![2D slotted cylinder](images/cylinder2D-AMR-rk3-ppm-t0_4-4096px.png)

**Figure 2:** same result as shown in Figure 1 but zoomed-in near the sharp discontinuities around the slot. The gas velocity vector field is overlaid in a constant color. 
![2D slotted cylinder zoomed](images/cylinder2D-AMR-rk3-ppm-t0_4-zoom-4096px.png)

### Example with a source function

The following function can be enrolled via `EnrollUserExplicitSourceFunction` (in Newtonian hydrodynamics, configured with at least 1 passive scalar) to trace how much a given cell has been affected by any material with a temperature above 5. Any cell with a temperature above the threshold has its conserved scalar set to match the conserved density (i.e., its primitive concentration is set to 1, but indirectly via conserved quantities). This scalar is then advected with the flow, so that the primitive concentration at any time corresponds to the fraction of mass that has been at a temperature above the threshold.

```C++
void Tracer(MeshBlock *pmb, const Real time, const Real dt, const AthenaArray<Real> &prim,
    const AthenaArray<Real> &prim_scalar, const AthenaArray<Real> &bcc,
    AthenaArray<Real> &cons, AthenaArray<Real> &cons_scalar) {
  Real gamma = pmb->peos->GetGamma();
  int is = pmb->is;
  int ie = pmb->ie;
  int js = pmb->js;
  int je = pmb->je;
  int ks = pmb->ks;
  int ke = pmb->ke;
  for (int k = ks; k <= ke; ++k) {
    for (int j = js; j <= je; ++j) {
      for (int i = is; i <= ie; ++i) {
        Real dd = cons(IDN,k,j,i);
        Real ee = cons(IEN,k,j,i);
        Real mm1 = cons(IM1,k,j,i);
        Real mm2 = cons(IM2,k,j,i);
        Real mm3 = cons(IM3,k,j,i);
        Real rho = dd;
        Real mm_sq = SQR(mm1) + SQR(mm2) + SQR(mm3);
        Real ee_kinetic = mm_sq / (2.0 * rho);
        Real ee_internal = ee - ee_kinetic;
        Real p = (gamma - 1.0) * ee_internal;
        Real tt = p / rho;
        if (tt > 5.0) {
          cons_scalar(0,k,j,i) = dd;
        }
      }
    }
  }
  return;
}
```

Note that this function ignores primitive inputs, which at this stage lag behind the conserved quantities. Here we are not interested in explicitly time-evolving a smooth differential equation, which normally involves using the given primitives as these were the ones used to calculate fluxes, but rather in modifying variables based on the newly obtained (via adding flux divergences to conserved variables) state of the system.


### Note on flux calculation
The passive scalar module uses the mass flux calculated from the Riemann Solver. This is a natural choice when the passive scalar is coupled with hydrodynamics. However, it may result in an unexpected and/or unintuitive behavior when hydrodynamics is treated as background (`<hydro> active = background` in the input file). Even in this case, the code uses the flux from the Riemann Solver, which may be different from the velocity field specified if the underlying hydrodynamic field is not in a steady state. For example, if there is non-zero pressure gradient in the background fluid, there can be non-zero mass flux even when the velocity is all set to zero.
