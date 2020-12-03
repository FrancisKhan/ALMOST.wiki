

### Input structure

Every ALMOST input follows the same structure, made of three sections:
* main
* materials
* solvers

ALMOST reads only what it needs, if something is superfluous it will be ignored. If something is missing ALMOST will complain in the output with a message. Every input parameter read by ALMOST will be printed in the output file.

In case there are doubts over the parameters' dimensions, they can be seen in the output file.

### Main section keywords

Not all of these parameters are needed by every solver.

**solvers:** [*diffusion, transport, heat, kinetics*] in principle it can be any subset of the four, however, not all combinations are possible at the moment. Some of them have little practical interest

**geometry:** [*slab, cylinder, spherical*] 1-D system geometry

**mesh:** [*number of intervals, cell dimension, material name*] The spatial domain can be described using these triplets one after the other. For instance, 30 1.0 M1 means that material M1, with a dimension of 1.0 meters, will be divided into 30 intervals

**temperatures:** [*temperatures, number of intervals*] [*temperatures*] Temperatures can be expressed by pairs or single values. In the first case, the value expressed by the first element of the pair will be repeated a number of times equal to the value of the second element of the pair. For instance. 30.0 3 means 30.0 30.0 30.0. It is important that the total number of temperatures is equal to the total number of intervals specified in the mesh keyword

**heat_sources:** [*heat_sources, number of intervals*] [*heat_sources*] Heat source densities can be expressed by pairs or single values. In the first case, the value expressed by the first element of the pair will be repeated a number of times equal to the value of the second element of the pair. For instance. 30.0 3 means 30.0 30.0 30.0. It is important that the total number of heat source densities is equal to the total number of intervals specified in the mesh keyword

**power:** [*thermal power*] Thermal power value

**alpha:** [*mean generation time of the reactor*] Mean generation time of the reactor

**lambda:** [*lambda1 ... lambda6*] Delayed neutrons group fractions

**beta:** [*beta1 ... beta6*] Delayed neutrons group decay constants

**times:** [*number of intervals, times*] Times can be expressed by pairs. For instance, 5 10.0 means 0.0 2.0 4.0 6.0 8.0 10.0. It is important that the total number of time intervals is equal to the total number of reactivity values specified in the reactivities keyword

**reactivities** [*r1 ... rn*] Reactivity values. It is important that the total number of reactivity values is equal to the total number of time intervals specified in the times keyword

### Materials section keywords

Coming soon...

### Solvers section keywords

Coming soon...

### Comments

ALMOST supports single-line and inline comments. All characters following *%* are ignored by the C++ compiler.