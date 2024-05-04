The root directory contains Rmarkdown files with [metacell](https://tanaylab.github.io/metacell/) analysis of the six scRNA-seq datasets included in the paper:  
the three Stylophora life stages (coral, polyp, larva) generated in this study, as well as previously published *Nematostella vectensis* (Sebe-Pedros at al. Cell 2018), *Xenia sp.* (Hu et al. Nature 2020) and *Hydra vulgaris* (Siebert et al. Science 2019) datasets. 
```
├── 01_Metacell_coral.Rmd
├── 02_Metacell_polyp.Rmd 
├── 03_Metacell_larva.Rmd
├── 05_Metacell_Nematostella.Rmd
├── 06_Metacell_Xenia.Rmd
├── 07_Metacell_Hydra.Rmd
├── 08_Cross_species_comparison.Rmd 
```

The output from each Rmarkdown file is saved in a separate directory. The output from metacell analyses is in the respective `clustering_*` directories, each of which contains a single-cell database (`scdb`) folder, and optionally other files ndependent of metacell clustering.(e.g. blacklisted genes list).  
```
├── clustering_coral
│   ├── scdb
│   ├── coral_bl_extended.txt
│   └── symbio_signal.rds
├── clustering_hydra
│   └── scdb
├── clustering_larva
│   └── scdb
├── clustering_nematostella
│   └── scdb
├── clustering_polyp
│   └── scdb
├── clustering_xenia
│   ├── scdb
│   └── xenia_bl.txt
``` 

Annotation files used in the analyses are organised in separate per-species directories (Stylophora annotations are in the `annotation` folder, others as indicated).
```
├── annotation
├── annotation_hydra
├── annotation_nematostella
├── annotation_xenia
```
