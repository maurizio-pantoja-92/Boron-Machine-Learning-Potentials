# Boron cluster isomers B3–B18 (complete set, before filtering)

This folder contains the full set of isomers of neutral boron clusters B_n (n = 3–18) found in the global
minimum searches carried out with GLOMOS (García Cano, Merino and Ortiz-Chi). No filtering has been applied: every isomer from the searches is included,
e.g. 65 isomers of B11.

## Files

One standard XYZ file per cluster size, `bNN.xyz` (NN = number of boron atoms). Within each file the isomers
are sorted from lowest to highest energy, so the first structure is the global minimum.

Each structure has the usual XYZ layout:

```
11
-272.79297124     boron11_001
B   x   y   z
...
```

The comment line gives the total DFT energy in Hartree from the optimization of the global search,
followed by the isomer ID (`boronNN_XXX`). Coordinates are in Å.

| File | Isomers | | File | Isomers |
|---|---|---|---|---|
| b03.xyz | 2 | | b11.xyz | 65 |
| b04.xyz | 3 | | b12.xyz | 99 |
| b05.xyz | 2 | | b13.xyz | 144 |
| b06.xyz | 8 | | b14.xyz | 152 |
| b07.xyz | 10 | | b15.xyz | 303 |
| b08.xyz | 13 | | b16.xyz | 318 |
| b09.xyz | 18 | | b17.xyz | 523 |
| b10.xyz | 28 | | b18.xyz | 2017 |

Total: 248 isomers for B3–B12 and 3457 for B13–B18 (3705 in all).

These structures have been used for benchmarking potentials and as a starting point for generating training data through different sampling methods (ab initio molecular dynamics and sampling along normal modes).

Note: the IDs in `b04.xyz` read `boron05_001`–`boron05_003`, although the structures are B4.
