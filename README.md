# Symmetric Directional Coupler (Silicon Photonics)

FDTD model of a symmetric directional coupler with S-bends on all four ports, at 1550 nm.

Part of my silicon photonics training at the Federal University of Campina Grande (UFCG), in the LIHM lab with VIRTUS-CC, 2024–2025. Simulations use the Ansys Lumerical Python API (`lumapi`), so a Lumerical license is needed to run them. Notebook comments and plot titles are in Portuguese.

`Acoplador Direcional.ipynb` builds the geometry, runs the FDTD solver, plots the field profile and the transmission at each port, sweeps the coupling length to find the 50/50 point, and simulates the chosen length from 1500 to 1600 nm. `Acoplador Direcional.dat` holds the exported S-parameters, which the circuit simulations in [silicon-photonics-mach-zehnder](https://github.com/EdilbertoElias/silicon-photonics-mach-zehnder) use.
