## Introduction

**Serpent to Almost Input Generator** is able to read Serpent output files and generate the Almost cross section input part. After that, the user only needs to add the geometry and the solvers' parameters.

![Serpent-to-Almost-Input-Generator](https://github.com/FrancisKhan/Wiki/blob/main/GUI_Picture.png)

If the model's neutron cross sections, to be simulated in Almost, are temperature-independent only one Serpent output file is needed. If there is a temperature dependence two or three Serpent files can be used to interpolate the neutron cross section temperature law. If two files, with respective temperatures, are fed to the application, a linear interpolation is going to be used to calculate the dependence. While a quadratic one is going to be used in case three Serpent files are read by the application. The temperatures can be inputted either in Celsius or Kelvin.

The application can handle also multiple materials having temperature dependences. The idea is just to use the same Serpent input file just with different temperatures for the materials of interest. 

## Application parameters:
* *Solver:* Diffusion or Transport (CPM). The cross sections will be prepared for Almost according to the selected solver.
* *Leakage correction:* True or False. If true is selected, the cross sections will account for the leakage effect.
* *Transport correction:* True or False. If true is selected, the transport cross sections, for the diffusion solver, will be modified to account for linear scattering anisotropies. While for the transport (CPM) solver case, the total cross sections and scattering matrices will be modified.