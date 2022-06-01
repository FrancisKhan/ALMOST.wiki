

### Input structure

Every ALMOST input follows the same structure, made of three sections:
* main
* materials
* solvers
* plots

ALMOST reads only what it needs, if something is superfluous it will be ignored. If something is missing ALMOST will complain in the output with a message. Every input parameter read by ALMOST will be printed in the output file.

In case there are doubts over the parameters' dimensions, they can be seen in the output file.

### Main section keywords

Not all of these parameters are needed by every solver.

**solvers:** [*diffusion, transport, heat, kinetics*] in principle it can be any subset of the four, however, not all combinations are possible at the moment. Some of them have little practical interest `{diffusion, transport, heat, kinetics}`

**geometry:** [*slab, cylinder, spherical*] 1-D system geometry `{diffusion, transport, heat}`

**mesh:** [*number of intervals, cell dimension, material name*] The spatial domain can be described using these triplets one after the other. For instance, 30 1.0 M1 means that material M1, with a dimension of 1.0 meters, will be divided into 30 intervals `{diffusion, transport, heat}`

**temperatures:** [*temperatures, number of intervals*] [*temperatures*] Temperatures can be expressed by pairs or single values. In the first case, the value expressed by the first element of the pair will be repeated a number of times equal to the value of the second element of the pair. For instance. 30.0 3 means 30.0 30.0 30.0. The total number of temperatures must be equal to the total number of intervals specified in the mesh keyword `{diffusion, transport, heat}`

**heat_sources:** [*heat_sources, number of intervals*] [*heat_sources*] Heat source densities can be expressed by pairs or single values. In the first case, the value expressed by the first element of the pair will be repeated a number of times equal to the value of the second element of the pair. For instance. 30.0 3 means 30.0 30.0 30.0. The total number of heat source densities must be equal to the total number of intervals specified in the mesh keyword `{heat}`

**initial_power:** [*initial thermal power*] Thermal power value `{kinetics}`

**generation_time:** [*mean generation time of the reactor*] Mean generation time of the reactor `{kinetics}`

**lambda:** [*lambda1 ... lambda6*] Delayed neutrons group decay constants `{kinetics}`

**beta:** [*beta1 ... beta6*] Delayed neutrons group fractions `{kinetics}`

**times:** [*number of intervals, times*] Times can be expressed by pairs. For instance, 5 10.0 means 0.0 2.0 4.0 6.0 8.0 10.0. The total number of time intervals must be equal to the total number of reactivity values specified in the reactivities keyword `{kinetics}`

**reactivities** [*r1 ... rn*] Reactivity values. The total number of reactivity values must be equal to the total number of time intervals specified in the times keyword `{kinetics}`

### Materials section keywords

**ni(k)** [a0 + a1⋅T  + a1⋅T^2 + ... +] Number of neutrons emitted per fission from the k-th energy group. `{transport, diffusion}`

**chi(k)** [a0 + a1⋅T  + a1⋅T^2 + ... +] Fraction of fission neutrons emitted in the k-th energy group. `{transport, diffusion}`

**fission(k)** [a0 + a1⋅T  + a1⋅T^2 + ... +] Fission macroscopic cross section for the k-th energy group. `{transport, diffusion}`

**total(k)** [a0 + a1⋅T  + a1⋅T^2 + ... +] Total macroscopic cross section for the k-th energy group. `{transport, diffusion}`

**scattMatrix(k, j)** [a0 + a1⋅T  + a1⋅T^2 + ... +] Scattering matrix from the k-th energy group to the j-th one. `{transport, diffusion}`

**diffCoeff(k)** [a0 + a1⋅T  + a1⋅T^2 + ... +] Neutron diffusion coefficient for the k-th energy group. `{diffusion}`

**thermal_conductivity** [a0 + a1⋅T  + a1⋅T^2 + ... +] Thermal conductivity. `{heat}`

### Solvers section keywords

**accuracy:** [*accuracy*] Solver accuracy `{diffusion, transport, heat, kinetics, coupled}`

**max_iteration_number:** [*max*] Solver maximum iteration number `{diffusion, transport, heat, kinetics, coupled}`

**albedo:** [*albedo*] [*a_left a_right*] Neutron albedo. For slab geometry and diffusion solver, it is possible to use different albedos for the left and right boundaries. For the diffusion code periodic boundary conditions are available choosing 2.0 and 2.0 as values for the slab case `{diffusion, transport}`

**energies:** [*energies*] Number of neutron energies. `{diffusion, transport}`

**heat_boundary_conditions:** [*a_left b_left c_left a_right b_right c_right*] [*a_right b_right c_right*] Heat transfer boundaries conditions. 6 parameters are needed for the slab geometry case, 3 parameters for the cylindrical and spherical ones. `{heat}`

```
A = 1 B = 0   C = Tw     Dirichlet condition
A = 0 B = 1   C = q''w   Neumann condition
A = 1 B = 1/h C = Tf     Mixed condition
```

**direction:** [*forward or adjoint*] Forward or adjoint calculation. `{diffusion}`

**eigenmodes:** [*fundamental or all*] Calculates only the fundamental eigenmodes or all of them. `{diffusion, transport}`

### Plots section keywords

**plots:** [*neutronflux adjointflux temperature powerdensity*] Generates plots for the aforementioned quantities. `{diffusion, transport, heat, coupled}`

### Comments

ALMOST supports single-line and inline comments. All characters following *%* are ignored by the C++ compiler.