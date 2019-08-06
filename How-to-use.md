## Requirements

You need the `g++` compiler, along with the `jsoncpp` library. To install them, type the following command in the console

```bash
$ sudo apt install g++ libjsoncpp-dev
```

Additionally, you need **Python3** with the following modules:

- NumPy
- Click
- Matplotlib

These can be installed via

```bash
$ pip install numpy click matplotlib
```

or

```bash
$ conda install numpy click matplotlib
```

<u>**Note: unfortunately, the current version of the program is only suitable for linux-based systems.**</u>

Of course, you must know how to build said JSON file and what it contains. This will be explained below.


## The JSON file

A JSON file with all the necessary input parameters is needed to perform the simulation. Here, each of these parameters is explained.

```json
{
    "N": 1000,
    "steps": 100,
    "grid_size": [
        64,
        64
    ],
    "ss_frequency": 10,
    "dt": 0.05,
    "sys_length": [
        64,
        64
    ],
    "output": "path/to/results",
    "sample": "path/to/sample/sample.dat",
    "results": [
        "space",
        "velocities",
        "phase_space",
        "electric_potential",
        "electric_field",
        "charge_density"
    ],
    "Bfield": [
        0.0,
        0.0,
        0.0
    ]
}
```

* `N`: total number of particles of the system. It must be an integer and it must match the number of rows in the sample file. Default value is `None`. It must be provided.

* `grid_size`: number of grid points in the *x* and *y* dimensions. It must be a list with exactly two integers. Default value is `[16, 16]`.

* `sys_length`: length of the system in the *x* and *y* dimensions. It must be a list with exactly two floats. Default value is `[1.0, 1.0]`.

* `steps`: total number time steps for the simulation. It must be an integer. Default value is `50`.

* `dt`: time step. It must be a float. Default value is `0.1`.

* `ss_frequency`: snapshot frequency. It sets the frequency with which the simulation data is saved. For instance, a value of 10 means that each 10 time steps, data of the simulation is saved. It must be an integer. Default value is `10`.

* `Bfield`: constant external magnetic field. It must be a list with three floats. Default value is `[0.0, 0.0, 0.0]`.

* `output`: path to the folder where the simulation data shall be saved. It must be a string. Default value is a folder named `"data"`.

* `sample`: path to the sample file. It must be a string. Default value is `None`. It must be provided.

* `results`: simulation data to be saved for each writing step aside from energy. It must be a list of strings. It is an empty list by default. The options are:
  * `"space"`: saves positions for all movable particles.
  * `"velocities"`: saves velocities for all movable particles.
  * `"phase_space"`: saves both positions and velocities for all movable particles in the same file.
  * `"electric_potential"`: saves electric potential for all grid points.
  * `"electric_field"`: saves electric field components for all grid points.
  * `"charge_density"`: saves charge density for all grid points.

## The sample file

The sample file is a `.dat` file that contains the initial state of the system. The number of rows must be the same as the number of particles of the system. Moreover, it must contain seven columns with the following information for each particle: position (*x*, *y*), velocity (*vx*, *vy*, *vz*), charge over mass ratio, and whether it is a movable particle or not.

For the position, one should be careful that the *x* and *y* values are not larger than the length of the system (*Lx*, *Ly*), this will lead to an error. Furthermore, the charge over mass ratio should be only _**+1.0**_ or _**-1.0**_, since we are working with reduced units. Finally, the value for the last column must be _**1**_ if the particle is movable or _**0**_ if it is not.

A sample file for a single mobile particle should look like the following

```
# x y vx vy vz QoverM move
13.932362211619225 31.23749928000475 0.0 0.0 0.0 -1.0 1
```
## Create your own initial state

In this repository, we provide two scripts to create the files needed for a simulation for two different phenomena. The script `build_random_sample.py` creates a system of particles with initial random positions and velocities; and the script `build_two_stream.py` creates a system of two counter-streaming groups of electrons with a fixed background of ions. Both scripts create a sample file with a `.dat` extension and a JSON file, according with the specifications provided in this wiki for both files.

If you want to simulate a different type of phenomenon, we encourage you to follow a similar approach, i.e. create a script (in the programming language you feel most comfortable), where you define the initial state of the particles (positions and velocities) as you need. Then, write that initial state to a `.dat` file, and the simulation parameters to a JSON file. Again, following the format described for these files above.