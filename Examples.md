### Running an ALMOST calculation

ALMOST needs 3 input arguments to run: an input file, and output one and the level of logging. There are 5 levels of logging, they regulate the amount of information the user wants to print in the output file.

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

### Neutron diffusion stand-alone calculation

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

### Neutron transport stand-alone calculation

This is a 6.082547-cm spherical reactor with a zero incoming flux condition of the right.
The spatial domain is divided into 12 cells of material *M1*. The solver performs the calculation with one energy group.

```
solvers transport

geometry  sphere
mesh 12 0.06082547 M1

material M1

ni(1) 2.84
chi(1) 1.0
fission(1) 0.081600
total(1) 0.32640
scattMatrix(1, 1) 0.225216

solver transport
accuracy 1.0E-8
max_iteration_number 30
albedo 0.0
energies  1
```

### Heat transfer stand-alone calculation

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

### Point kinetics stand-alone calculation

In this point kinetics example, the number of *reactivities* input entries has to be equal to the number of time points inputted with the *times* keyword. In this case, the 2 seconds time slot is divided into 200 intervals.  

```
solvers kinetics

power 1.0
alpha 0.00002
lambda 0.0127 0.0317 0.115 0.311 1.4 3.87
beta 0.000266 0.001491 0.001316 0.002849 0.000896 0.000182
times 200 2.0
reactivities 0.00000E+00 7.00000E-06 1.40000E-05 2.10000E-05 2.80000E-05 3.50000E-05 4.20000E-05 4.90000E-05 5.60000E-05 6.30000E-05 7.00000E-05 7.70000E-05 8.40000E-05 9.10000E-05 9.80000E-05 1.05000E-04 1.12000E-04 1.19000E-04 1.26000E-04 1.33000E-04 1.40000E-04 1.47000E-04 1.54000E-04 1.61000E-04 1.68000E-04 1.75000E-04 1.82000E-04 1.89000E-04 1.96000E-04 2.03000E-04 2.10000E-04 2.17000E-04 2.24000E-04 2.31000E-04 2.38000E-04 2.45000E-04 2.52000E-04 2.59000E-04 2.66000E-04 2.73000E-04 2.80000E-04 2.87000E-04 2.94000E-04 3.01000E-04 3.08000E-04 3.15000E-04 3.22000E-04 3.29000E-04 3.36000E-04 3.43000E-04 3.50000E-04 3.57000E-04 3.64000E-04 3.71000E-04 3.78000E-04 3.85000E-04 3.92000E-04 3.99000E-04 4.06000E-04 4.13000E-04 4.20000E-04 4.27000E-04 4.34000E-04 4.41000E-04 4.48000E-04 4.55000E-04 4.62000E-04 4.69000E-04 4.76000E-04 4.83000E-04 4.90000E-04 4.97000E-04 5.04000E-04 5.11000E-04 5.18000E-04 5.25000E-04 5.32000E-04 5.39000E-04 5.46000E-04 5.53000E-04 5.60000E-04 5.67000E-04 5.74000E-04 5.81000E-04 5.88000E-04 5.95000E-04 6.02000E-04 6.09000E-04 6.16000E-04 6.23000E-04 6.30000E-04 6.37000E-04 6.44000E-04 6.51000E-04 6.58000E-04 6.65000E-04 6.72000E-04 6.79000E-04 6.86000E-04 6.93000E-04 7.00000E-04 7.07000E-04 7.14000E-04 7.21000E-04 7.28000E-04 7.35000E-04 7.42000E-04 7.49000E-04 7.56000E-04 7.63000E-04 7.70000E-04 7.77000E-04 7.84000E-04 7.91000E-04 7.98000E-04 8.05000E-04 8.12000E-04 8.19000E-04 8.26000E-04 8.33000E-04 8.40000E-04 8.47000E-04 8.54000E-04 8.61000E-04 8.68000E-04 8.75000E-04 8.82000E-04 8.89000E-04 8.96000E-04 9.03000E-04 9.10000E-04 9.17000E-04 9.24000E-04 9.31000E-04 9.38000E-04 9.45000E-04 9.52000E-04 9.59000E-04 9.66000E-04 9.73000E-04 9.80000E-04 9.87000E-04 9.94000E-04 1.00100E-03 1.00800E-03 1.01500E-03 1.02200E-03 1.02900E-03 1.03600E-03 1.04300E-03 1.05000E-03 1.05700E-03 1.06400E-03 1.07100E-03 1.07800E-03 1.08500E-03 1.09200E-03 1.09900E-03 1.10600E-03 1.11300E-03 1.12000E-03 1.12700E-03 1.13400E-03 1.14100E-03 1.14800E-03 1.15500E-03 1.16200E-03 1.16900E-03 1.17600E-03 1.18300E-03 1.19000E-03 1.19700E-03 1.20400E-03 1.21100E-03 1.21800E-03 1.22500E-03 1.23200E-03 1.23900E-03 1.24600E-03 1.25300E-03 1.26000E-03 1.26700E-03 1.27400E-03 1.28100E-03 1.28800E-03 1.29500E-03 1.30200E-03 1.30900E-03 1.31600E-03 1.32300E-03 1.33000E-03 1.33700E-03 1.34400E-03 1.35100E-03 1.35800E-03 1.36500E-03 1.37200E-03 1.37900E-03 1.38600E-03 1.39300E-03 1.40000E-03

solver kinetics
accuracy 1.0E-5
max_iteration_number 30
```

### Diffusion - Heat transfer coupled calculation

This is a 1.0-meter cylindrical reactor with a zero incoming flux condition of the right. The spatial domain is divided into 50 cells of material *M1*. The diffusion solver performs the calculation with one energy group. The temperature-dependent thermal conductivity is defined with a linear law, while the neutron cross sections are defined with quadratic ones. It is worth noting that for coupled calculation, a new solver section, *coupled*, is needed to define solver parameters like the relaxation one.

```
solvers heat diffusion

geometry  cylinder
mesh 50 1.0 M1
thermal_power 100000.0
temperatures 323.75 50 

material M1
ni(1)         2.43753e+00
chi(1)        1.00000e+00
total(1)          1.1041841159099983e+000 +3.1991613333335125e-004 -1.9955555555558068e-007
fission(1)        5.2065890875687476e-003 -4.7201507499999920e-006 +2.9919444444444392e-009
diffCoeff(1)      1.0279444275348752e+000 -5.5794483500000566e-004 +3.4177222222223083e-007
scattMatrix(1, 1) 1.0893011093499998e+000 +3.3176466666667197e-004 -2.0666666666667593e-007
thermal_conductivity 22.0 0.001

solver heat
accuracy 1.0E-8
max_iteration_number 20
heat_boundary_conditions 1.0 0.0 323.75

solver diffusion
accuracy 1.0E-5
max_iteration_number 100
albedo 0.0
energies 1

solver coupled
accuracy 1.0E-6
max_iteration_number 40
relaxation_parameter 0.6
```

