# Overview of the Ferguson Model

This page provides an overview on how the Ferguson Model works.

## General Information

They implement a SEIR based model with added spatial complexity. The model contains two main sections: transmission mechanisms and within host progression.

For each timestep the code loops through the population and records interactions between infected and susceptible people which may lead to infections. Individuals are allocated a susceptibility based on age and location data and pairs of individuals considered to see whether their interaction leads to infection. The likelihood of a pair interacting is weighted by spatial distance and age factors (as people are more likely to socialise with those of the same age, and children maintain close contact with parents). This incorporates the major spatial variation within the model.
 
Once an individual becomes exposed, their progression through the various stages of infection is determined by generating a series of random timesteps to mark their movements between infection categories. The possible paths an individual can take are indicated on the schema below.

![SEIR model conceptualisation](https://github.com/SABS-R3-Epidemiology/epiabm/blob/main/images/covidsim_schema.png)

## Update Sweep Function

On each time step the simulation will update people and places within the model. This allows time dependent effects such as lock-downs of vaccination drives to be implemented.

### Update Places
Unlike households, places have a variable population as they represent locations where people from different households but the same microcell interact. Therefore on each time-step the people in a place change. The susceptibility and infectiousness of the place can also be updated, for example if a more stringent cleaning regime is implemented.

## Infection Sweep Function

A key part of the model is implementing spatially determined infections. These are decided by computing a Force of Infection parameter dependent on the two individuals involved in an infection event, and the location in which the infection takes place. The sweep function is divided in sub-classes for each location type. For each pair of infective and susceptible individuals, a _Force of Infection_ value is calculated, and compared to a random seed in (0, 1). If the random number is less than the _FOI_ an infection event takes place, and the infectee is queued.

#### Household infections

Households comprise of disjoint lists of people which is assumed constant throughout the simulation. The household is given a baseline susceptibility and infectiveness to account for variability in factors such as the size of common living areas. These parameters may also be updated for example, if lockdowns mean people spend a greater amount of time at home. 
The household sweep function considers infection events between individuals in the same household.

## Within Host Progression

At the end of each timestep, any newly exposed person has their infection status updated to mildly infected and their next infection status decided randomly by a function. This function also decides randomly a time when this person will progress to their next infection status. At the end of each time step, this function sweeps through the entire population to see if a person needs to have their infection status updated and a next infection status/ time to status update calculated. This is how the disease progresses within hosts in the model.

