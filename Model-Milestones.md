# Model Milestones

This page records all milestones in the project, corresponding to complete sub-models. For now we will assume they were developed sequentially, and so comparison of each sub-model with the prior sub-model reveals the impact of new features added in the intervening commits.

We record the exact commit code associated with each milestone, so that each (usable) partial version of the Ferguson model can easily be checked out and used to generate simulation data for comparison/benchmarking.

## pyEpiabm

### Initial Model _([b7ef50e](https://github.com/SABS-R3-Epidemiology/epiabm/commit/ff3acd1e77400bc8265804b1bad07f692806fff8))_

This model contains:
* Basic population classes (population/cell/microcell/person/household)
* Population factory - a class to initialise a population based on user input/parameters
* Initialisation mechanisms to configure the population at the beginning of the simulation
* Basic sweep mechanisms for transmission (infection events/within host progression)
* Update mechanisms to update people and places throughout the simulation
* Simulator class - to run the various sweeps at each time step and control progression of the simulation
* Data collector - to manage and output data from the simulation

We may also be able to give a basic version of the simulation results here. In future milestones, we may want to include a comparison to the previous milestone here, to identify the changes in output behaviour caused from the most recent features added.

### Spatial Transmission _([ff3acd1](https://github.com/SABS-R3-Epidemiology/epiabm/commit/b7ef50eea386337955b6316db051bf4ec6db8026))_

This model contains:
* Definition of a cells' location, and methods to set this (on an individual and population-wide basis)
* A spatial sweep to allow cross-infection between cells, with weighting by distance between the cells
* An output logger that outputs .csv files, with subsequent example plotting routines
* A plotter capable of representing spatial dependence (to show transmission between cells) using Voronoi tessellation
* Capability to read in a population from an input .csv file (and also output the current population)
* Ability to set the random seed for a simulation, to aid reproducibility

If the spatial sweep is not included in the simulation, then this model will behave similarly to the previous one, with additional input/output functionality.

## cEpiabm