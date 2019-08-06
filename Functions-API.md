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
`positions` | Electric charge of each particle | `VecArr`
`charges` | Electric charge of each particle | `std::vector<Real>`
`dx, dy` | Cell size | `double, double`
`Nx, Ny` | Grid size of the system | `int, int`
`N` | Number of particles | `int`

# Potential function
```c++
VecArr potential(const VecArr& rho, const Real& dx, const Real& dy, 
                 const Int& Nx, const Int& Ny);
```

Parameter | Description | Type / Shape
--- | --- | ---
`rho` | Charge density on each node | `VecArr`
`dx, dy` | Cell size | `double, double`
`Nx, Ny` | Grid size of the system | `int, int`

# Field on nodes function
```c++
VecVecArr fieldNodes(const VecArr& phi, const Real& dx, const Real& dy, 
                     const Int& Nx, const Int& Ny);
```

Parameter | Description | Type / Shape
--- | --- | ---
`phi` | Electric potential on each node | `VecArr`
`dx, dy` | Cell size | `double, double`
`Nx, Ny` | Grid size of the system | `int, int`

# Field on particles function
```c++
VecArr fieldParticles(const VecVecArr& field, 
                      const VecArr& positions,
                      const std::vector<Int>& moves, 
                      const Real& dx, const Real& dy, 
                      const Int& Nx, const Int& Ny, const Int& N);
```

Parameter | Description | Type / Shape
--- | --- | ---
`field` | Electric potential on each node | `VecVecArr`
`positions` | Electric charge of each particle | `VecArr`
`moves` | Indexes of moving particles | `std::vector<int>`
`dx, dy` | Cell size | `double, double`
`Nx, Ny` | Grid size of the system | `int, int`
`N` | Number of particles | `int`

# Boris function
```c++
void boris(VecArr& velocities,
           const std::vector<Real>& QoverM,
           const std::vector<Int>& moves,
           const VecArr& E, const Array& B, 
           const Real& dt, const Int& N);
```

Parameter | Description | Type / Shape
--- | --- | ---
`velocities` | Velocities vector of each particle | `VecArr`
`QoverM` | q/m relation of each particle | `std::vector<Real>`
`moves` | Indexes of moving particles | `std::vector<int>`
`E` | Electric field acting on each particle | `VecArr`
`B` | Uniform external magnetic field | `Array`
`dt` | Time step | `double`
`N` | Number of particles | `int`

# Update function
```c++
void update(VecArr& positions,
           VecArr& velocities,
           const std::vector<Real>& QoverM,
           const std::vector<Int>& moves,
           const VecArr& E, const Array& B, 
           const Real& Lx, const Real& Ly, 
           const Real& dt, const Int& N);
```

Parameter | Description | Type / Shape
--- | --- | ---
`positions` | Positions vector of each particle | `VecArr`
`velocities` | Velocities vector of each particle | `VecArr`
`QoverM` | q/m relation of each particle | `std::vector<Real>`
`moves` | Indexes of moving particles | `std::vector<int>`
`E` | Electric field acting on each particle | `VecArr`
`B` | Uniform external magnetic field | `Array`
`Lx, Ly` | Length of the system | `int, int`
`dt` | Time step | `double`
`N` | Number of particles | `int`

# Outphase function
```c++
void outphase(const Real& direction,
              VecArr& velocities,
              const std::vector<Real>& QoverM,
              const std::vector<Int>& moves,
              const VecArr& E, const Array& B, 
              const Real& dt, const Int& N);
```

Parameter | Description | Type / Shape
--- | --- | ---
`direction` | Either forward or backwards outphase | `double`
`velocities` | Velocities vector of each particle | `VecArr`
`QoverM` | q/m relation of each particle | `std::vector<Real>`
`moves` | Indexes of moving particles | `std::vector<int>`
`E` | Electric field acting on each particle | `VecArr`
`B` | Uniform external magnetic field | `Array`
`dt` | Time step | `double`
`N` | Number of particles | `int`
