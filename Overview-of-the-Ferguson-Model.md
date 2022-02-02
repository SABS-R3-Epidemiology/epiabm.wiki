# Overview of the Ferguson Model

This page provides an overview on how the Ferguson Model works.

## General Information

They implement a SEIR based model with added spatial complexity. The model contains two main sections: transmission mechanisms and within host progression.

For each time-step the code loops through the population and records interactions between infected and susceptible people which may lead to infections. Individuals are allocated a susceptibility based on age and location data and pairs of individuals considered to see whether their interaction leads to infection. The likelihood of a pair interacting is weighted by spatial distance and age factors (as people are more likely to socialise with those of the same age, and children maintain close contact with parents). This incorporates the major spatial variation within the model.
 
Once an individual becomes exposed, their progression through the various stages of infection is determined by generating a series of random time-steps to mark their movements between infection categories. The possible paths an individual can take are indicated on the schema below.

![SEIR model conceptualisation](https://github.com/SABS-R3-Epidemiology/epiabm/blob/main/images/covidsim_schema.png)

## Update Sweep Function

On each time step the simulation will update people and places within the model. This allows time dependent effects such as lock-downs of vaccination drives to be implemented, and for general movement of people around microcells and places.

### Update Places
Unlike households, places have a variable population as they represent locations where people from different households but the same microcell interact. Therefore on each time-step the people in a place change. The susceptibility and infectiousness of the place can also be updated, for example if a more stringent cleaning regime is implemented.

## Infection Sweep Function

A key part of the model is implementing spatially determined infections. These are decided by computing a Force of Infection parameter dependent on the two individuals involved in an infection event, and the location in which the infection takes place. The sweep function is divided in sub-classes for each location type. For each pair of infective and susceptible individuals, a _Force of Infection_ value is calculated, and compared to a random seed in (0, 1). If the random number is less than the _FOI_ an infection event takes place, and the infectee is queued.

### Household infections

Households comprise of disjoint lists of people which is assumed constant throughout the simulation. The household is given a baseline susceptibility and infectiveness to account for variability in factors such as the size of common living areas. These parameters may also be updated, for example if lock-downs mean people spend a greater amount of time at home. 
The household sweep function considers infection events between individuals in the same household.

### Place infections

Places comprise of lists of people (not necessarily disjoint) from the same microcell. This list is updated at each time step to model people moving to different places each day. Places are given a place_type (hotel, restaurant, park), each with its own baseline (but configurable) susceptibility and infectiveness.
The place infection sweep runs similarly to household sweep: at each time-step infection events between people present in the place are considered.

## Queue Sweep

After all the spatial infection sweeps have run, and infectees queued in each cell, the queue sweep function is run. This runs through all queued people in each cell, updates their status to Exposed and determines their next infection status. 

## Within Host Progression

At the end of each time-step, any newly exposed person has their infection status updated to mildly infected and their next infection status decided randomly by a function. This function also decides randomly a time when this person will progress to their next infection status. At the end of each time step, this function sweeps through the entire population to see if a person needs to have their infection status updated and a next infection status/ time to status update calculated. This is how the disease progresses within hosts in the model.

### Susceptible to Immune
Transfers a specific person straight from susceptible to immune, used to start a simulation with a partially immune population. The `DoImmune` function in CovidSim takes the index of the person as a single parameter and transfers this person to recovered status (before updating the status of the cells). This should be done at the very beginning of the simulation run.


### Susceptible to Exposed
Changes a person from susceptible to latently infected (exposed). The `DoInfect` function in CovidSim takes in the index of the person (`ai`) whom the status needs to change, the time (in days) and the thread for the simulation run. Here, it should be noted that `ts` is the time step and `tn` is the thread.
- Change of status: The function first checks that the person of interest (with the chosen index) is susceptible. Then, it assigns the infectious status of the person to be latent.
- Some recording: It sets the infection time for this person at the current time step (calculated using number of time steps per day and the current time (in days). It calculates the radius squared of the targeted person's household (x and y coordinates) with the location of initial infection (a given parameter). It uses the function `ToInfected` to increase by one each of the following: the number of cumulative infection, the number of cumulative infection by type of infection, and the number of cumulative infection by age (of the person `ai` index). It also adds the newly calculated radius squared (see previous bullet point) to the sum of radius squares. If the new radius squared is bigger than the maximum radius squares recorded previously, it updates the maximum radius squared (this variable records the maximum radius squared starting from the initial infection point in space). Using the function `SusceptibletoLatent`, it changes the number of susceptible people (decreases by one) and of latently infected people (increased by one), decreases by one the pointer to latent in the targeted cell, and checks that the number of susceptible people is non-negative. 
- It updates the position of the person's index, it moves it from the susceptible region to the front of the latent queue.
- If `DoLatent` is true (i.e. if the latent status is enabled in the simulation, with parameter `DoLatent`), it assigns a latent time to the targeted person, done following the method here:
* * First, _q_ is defined as the quantile of inverse CDF (cumulative distribution function) to choose latent period, and is set using an intern random function (**see `ranf_mt` in Rand.cpp and try to find out what it looks like**). 
* * _i_ is defined as the floor function of _q_ times the constant `CDF_RES` (`CDF_RES` = 20 in the program).
* * Then _i_ is substracted from _q_ to obtain the new value of _q_.
* * _t_ is the time (in days) in the simulation.
* * _LatentPeriod_ (in days) is an input parameter equal to the mean of the inverse cumulative distribution function.
* * _latent_icdf(i)_ is the _i_ i i.e. quantile of delay distributions from the latent infected status (inverse cumulative distribution functions), where _i_ is defined above.
* * The latent time is defined as the floor function of 
(0.5 + (_t_ - _LatentPeriod_ * log(_q_ * _latent_icdf(i+1)_ + (1 - _q_) * _latent_icdf(i)_)) * _TimeStepsPerDay_)
- Else, the latent time is the current time step so the person will immediately move to the next infection status. (We suppose therefore that the latent time is the time at which the person stops being latent and transfers to the next infection status). 
- Some more recording: It records data relating to the person who infected the targeted person with index `ai` (the infector): it adds to cumulative **TG (meaning to be determined)** the time difference between the time of infection of the person `ai` and the time of infection of the infector, it adds to cumulative **SI (meaning to be determined)** the time difference between the latent time of the person `ai` and the latent time of the infector, and it increases by one the number of **TG**. If `DoAdUnits` is true (activated), it increases by one the cumulative infections per admin units in the appropriate admin unit. Moreover, if the option to output the infection per age per admin unit is activated (`OutputAdUnitAge` is true), the prevalence of infection and the cumulative infection by age and admin unit are updated (each increased by one) for the appropriate age and admin unit (those of the targeted person `ai`). If the option to output a bitmap is activated, the necessary info is updated. If the option to record infection events is activated, the information of the infection event (the time of simulation, the person infected, the run number and the thread) is recorded using the method `RecordEvent` **(add description of method below)**.
- If the time is greater than 0 (checks that we are not at initial time) and if the option `DoOneGen` is activated, it successively calls the methods `DoIncub`, `DoCase`, and `DoRecover` **(add description of methods below)**.


## Inverse cumulative distribution functions (ICDF)
Inverse cumulative distribution functions (ICDF) of delay distributions or sojourn times from each infected state. Note that CDF_RES = 20. 

### Set_neg_log:
Method in `InverseCdf.cpp`. It assigns cdf_values_[CDF_RES] to a start value. Then, for i between 0 and CDF_RES (excluding CDF_RES), it assigns cdf_values[i] = -log((1-i)/CDF_RES).


### Assign_exponent:
Method in `InverseCdf.cpp`. For the each quantile between 0 and CDF_RES (included), it assigns the cdf_values[quantile]=exp(-cdf_values[quantile]).

### Get_inverse_cdf:
Method in `ReadParams.cpp`. It gets the double vector of the wanted ICDF (latent, infection, ...). If it cannot find it in the params file, it assigns it inverseCdf = set_neg_log(start_value). For latent_icdf, the start_value = 1e10. 

Then, it assigns inverseCdf = assign_exponent().


## Random function
In `Random.cpp`, they define a pseudorandom number generator function: `ranf_mt`. It follows the algorithm described in the article from L'Ecuyer 1988 ([Efficient and Portable Combined Random Number Generators](https://dl.acm.org/doi/abs/10.1145/62959.62969)). 

Xcg1 is a 32-bit integer pointer. In the fist thread, the initial s1 is set as the integer stored in memory that is pointed to by Xcg1. In the subsequent threads, s1 is initialised by the adjacent 32-bit integers in memory. The same method is used to initialise s2, using another 32-bit integer pointer Xcg2. It is important to note that s1 and s2 must be integers greater or equal to 1, and not exceeding 21474835621. Moreover, each thread will have different initial values for s1 and s2. 

Then, the algorithm is applied and the values of s1 and s2 are updated. The subsequent use of the function `ranf_mt` will then use these new s1 and s2 values as initial value for the algorithm.