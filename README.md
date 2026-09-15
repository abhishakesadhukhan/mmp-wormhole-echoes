# mmp-wormhole-echoes
# Echoes and quasinormal modes of the MMP traversable wormhole

Code accompanying *Echoes of the Maldacena-Milekhin-Popov Traversable Wormhole*,
R. Mondal and A. Sadhukhan (arXiv:2511.22671).

`MMP_wormhole_echoes_git.ipynb` reproduces the numerical results, tables and figures in the
paper.

## Running it

Open the notebook in Jupyter, or upload it to Google Colab, and run the cells in order.
It takes about five minutes end to end. The two slowest cells are the time-domain
cross-check and the convergence sweep, roughly two minutes each.

Requirements are `numpy`, `scipy`, `mpmath` and `matplotlib`. All are preinstalled on
Colab, and the first cell installs `mpmath` if it is missing. There are no external data
files. Each figure is written to the working directory as its own PNG, one panel per
file, so that multi-panel layouts can be assembled in the LaTeX source.

## What the calculation does

The wormhole has a potential barrier in each mouth, peaked at the extremal photon-sphere
radius `r = 2 r_e`. Each barrier is only about 100 units wide in the tortoise coordinate,
but the throat between them is about 1e35 units wide, so evolving a wave across the whole
cavity is not possible on any grid.

The problem is therefore split in two. The scattering off a single barrier is solved
exactly by Numerov integration on an ordinary domain of a few thousand units, giving the
amplitude reflection and transmission coefficients `beta(omega)` and `kappa(omega)`. The
multiple reflections between the two barriers are then summed in closed form. The cavity
width never has to be discretised, and enters only through the echo arrival times
`T_m = (2m+1) D`.

`beta` and `kappa` are the amplitude reflection and transmission coefficients throughout.
`r` and `t` are reserved for the areal radius and the time coordinate, as in the paper.

## Validation

The Numerov solver is checked three ways inside the notebook.

- Against the exactly solvable Poschl-Teller barrier, where the transmission coefficient
  is known in closed form. Agreement is at the 1e-11 level, as is unitarity.
- Against refinement of the domain half-width `X` and the step `h`.
- Against an independent leapfrog time-domain evolution of the real MMP barrier. This
  shares no code with the frequency-domain solver and tests the phases of `beta` and
  `kappa`, not only their moduli.

Separately, the scalar photon-sphere quasinormal modes are compared against the exact
extremal Reissner-Nordstrom values of Onozawa, Mishima, Okamura and Ishihara
(Phys. Rev. D 53, 7033, gr-qc/9603021). At `l = 1` and `l = 2` they agree to a few
hundredths of a percent.

## Figures

Part I, background and potentials:

| File | Content |
|---|---|
| `potentials_r_scalar.png`, `potentials_r_gauge.png` | mouth potentials against `r` |
| `junction_zoom_scalar.png`, `junction_zoom_gauge.png` | zoom near the junction |
| `potentials_tortoise_scalar.png`, `potentials_tortoise_gauge.png` | barrier in the tortoise coordinate |
| `global_potential.png` | global potential across throat and mouth, log-log |
| `potentials_loglog_l1.png`, `potentials_loglog_l5.png` | potentials across the junction at `l = 1` and `l = 5` |
| `barrier_profile_tortoise.png` | scalar against gauge barrier at `l = 1, 3, 7` |
| `global_potential_schematic.png` | schematic of the two-barrier cavity |

Part II, scattering and echoes:

| File | Content |
|---|---|
| `scattering_transmission.png`, `scattering_wkb_error.png`, `scattering_phases.png` | first look at the single-barrier amplitudes |
| `numerov_validation_poschl_teller.png`, `numerov_validation_residuals.png` | validation against the exact solution |
| `fdtd_check_*.png` (4 files) | independent time-domain check |
| `transmission_linear.png`, `transmission_log.png`, `transmission_powerlaw.png` | transmission against both WKB approximations |
| `echo_waveforms_scalar.png`, `echo_waveforms_gauge.png` | echo waveforms |
| `echo_amplitudes.png`, `echo_energy.png`, `cavity_energy_leakage.png` | echo amplitudes and energy budget |
| `echo_spectra_scalar.png`, `echo_spectra_gauge.png` | echo spectra |
| `echo_ldep_amplitudes.png`, `echo_ldep_ratio.png`, `echo_ldep_barrier_top.png` | multipole dependence |
| `echo_bdep_amplitudes.png`, `echo_bdep_energy.png` | pulse-width dependence |

Part II, quasinormal modes:

| File | Content |
|---|---|
| `cavity_transmission_scalar.png`, `cavity_transmission_gauge.png` | Fabry-Perot resonance comb |
| `qnm_cavity_damping.png`, `qnm_cavity_quality.png` | damping per round trip and quality factor of the cavity modes |
| `qnm_photonsphere_scalar.png`, `qnm_photonsphere_gauge.png` | single-mouth ringdown |

## Tables

Every table in the paper is printed to standard output by the cell that computes it.

## A note on the quasinormal-mode extraction

The cavity modes are obtained analytically. The pole condition of the Fabry-Perot
transfer function separates into a modulus part and a phase part, and because the damping
is some 33 orders of magnitude smaller than the scale on which `beta(omega)` varies,
`beta` can be evaluated on the real frequency axis. No search in the complex plane is
needed.

The photon-sphere modes cannot be found that way. A quasinormal mode has
`Im(omega) < 0`, and off the real axis the unwanted solution of the wave equation grows
exponentially along the inward integration direction while the outgoing solution decays.
The coefficient one needs is the small one, and it is lost to roundoff. Enlarging the
domain makes it worse. These modes are therefore measured from the time-domain ringdown,
which never leaves real time.

That fit needs care at high `l`. The barrier is tall, little of the pulse gets through,
and the early part of the weak transmitted tail is still contaminated by the direct pulse.
Fitting there biases the damping rate low, increasingly so with `l`. The notebook fits
only late windows, normalises each window by its own peak, seeds and bounds the parameters
from the WKB estimate, and rejects any window whose residual is too large. Fitting later
still does not help, because the signal drops below useful precision and the slow
power-law tail takes over.

## License

Released under the MIT License. If you use this code, please cite the paper above.

