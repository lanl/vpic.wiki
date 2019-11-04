VPIC input decks are arbitrary C++ code, that get compiled into the simulation during the second pass of a 2-stage compile. This means they are very powerful, but great care must be taken.

## Structure 

The decks are comprised of different sections, each of which is documented below. A great first deck to read for some examples and documentation is [the sample harris deck](https://github.com/lanl/vpic/blob/master/sample/harris).

### Initialization (`begin_initialization`)

### Diagnostics (`begin_diagnostics`)

### Globals (`begin_globals`)

### Custom Particle Injection (`begin_particle_injection`)

### Custom Current Injection (`begin_current_injection`)

### Custom Field Injection (`begin_field_injection`)

### Custom Particle Collisions (`begin_particle_collisions`)