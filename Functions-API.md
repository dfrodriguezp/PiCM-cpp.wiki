In the `functions.cc` file are implemented the following functions related to the PIC algorithm:

`density()`: returns the charge density on each node of the system.

`potential()`: returns the electric potential on each node of the system.

`fieldNodes()`: returns the electric field components x, y, and z on each node of the system.

`fieldParticles()`: returns the electric field components x, y, and z acting on each particle.

`boris()`: performs the Boris algorithm on the velocities of the particles.

`update()`: updates the velocity and positions of the particles.

`outphase()`: performs the leapfrog scheme on the velocities.


# Density function
```c++
VecArr density(const VecArr &positions,
               const std::vector<Real> &charges, const Real &dx,
               const Real &dy, const Int &Nx, const Int &Ny, const Int &N);
```

Parameter | Description | Type / Shape
--- | --- | ---
`NGx, NGy` | Grid size of the system | `int, int`
`dx, dy` | Cell size | `float, float`
`hx, hy` | Particles coordinates on each node | `float, float`
`currentNodesX, currentNodesY` | Origin node for each cell | `numpy.ndarray (NP, ), numpy.ndarray (NP, )`
`nxtX, nxtY` | Neighbor nodes of each origin node | `numpy.ndarray (NP, ), numpy.ndarray (NP, )`
`indexesInNode` | Particles indexes for each origin node | `numpy.ndarray (NGx * NGy, )`
`charges` | Electric charge of each particle | `numpy.ndarray (NP, )`

# Potential function
```python
def potential(NGx, NGy, dx, dy, rho):
```

Parameter | Description | Type / Shape
--- | --- | ---
`NGx, NGy` | Grid size of the system | `int, int`
`dx, dy` | Cell size | `float, float`
`rho` | Charge density on each node | `numpy.ndarray (NGx, NGy)`

# Field on nodes function
```python
def field_n(NGx, NGy, dx, dy, phi):
```

Parameter | Description | Type / Shape
--- | --- | ---
`NGx, NGy` | Grid size of the system | `int, int`
`dx, dy` | Cell size | `float, float`
`phi` | Electric potential on each node | `numpy.ndarray (NGx, NGy)`

# Field on particles function
```python
def field_p(NP, dx, dy, E_n, currentNodesX, currentNodesY, hx, hy, nxtX, nxtY, move_indexes):
```

Parameter | Description | Type / Shape
--- | --- | ---
`NP` | Number of particles | `int`
`dx, dy` | Cell size | `float, float`
`E_n` | Electric potential on each node | `numpy.ndarray (NGx, NGy, 3)`
`currentNodesX, currentNodesY` | Origin node for each cell | `numpy.ndarray (NP, ), numpy.ndarray (NP, )`
`hx, hy` | Particles coordinates on each node | `float, float`
`nxtX, nxtY` | Neighbor nodes of each origin node | `numpy.ndarray (NP, ), numpy.ndarray (NP, )`
`move_indexes` | Indexes of moving particles | `numpy.ndarray`

# Boris function
```python
def boris(v1, v2, velocities, QoverM, E_p, dt, move_indexes):
```

Parameter | Description | Type / Shape
--- | --- | ---
`v1, v2` | Auxiliary vectors | `numpy.ndarray, numpy.ndarray`
`velocities` | Velocities vector of each particle | `numpy.ndarray (NP, )`
`QoverM` | q/m relation of each particle | `numpy.ndarray (NP, )`
`E_p` | Electric field acting on each particle | `numpy.ndarray (NP, 3)`
`dt` | Time step | `float`
`move_indexes` | Indexes of moving particles | `numpy.ndarray`

# Update function
```python
def update(v1, v2, positions, velocities, QoverM, E_p, dt, Lx, Ly, move_indexes):
```

Parameter | Description | Type / Shape
--- | --- | ---
`v1, v2` | Auxiliary vectors | `numpy.ndarray, numpy.ndarray`
`positions` | Position vector of each particle | `numpy.ndarray (NP, )`
`velocities` | Velocity vector of each particle | `numpy.ndarray (NP, )`
`QoverM` | q/m relation of each particle | `numpy.ndarray (NP, )`
`E_p` | Electric field acting on each particle | `numpy.ndarray (NP, 3)`
`dt` | Time step | `float`
`Lx` | Width of the system | `float`
`Ly` | Height of the system | `float`
`move_indexes` | Indexes of moving particles | `numpy.ndarray`

# Outphase function
```python
def outphase(v1, v2, direction, velocities, QoverM, E_p, dt, move_indexes):
```

Parameter | Description | Type / Shape
--- | --- | ---
`v1, v2` | Auxiliary vectors | `numpy.ndarray, numpy.ndarray`
`direction` | Either forward or backwards outphase | `int`
`velocities` | Velocity vector of each particle | `numpy.ndarray (NP, )`
`QoverM` | q/m relation of each particle | `numpy.ndarray (NP, )`
`E_p` | Electric field acting on each particle | `numpy.ndarray (NP, 3)`
`dt` | Time step | `float`
`move_indexes` | Indexes of moving particles | `numpy.ndarray`
