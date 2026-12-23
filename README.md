# Fe-Si data

## Contents
- `alat_magn_curve`: grids for the lattice constant a(T, c) and magnetization m(T, c).
- `SGPM`: EMTO-KGRN SGPM 2-, 3- and 4-site interactions (mRy) on the (c, a) grid for FM, PM (DLM) and mTc (partial DLM). `manifest.csv` maps each file to its state, c, a and m.
  - `alat_example`: pair interactions vs. lattice constant for FM Fe-1%Si.
- `MC`: Monte Carlo (MC) example for Fe-12%Si, FM and PM (DLM), and (c, T) grid calculations for FM, PM and m(T, c): effective interaction files (`V*_a*_c*.dat`), SRO parameters (`alpha_map_fesi.dat`), energies and specific heat (`fesi.enr`), LRO parameters (`LRO_map_fesi.dat`), final configurations (`*.xyz`).
- `kMC`: Fe-19%Si with m(T, c) interactions at 800 K, 1000 K and 1200 K: SRO vs. MC step (`alpha_per_step.dat`).
- `VASP`: input files for effective pair interaction calculations, for FM and DAFM.
