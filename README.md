# mmp-wormhole-echoes

This repository has the code for our paper

R. Mondal and A. Sadhukhan, *Echoes of the Maldacena-Milekhin-Popov traversable wormhole*, arXiv:2511.22671.

All the numerics of the paper are in one notebook, `mmp_echoes.ipynb`. It computes the scattering of a massless scalar and a test U(1) field off one mouth of the MMP wormhole, sums the reflections into the echo train, finds the cavity and photon-sphere quasinormal modes, and works out the energy budget and the lifetime of the wormhole in a thermal bath. Every data figure in the paper comes from it, except the schematic of the two barriers. So does every number, apart from the ones the paper works out by hand from printed values.

The notebook is saved with its outputs. You can look at the numbers and plots without running anything.

## Running the notebook

You need Python 3 with numpy, scipy, mpmath, matplotlib and numba. On Google Colab all of these are already installed. Run the cells from top to bottom, since later cells use results from earlier ones. The 20-digit cross-check after the convergence tests is optional. Nothing after it depends on it.

The saved outputs were produced with Python 3.13.18, numpy 2.5.3, scipy 1.18.1, mpmath 1.3.0, matplotlib 3.11.2 and numba 0.68.1.

## Units and parameters

The Background cell takes q, g, delta and the Planck length in cm, and prints the mouth radius r_e and the throat length L_wh in cm. After that we set r_e = 1 and G = c = 1, so lengths and times are in units of r_e and frequencies in units of 1/r_e. In the code `w` means omega r_e. The last three sections go back to cm, s, eV and K.

The paper uses two parameter sets. Set 1 has q = 1e33, l_p = 1.6e-33 cm, g = 1 and delta = 1e-6, the values of the first version of the paper. This gives r_e = 2.836 cm. Every number in cm, s, eV or K before the last section is for set 1. Set 2 has q = 1e25 with the same l_p, g and delta. This gives r_e = 2.836e-8 cm and a throat that a signal crosses in 47 years. Results for a single barrier depend only on omega r_e and g. Changing q only rescales r_e and moves the two barriers apart or together. Results in units of r_e that do not involve D, such as the transmission, the echo shapes and energies and the photon-sphere modes, are the same for both sets. The last section repeats every quantity that depends on q for both sets.

## Where things are

| Notebook section | Used in the paper for |
|---|---|
| Background | background parameters, matching at the junction |
| Potentials | the global potentials |
| Barrier separation D | half-length of the cavity |
| Single barrier, Numerov | the scattering solver and its test on an exactly solvable barrier |
| Checks: DOP853 and convergence | comparison with an adaptive integrator, convergence table, 20-digit cross-check |
| Leapfrog check | time-domain check of the amplitudes |
| Transmission through one barrier | transmission table and figure |
| Low frequency | low-frequency law and the Coulomb factor |
| Echo train | echoes of a pulse released in the throat |
| Pulse sent in from outside one mouth | echoes of a pulse sent in from outside |
| Dependence on l and on the pulse width | numbers quoted in the echo section |
| Two-barrier cavity | cavity resonances and quality factors |
| Photon-sphere QNMs of one mouth | ringdown of a single mouth |
| Physical scales; Binding energy and the energy of one quantum | time-scales, cosmological constant, energy of one quantum |
| Lifetime in a thermal bath | lifetime against temperature, its closed-form limits |
| Second parameter set | set 2, the comparison of the two sets, lifetime figure with the escape of trapped quanta, photons of the X-ray background |

## Citing

If you use the code, please cite the paper.

## License

MIT, see `LICENSE`.
