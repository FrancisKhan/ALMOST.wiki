### Running an ALMOST calculation

ALMOST needs 3 input arguments to run: an input file, an output one and the level of logging. There are 5 levels of logging, they regulate the amount of information the user wants to print in the output file.

#### Levels of logging:
CRITICAL \
ERROR \
WARN \
INFO \
DEBUG \
TRACE

#### A typical ALMOST calculation can be run on Linux with the following command from the bash:
*./app/almost inputs/coupledTest1.txt outputs/Out_coupledTest1.txt CRITICAL*

#### while on Windows ALMOST can be run from the command prompt with a similar one:
*almost.exe input.txt output.txt CRITICAL*

### Simple neutron diffusion stand-alone calculation

This is a 2.0-meter slab reactor with a reflective boundary condition on the left and a zero incoming flux condition of the right.
The spatial domain is divided into 50 cells of material *M1*. The solver performs the calculation with two energy groups.

```
solvers diffusion

geometry  slab
mesh 50 2.0 M1

material M1

ni(1)         2.44699e+00
chi(1)        1.00000e+00
fission(1)    2.29150e-05
total(1)      2.20503e-01
diffCoeff(1)  1.80322e+00

ni(2)         2.43670e+00
chi(2)        0.00000e+00
fission(2)    4.45925e-04
total(2)      2.59267e-01
diffCoeff(2)  1.35912e+00

scattMatrix(1, 1) 2.17902e-01
scattMatrix(1, 2) 2.33725e-03
scattMatrix(2, 1) 1.32951e-05
scattMatrix(2, 2) 2.58622e-01

solver diffusion
accuracy 1.0E-8
max_iteration_number 20
albedo 1.0 0.0
energies  2
```

### Simple heat transfer stand-alone calculation

This is a 0.1-meter cylindrical model with a fixed temperature boundary condition of the right (T = 20 C).
The spatial domain is divided into 20 cells of material *M1*. In this case, it is worth noting how the thermal conductivity is temperature-dependent. Its value can be expressed as a polynomial function: *a0 + a1⋅T  + a1⋅T^2 + ... +*

```
solvers heat

geometry cylinder
mesh 20 0.1 M1
temperatures 20.0 20 
heat_sources 500000.0 20

material M1
thermal_conductivity 22.00345 0.023

solver heat
accuracy 1.0E-8
max_iteration_number 20
heat_boundary_conditions 1.0 0.0 20.0
```

