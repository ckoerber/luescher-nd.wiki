# The Challenge

![Limits for computations](https://github.com/ckoerber/luescher-nd/blob/master/docs/figures/limits.jpeg?raw=true)

Is it possible to go full circle (from any starting point) and receive consistent results?

# Glossary

Term | Meaning 
---|---
Standard Lüscher | Lüschers equation just like in his original papers. Translating continuum finite volume energy levels to SO(3) scattering information (phase shifts).
Cartesian Lüscher | Lüschers equation modified such that the cutoff of the zeta function and the corresponding counter terms are explicitly computed in a cartesian (non-spherical!) volume.
Dispersion Lüscher | Lüschers equation modified such that the cutoff of the zeta function is related to the lattice spacing and computed in a cartesian volume. The momenta which enter the zeta function are the momenta present on the lattice.
ERE | Effective range expansion or phase shifts in the continuum and infinite volume (physical)

# ToDo & Open Questions

* [@ckoerber] Check that remaining residuals of the ERE for the unitary limit determined by dispersion Lüscher are related to finite volume -> repeat computations for larger volumes
* Which arrow corresponds to dispersion Lüscher?
* Why does dispersion Lüscher apparently improve the computed ERE but not for the separable potential?
* How to map discrete phase shifts [O_h(UV)] to the ERE?
* Try to go full circle with contact interaction
* [@tluu] Are there unphysical bound states in presence of discretization?
* Three-particle bound states at unitarity with the help of Ken at. el.?
    * Do we want to follow up on that?
    * What are the computational constraints?
* [@ckoerber]Unitary limit for many-particles -> Bertsch parameter.
    * Benchmark HMC
* What do we want to publish how and when?
    * Tuning at unitarity (how to obtain unitarity)
    * Tuning long-range potentials (how to consistently put things on the finite lattice)
    * Computing the Bertsch parameter (applying unitarity in many-particle systems)
    * Efimov physics -- excited states and volume scaling 
