# Overview of the Ferguson Model

This page provides an overview on how the Ferguson Model works.

## General Information

They implements a SEIR based model with added spatial complexity. The model contains two main sections: transmission mechanisms and within host progression.

For each timestep the code loops through the population and records interations between infected and susceptible people which may lead to infections. Individuals are allocated a susceptibility based on age and location data and pairs of individuals considered to see whether their interaction leads to infection. The likelihood of a pair interacting is weighted by spatial distance and age factors (as people are more likely to socialise with those of the same age, and children maintain close contact with parents). This incorporates the major spatial variation within the model.
 
Once an individual becomes exposed, their progression through the various stages of infection is determined by generating a series of random timesteps to mark their movements between infection categories. The possible paths an individual can take are indicated on the schema below.

![SEIR model conceptualisation](https://github.com/SABS-R3-Epidemiology/epiabm/blob/main/images/covidsim_schema.png)