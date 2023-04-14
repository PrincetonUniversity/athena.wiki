# Constants
Physical constants in c.g.s. are stored in `microphysics/units.hpp` under the `Constants` namespace. The currently defined constants are as follow. _we may need to increase the significant figures of the constants_
```
static const Real grav_const_cgs       = 6.67259e-8;
static const Real solar_mass_cgs       = 1.9891e+33;
static const Real solar_lum_cgs        = 3.8268e+33;
static const Real yr_cgs               = 3.155815e+7;
static const Real million_yr_cgs       = 3.155815e+13;
static const Real pc_cgs               = 3.085678e+18;
static const Real kpc_cgs              = 3.085678e+21;
static const Real km_s_cgs             = 1.0e+5;
static const Real hydrogen_mass_cgs    = 1.6733e-24;
static const Real radiation_aconst_cgs = 7.5646e-15;
static const Real k_boltzmann_cgs      = 1.380658e-16;
static const Real speed_of_light_cgs   = 2.99792458e+10;
static const Real echarge_cgs          = 4.80320427e-10;
static const Real kelvin_cgs           = 1;
```

# Units

The `Units` class is declared in `microphysics/units.hpp`. 

## The unit systems

The `Units` constructor is called in the very beginning of the `Mesh` constructor and take `ParameterInput` as an argument. The unit system is set by choosing one of default unit systems or providing custom **MLT** unit system. If the `<units>` block in the input file is not specified, the code will use the default `ism` unit system. The resulting **MLT** units will be set in the runtime and stored in the parameter input. There are two possible use cases:

* Choose preset unit systems. Now, we provide `ism` and `galaxy`. If one wants to add additional unit systems, `microphysics/units.cpp` has to be modified. If the unit system is set to one of the preset unit systems, additional input parameters, `mass_cgs`, `length_cgs`, and `time_cgs`, will be simply ignored.

  ```
  <units>
  unit_system = ism
  ```

* Choose `custom` and set MLT units explicitly.
  ```
  <units>
  unit_system = custom
  mass_cgs = 1
  length_cgs = 1
  time_cgs = 1
  ```

### ISM units
Our favorite **the ISM default unit system** is defined by
```c++
    code_length_cgs_ = Constants::pc_cgs;
    code_mass_cgs_ = 1.4*Constants::hydrogen_mass_cgs*CUBE(code_length_cgs_);
    code_time_cgs_ = Constants::pc_cgs/Constants::km_s_cgs;
```
such that
* code density in cgs = 1.4m_H/cm^3
* code length in cgs = pc
* code velocity in cgs = km/s

### Galaxy units
As an example, we provide `galaxy` unit system defined by
```c++
    code_length_cgs_ = Constants::kpc_cgs;
    code_mass_cgs_ = 1.4*Constants::hydrogen_mass_cgs*CUBE(code_length_cgs_);
    code_time_cgs_ = Constants::million_yr_cgs;
```

## Units members

Under the hood, the `Units` constructor calls `Units::SetUnitsConstants()` to set useful conversion factors. 

* Here is the list of conversion factors to be **multiplied** to convert the physical variables in the code units to get them in the cgs units.

  ```c++
    Real code_mass_cgs, code_length_cgs, code_time_cgs;

    Real code_volume_cgs, code_density_cgs, code_velocity_cgs;
    Real code_energydensity_cgs, code_pressure_cgs;
    Real code_magneticfield_cgs;
    Real code_temperature_mu_cgs; // T/mu
  ``` 

  For example, if one wants to convert input pressure/k_B in c.g.s to code units, one can do this.

  ```c++
    pressure_code = pok_cgs * Constants::k_boltzmann / punit->code_pressure cgs
  ```

* Similarly, the conversion factors of c.g.s. units to code units are also provided:

  ```c++
    Real gram_code, cm_code, second_code, dyne_code, erg_code, kelvin_code;
  ```

  In fact, `gram_code = 1/code_mass_cgs`; i.e., if the input mass is provided in units of gram, one can convert it to code mass in two ways.

  ```c++
    mass_code = mass * gram_code = mass/code_mass_cgs
  ```

  Note that `kelvin_code` is set to 1 not set to `1/code_temperature_cgs`

* Finally, we provide set of physical constants in the code units.
  ```c++
  // physical constants in code units
  Real grav_const_code;
  Real solar_mass_code;
  Real solar_lum_code;
  Real yr_code;
  Real million_yr_code;
  Real pc_code;
  Real kpc_code;
  Real km_s_code;
  Real hydrogen_mass_code;
  Real radiation_aconst_code; // aR
  Real k_boltzmann_code; // k_B
  Real speed_of_light_code;
  Real echarge_code;
  Real bethe_code; // 1.e51 erg
  ```

  i.e., we applied appropriate unit conversion
  ```c++
  grav_const_code = Constants::grav_const_cgs
                     *cm_code*cm_code*cm_code/(gram_code*second_code*second_code);
  ```

## Units class pointer

Now, the default `Units` class constructed in the `Mesh` constructor is passed to `MeshBlock`, `CoolingSolver`, and `CoolingFunctionBase` and set their own `punit` pointer for convenience. For example, in a `MeshBlock` member function, one can use the `Units` class by
* `punit`
* `pmy_mesh->punit`
* `pcool->punit`
* `pcool->pcf->punit`

They all point the same `Units` class.

## Temperature Units
Since the temperature conversion depends on the mean molecular weight `mu`, at this stage, we set a conversion factor `code_temperature_mu_cgs` for 
$$T/\mu\equiv (P/\rho)(m_H/k_B)$$
i.e., there is no `punit->code_temperature_cgs`.
If `mu` is assume to be fixed, one can easily get temperature as done in the `PiecewiseLinearFits` class:
```c++
Real PiecewiseLinearFits::GetTemperature(const Real rho, const Real Press) {
  return Press/rho*punit->code_temperature_mu_cgs*mu;
}
```

Overall, to get temperature, it is recommended to use the `GetTemperature` method from your cooling function.

## Other conversion factors

Some convenient conversion factors are currently defined in `CoolingFunctionBase` because some of them depend on `muH` which is set in the cooling function. The pressure <-> P/k conversion need not to be there though.
```c++
void CoolingFunctionBase::Initialize(Real muH) {
  mean_mass_per_H = muH*Constants::hydrogen_mass_cgs;
  code_den_to_nH = punit->code_density_cgs/mean_mass_per_H;
  code_press_to_pok = punit->code_pressure_cgs/Constants::k_boltzmann_cgs;
  nH_to_code_den = 1/code_den_to_nH;
  pok_to_code_press = 1/code_press_to_pok;
}
```

Now, the `CoolingSolver` is constructed in `Mesh` not `MeshBlock` but `MeshBlock` has a pointer `pcool` for `CoolingSolver` constructed in `Mesh`.