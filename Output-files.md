In this page, we present the format of each output file.

### Energy `(energy.dat)`

This file contains the results for the energy of the system on each step of the simulation. It is located in the `energy/` directory inside the `"output"` path that you define in the JSON file. It consists of three columns (step, kinetic energy, and electrostatic energy), and `steps` rows.

The energy folder is the only one that is always created in a simulation. The next results directories are created only if you include them in the JSON file.

### Particles positions `(space/step_STEPNUMBER_.dat)`

Inside this folder, you can find multiple `.dat` files, with the position (x, y) of all the movable particles for different time steps. More clearly, one `.dat` file for one time step.

### Particles velocities `(velocities/step_STEPNUMBER_.dat)`

This folder follows the same behavior mentioned before. Each `.dat` file contains the velocity (vx, vy, vz) of all movable particles.

### Phase space `(phase_space/step_STEPNUMBER_.dat)`

More of the same. This time, each `.dat` file contains both the position and velocity of all movable particles, i.e., a total of five columns.

### Electric potential `(phi/step_STEPNUMBER_.dat)`

This folder contains the information about the electric potential values for each node of the grid. This means that each `.dat` file consists of three columns, an x position, y position and the phi value. Same as before, each file represents a single time step, in order to have the temporal evolution.

### Charge density `(rho/step_STEPNUMBER_.dat)`

This folder works the same as the `phi` folder. The only difference is that it stores the value for the charge density instead.

### Electric field `(Efield/step_STEPNUMBER_.dat)`

Finally, in the `Efield/` folder, are the files that store the electric field components on each node. It workds the same as the other folders. This time it has four columns: x position, y position, Ex, and Ey; where Ex, and Ey are the *x* and *y* components of the electric field.



