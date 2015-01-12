Welcome to the AtlantisNEUS_R wiki!

Herein is a repository of my R scripts and functions useful for setting up Atlantis runs and analyzing (plotting) the outputs from runs, both for spatial runs, and for skill assessment work

# AtlantisNEUS_R

This is a collection on R functions and R scripts for interacting and analyzing the output of the Atlantis NEUS (Northeast USA) marine end2end ecosystem model. The scripts analyze the NETCDF output files for the biological components as well as the catches and plots/analyzes them in various ways. 

The repository also includes R scripts for modifying the input .PRM files

Once we're confident that the scripts and functions are working they will be uploaded to the Atlantis WiKi. 

## Current index (March 2014):
- analyzingScenarioTable.r      -- Script that creates heat-plots of biomass at end-time of different scenarios
- animation script.r            -- Unfinished script that creates animated plots
- biomultiplot.r                -- Function that creates faceted spatial plots of biomass of different components
- catchmultiplot.r              -- Function that creates faceted spatial plots of catches of different components
- mappingNEUS.R                  -- Script that takes shape-file of NEUS region, creates R-objects that can be used by biomultiplot and catchmultiplot
- ModifyInputPRM.R              -- Script used to change MPA settings in 'harvest.prm' file 
- NETCDF manipulation v2.R      -- "Working script" (draft) that does the same as biomultiplot - DON'T RUN!
- NEUS catch manipulation.r     -- "Working script" (draft) that does the same as catchmultiplot - DON'T RUN
- PlotOutNC_NandRNandNums_NEUS  -- Biomass/N plotting function developed by Isaac Kaplan, NOAA, NWFSC
- running biomultiplot.r        -- script for running biomultiplot
- running catch_multiplot.r     -- script for running catchmultiplot
- VertNamesInPlotOrderNEUS      -- data file needed to run PlotOUt...
- /Skill                        -- Skill assessment scripts
- /NOBA                         -- Scripts for Norwegian - Barents Sea Atlantis model

## Examples of output-plots:
[Plot made using biomultiplot.r function](https://osf.io/4ju7w/)

[Plot made using analyzingScenarioTable.r. Proof of concept only - values are off!](https://osf.io/h5g2i/)

[Map of Atlantis NEUS region made using mappingNEUS.R. ](https://osf.io/hc53m/)