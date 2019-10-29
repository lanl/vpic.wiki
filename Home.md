# VPIC

Welcome to the VPIC wiki.

This is very much a work in progress, but best efforts will be made to ensure it contains useful information and is kept up to date.

## Simulated Devices

**MRX (PPPL):**
Roytershteyn, V., Daughton, W., Dorfman, S., Ren, Y., Ji, H., Yamada, M., ... & Bowers, K. J. (2010). Driven magnetic reconnection near the Dreicer limit. Physics of Plasmas, 17(5), 055706.
Roytershteyn, V., Dorfman, S., Daughton, W., Ji, H., Yamada, M., & Karimabadi, H. (2013). Electromagnetic instability of thin reconnection layers: Comparison of three-dimensional simulations with MRX observations. Physics of Plasmas, 20(6), 061212.

**FLARE (PPPL):**
Stanier, A., Daughton, W., Le, A., Li, X., & Bird, R. (2019). Influence of 3D plasmoid dynamics on the transition from collisional to kinetic reconnection. Physics of Plasmas, 26(7), 072121.

**TREX (Wisconsin):**
Greess, S., Egedal, J., Stanier, A., Olson, J., Daughton, B., Le, A., ... & Forest, C. (2019). New Milestones in Comparing Experimental and Simulated Reconnection: Results from TREX and Cylindrical VPIC. Bulletin of the American Physical Society.
Endrizzi, D., Forest, C., Stanier, A., Egedal, J., & Olson, J. (2018). Theta Pinch Collisionless Shock Experiment on the Big Red Ball. In APS Meeting Abstracts.

**LAPD (UCLA):**
Sauppe, J. P., & Daughton, W. (2018). Kinetic-scale flux rope reconnection in periodic and line-tied geometries. Physics of Plasmas, 25(1), 012901.

**MMS mission observations (NASA):**
Wetherton, B. A., Egedal, J., Lê, A., & Daughton, W. (2019). Validation of anisotropic electron fluid closure through in situ spacecraft observations of magnetic reconnection. Geophysical Research Letters, 46(12), 6223-6229.

## Code Features:

- Supported Particle Boundary Conditions: periodic, reflecting, absorbing, maxwellian (not included in release), and custom.
- Particle sorting: In- and out-of- place
- Collisions (binary/unary): Takizuka-abe, large_angle_coulomb, langevin, hardsphere
- Divergence cleaning
- Custom particle injection
- Custom current injection
- Custom field injection
- User provided diagnostics

## Other Documentation: 

The following sections contains some interesting reading: 
- [Compiler Flags](https://github.com/lanl/vpic/wiki/Compiler-Flags)
- [Functionality Wishlist](https://github.com/lanl/vpic/wiki/Wishlist)
- [FAQ](https://github.com/lanl/vpic/wiki/FAQ)

If you have any additional you think should be shown on this page, please create an issue or contact @rfbird