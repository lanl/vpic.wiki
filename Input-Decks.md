VPIC input decks are arbitrary C++ code, that get compiled into the simulation during the second pass of a 2-stage compile. This means they are very powerful, but great care must be taken.

## Structure 

The decks are comprised of different sections, each of which is documented below. A great first deck to read for some examples and documentation is [the sample harris deck](https://github.com/lanl/vpic/blob/master/sample/harris).

### Initialization (`begin_initialization`)

The code inside the `begin_initialization` block is called before the main simulation loop, and is used to set-up the desired simulation. The following is true when the initialization is called:

- MPI has been initialized 
- The random number generated has been seeded (based on unique rank)
- There is a blank grid created for the user

The user is then expected to:

- Define the contents of the grid (`define_periodic_grid()`)
- Define units and timestep (`define_units()`, `define_timestep()`)
- Define the materials and particle species. (`define_material()`)
- Load the initial field (`define_field_array()`, `set_region_field()`)
- Insert the default particle populations (`inject_particle()`)
- Set domain boundary conditions (`set_domain_field_bc`, `set_domain_particle_bc`)

### Diagnostics (`begin_diagnostics`)

### Globals (`begin_globals`)

### Custom Particle Injection (`begin_particle_injection`)

### Custom Current Injection (`begin_current_injection`)

### Custom Field Injection (`begin_field_injection`)

### Custom Particle Collisions (`begin_particle_collisions`)

## How it works

Each of the above functions (`begin_xxx`) is really a C pre-processor macro which expands to be a named member function of the `vpic_simulation` class (see `.deck/wrapper.h`). When the input deck is compiled against the core vpic library, the code inside the input deck is inserted as the body of those member functions. If for example you wanted to see when and where in the code `begin_initialization` is called, you must first determine that it really aliases `vpic_simulation::user_initialization`, and instead see where that is used.