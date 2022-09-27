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

This allows for basic SEIR output curves, with comparable characteristics to simpler ODE-based models.

### Spatial Transmission _([ff3acd1](https://github.com/SABS-R3-Epidemiology/epiabm/commit/b7ef50eea386337955b6316db051bf4ec6db8026))_

This model adds:
* Definition of a cells' location, and methods to set this (on an individual and population-wide basis)
* A spatial sweep to allow cross-infection between cells, with weighting by distance between the cells
* An output logger that outputs .csv files, with subsequent example plotting routines
* A plotter capable of representing spatial dependence (to show transmission between cells) using Voronoi tessellation
* Capability to read in a population from an input .csv file (and also output the current population)
* Ability to set the random seed for a simulation, to aid reproducibility

If the spatial sweep is not included in the simulation, then this model will behave similarly to the previous one, with additional input/output functionality.

## cEpiabm

### Initial Model _([[8eb83fd](https://github.com/SABS-R3-Epidemiology/epiabm/commit/8eb83fd2de84104f6f77929e3771095f7b033ddc))_

This model contains:
* Basic population classes (population/cell/microcell/person/household)
* Population factory - a class to initialise a population based on user input/parameters
* Initialisation mechanisms to configure the population at the beginning of the simulation
* Basic sweep mechanisms for transmission (infection events/within host progression)
* Update mechanisms to update people and places throughout the simulation
* Simulator class - to run the various sweeps at each time step and control progression of the simulation
* Python bindings - to enable cEpiabm to be ran from python scripts
* Configurable reporters - to enable custom output for desired properties

This does not include separate plotting methods, but has output files compatible to the methods developed for pyEpiabm.

### Threadsafe Model _([[b0eead1](https://github.com/SABS-R3-Epidemiology/epiabm/commit/b0eead16224103151b048f61e5ae0ce98a2646f2))_

This model adds
* Updated logging methods 
* Methods to distribute spatial locations in population generation
* Random Number Generation and seed configuration
* Multithreaded simulations with threadsafe results.
* Full documentation of all methods
