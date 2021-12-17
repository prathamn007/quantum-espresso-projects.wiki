## STEPS INVOLVED

1. _scf_ calculation
2. _nscf_ calculation
3. _DOS_ (Density of States) calculation
4. Plot _DOS_

## SCF

- use _celldm(1)_ as calculated from the previous variation of cell calculation
- _conv_thr_ and _ecutwfc_ are decreased for more precision
- _k points_ are increased to 8, more precision, less time spent because it is only scf calculation

## NSCF 

- _occupations = 'tetrahedra'_ more appropriate for DOS calculations
- increased _k points_ for refining previous calculation

## DOS

- plotted from -9 to 16 eV
- Insert a newline before and after the ending slash in the _dos_ file.

## Plot DOS

- Plot using _gnuplot_

## Calculation

- The theoretical value of band gap of Si is 1.17 eV. 
![](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse1.mm.bing.net%2Fth%3Fid%3DOIP.VeaeqtAPfyJtw0_neF3TBQHaE8%26pid%3DApi&f=1)