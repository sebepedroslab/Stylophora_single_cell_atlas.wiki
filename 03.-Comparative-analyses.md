
Cross-stages and cross-species comparative analysis are in the following files:
```
├── 04_Cross_stages_comparison.Rmd
├── 08_Cross_species_comparison.Rmd 
```

Cross-species and cross-stages output is saved in the separate directories. Each directory contains sub-directories with specific analyses.  
```
├── cross_species
│   ├── broad_cell_type
│   └── cell_type
├── cross_stages
│   ├── genelists
│   ├── go
│   └── tree
```

Annotation files used in the analyses are organised in separate per-species directories (Stylophora annotations are in the `annotation` folder, others as indicated).
```
├── annotation
├── annotation_hydra
├── annotation_nematostella
├── annotation_xenia
```

Additional analysis and plotting functions that work on the output of metacell clustering are organized in the dedicated directory.

```
├── metacell_downstream_functions
│   ├── Cross_species_functions.R
│   ├── Downstream_functions.R
│   ├── Export_functions.R
│   ├── Modified_functions.R
│   └── Tree_functions.R
```

Stand-alone functions and scripts that are submitted to HPC are in the `scripts` directory.

