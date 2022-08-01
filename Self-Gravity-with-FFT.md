### Self-Gravity with FFT
A new `Gravity` class is constructed as a member of `MeshBlock`. The `Gravity` class contains the gravitational potential array `phi`. For the FFT gravity solver, the boundary condition is also separately set for `phi`.

When self-gravity is enabled, `phi` is automatically included in any [[Outputs]] that include either the `prim` or `cons` variables. Alternatively, it can be explicitly included in the `variable` field as `phi`.

A new `FFTGravityDriver` class is constructed and solves Poisson's equation using [[FFT]] assuming periodic BCs in all directions. The `FFTGravityDriver::Solve()` function is called in the main loop at every time-integrator stage, and it performs the following steps:
1. load density from MeshBlocks to the FFT input array
2. execute forward FFT
3. multiply kernel (-k<sup>-2</sup>; `SetNormFactor()` takes the `four_pi_G` factor into account)
4. execute backward FFT
5. retrieve the real part of the FFT output, and store in the gravitational potential array `phi`
6. call gravity tasklist to send/receive boundary values

The momentum source term due to the gravitational force is included in the flux calculation by adding the gravitational tensor. See `athena/src/hydro/gravity_fluxes.cpp`.

The energy source term due to the gravitational energy flux is separately added as a source term. See `athena/src/hydro/srcterm/gravity.cpp`.

The gravitational constant (`four_pi_G`) should be set in `Mesh::InitMeshData` using `SetGravityConstant` or `SetFourPiG` function.

<del>The background mean density (`grav_mean_rho`) should be set in `Mesh::InitMeshData` using `SetMeanDensity` function. For problems with the Jeans' swindle (= fully periodic BCs), this should be the initial mean density (see `athena/src/pgen/jeans.cpp`; see also [#155](https://github.com/PrincetonUniversity/athena/issues/155)). For problems with other BCs (not implemented yet), this should be zero.</del>
 
Since we have switched back to the source term implementation, we do not need to set the mean density any more. A pgen file using `SetMeanDensity` has to be updated as the function is deleted.

### Regression Test (Jeans problem)
```
> cd tst/regression/
> ./run_tests.py grav
```

### Example
```
> ./configure.py --prob=poisson -fft --grav=fft
> ./athena -i ../inputs/hydro/athinput.poisson 
```

## Source term approach
Updates to momenta and total energy due to self-gravity are added via source terms, not via the divergence of a gravitational stress tensor or gravitational energy "flux", respectively. Source terms are added following the prescription detailed in [MHG2020](https://arxiv.org/abs/2012.01340), with the exception that the energy source term does not use the time-averaged gravitational potential. With this simplification, total energy is not conserved to round-off error. Momentum conservation is determined by the accuracy of the gravitational potential.