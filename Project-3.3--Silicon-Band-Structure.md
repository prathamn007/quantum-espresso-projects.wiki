## References

- High symmetry points for Si (fcc):
<img src="https://www.iue.tuwien.ac.at/phd/dhar/img223.png" width="300">

- k path for Si:
<img src="https://upload.wikimedia.org/wikipedia/commons/0/04/Band_structure_Si_schematic.svg" width="300">

## Sequence of steps for Fermi Energy

- There are two possibilities for obtaining Fermi Energy:
1. pw.x 'scf' + smearing --> pw.x 'bands' --> bands.x --> plotband.x (less steps)
2. pw.x 'scf' + no smearing --> pw.x 'nscf' --> pw.x 'bands' --> bands.x --> plotband.x (more accurate)