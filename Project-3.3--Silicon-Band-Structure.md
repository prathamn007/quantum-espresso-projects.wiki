## References

- High symmetry points for Si (fcc):
<img src="https://www.iue.tuwien.ac.at/phd/dhar/img223.png" width="300">

- k path for Si:
<img src="https://upload.wikimedia.org/wikipedia/commons/0/04/Band_structure_Si_schematic.svg" width="300">

## Sequence of steps for Fermi Energy

- There are two possibilities for obtaining Fermi Energy:
    1. pw.x 'scf' + smearing --> pw.x 'bands' --> bands.x --> plotband.x (less steps)
    2. pw.x 'scf' + no smearing --> pw.x 'nscf' --> pw.x 'bands' --> bands.x --> plotband.x (more accurate)
- Here we will follow step 2.

### SCF input file (`si.scf.in`)
- _ecutrho_ is chosen to be 8 times that of ecutwfc for accuracy
- if _nbnd = 8_ is not specified, then only half of the number of electrons will be taken into consideration, i.e., only the valence band. No conduction band data will be included. 
- In the _si.scf.out_ file, the difference between highest occupied and lowest unoccupied level is more or less the band gap (still not accurate due to less density of k-points)
- To include Fermi energy in the output, we require _smearing_. An example:
`occupations='smearing', smearing='gaussian',degauss=0.005`

### NSCF input file (`si.nscf.in`)
- This file will give us the fermi energy

### Bands input file (`si.bands.in`)
- The k-point density is shown below and included in the _si.bands.in_.

| K-path | L-Gamma | Gamma-X | X-U | U-Gamma |
|--------|---------|---------|-----|---------|
| points | 20 | 30 | 10 | 30 |

- We can use _**xcrysden**_ to obtain the k-points grid to be included in the _bands.in_ file.
    - Open xcrysden
    - File --> Open PWscf --> scf output file --> Choose si.scf.out
    - Tools --> k-path selection
    - Select the necessary k-path (L--> Gamma --> X --> U)
<img src="https://i.imgur.com/Z6xdQPP.png" width="500">

<img src="https://i.imgur.com/x87g23P.png" width="500">

- The k-path is marked by following the references [above](https://github.com/prathamn007/quantum-espresso-projects/wiki/Project-3.3--Silicon-Band-Structure/_edit#references).
- The reciprocal coordinates are shown in the above figure, which can be copied into the _bands.in_ file.

### Bands PP (Post-Processing) File (`si.bands.pp.in`)
- Post process the _si.bands.in_ file using _bands.x_.
- Again include newline before and after the ending slash to avoid _**namelist errors**_.
- The data of the bands is written to the file _si.bands.dat_

### Plotband input file (`si.plotband.in`)
- First line is the input file, i.e., _si.bands.dat_
- Second line is the window of energy (min and max), i.e., -7 to 16 eV, decided by looking into the previous output files and looking at the energy levels for various k points
- Third and fourth lines include the output files of _plotband_
- Fifth line is the Fermi Energy
- Sixth line has two numbers. First number is the spacing of the y-axis. Second number is the zero energy (Fermi Energy) point.
- Suggested to run without parallel, using _plotband.x_.
- The band structure is successfully reproduced (`si.bands.ps`):
<img src = "https://i.imgur.com/n7M5cEQ.png" width = "500">