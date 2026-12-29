# Collapse threshold of a four-dimensional traversable wormhole and its consequences for echoes: numerics

Code for the paper "Collapse threshold of a four-dimensional traversable wormhole and its consequences for echoes"
by R. Mondal and A. Sadhukhan. The wormhole is that of Maldacena, Milekhin and Popov (MMP).

`mmp_wormhole_numerics.ipynb` computes the main numbers in the text and the two tables of numerical results, the arrival
times and clock rates of one quantum below the threshold and the cells of the proof by exhaustion. Its last part is that
proof, for one quantum at and above the threshold. The table of background parameters follows from the closed formulas
in the paper. The notebook does not draw the figures.

You need Python 3 with numpy, numba, joblib and jupyter.

It was run with Python 3.14.10, numpy 2.5.5, numba 0.68.1 and joblib 1.6.0.

Open the notebook and run the cells in order. This takes about 10 minutes on a ten-core Mac and longer on fewer
cores.

Units: `r_e = 1` for the scattering part, `E_b = L_wh = 1` for the collapse part.

Licence: MIT, see `LICENSE`.
