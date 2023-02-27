# Interventions

This page details the implementation of interventions. Our model include the following interventions: 
- case isolation  
- household quarantine  
- place closure  
- social distancing  
- vaccination.  

Comparison to the Ferguson Model are documented on the [Comparison to Ferguson Model](https://github.com/SABS-R3-Epidemiology/epiabm/wiki/Comparison-to-Ferguson-Model) page.

## General implementation
Epiabm models interventions by reading in intervention parameters from the parameter file. The `InterventionSweep` will be the first sweep run during the simulation. The sweep will check if interventions are active for each intervention for which parameters are provided in the parameter file. Activation depends on time and a threshold for the number of infectious cases, i.e. when **start_time** is within current simulation time and **policy_duration**, and the number of infectious cases exceed **case_threshold** the intervention is active. If activation of the intervention should only depend on **start_time** and **policy_duration**, **case_threshold** should be set to zero. If activation of the intervention should only depend on **case_threshold**, **start_time** should be set to zero and **policy_duration** should exceed the runtime of simulation. 

Similar to Ferguson Model interventions alter either the infectiousness of infected people of the susceptibility of susceptible people (or both). This is implemented on Person level. In Epiabm, every person in the population has an intervention start time (e.g. **isolation_start_time**) which is set to None when intervention is not applied to the person. When the intervention is activated and should be applied to a person (e.g. person is infectious in the case isolation intervention) the intervention start time of that person will be set (with a certain probability) to the time at which the intervention should start applying to this person, that is after the intervention delay time (e.g **isolation_delay**). When the intervention start time has a value assigned the infectiousness and/or susceptibility is scaled in the `property` files. Intervention start time is set back to None after the intervention duration time has passed (e.g. after **isolation_start_time** + **isolation_duration**).  


### Parameters
Every intervention should have the following three parameters:  
**start_time**: The start time of the intervention.  
**policy_duration**: The duration for which the policy should take place.   
**case_threshold**: The threshold for the number of infectious cases to activate the intervention.

### python examples
Python examples are provided for each individual intervention, showing the effect of certain parameters on the progression of the disease.

## Case Isolation
If the case isolation intervention is active, at every time point isolated individuals will stop isolating after their isolation period and symptomatic individuals will isolated with a given probability (**isolation_probability**). If an individual is isolated, place and spatial infectiousness is scaled by **isolation_effectiveness** and household infectiousness is scaled by **isolation_house_effectiveness**.

### Parameters
Next to the three general parameters, case isolation has the following parameters:  
**isolation_delay**: delay of case isolation intervention.  
**isolation_duration**: duration of which a person should isolate.  
**isolation_probability**: probability with which susceptible individuals isolate.  
**isolation_effectiveness**: scaling place and spatial infectiousness by isolating.  
**isolation_house_effectiveness**: scaling household infectiousness by isolating. 

## Household quarantine
If the household quarantine intervention is active, at every time point quarantined individuals will stop isolating after their quarantine period and symptomatic individuals, and their household, will quarantine based on two compliance parameters. First household compliance is checked based on the **quarantine_house_compliant** parameter, and if the household is compliant, compliance will be checked on individual level for each person in the household (**quarantine_individual compliant**). If a person is in quarantine, household infectiousness is scaled by **quarantine_house_effectiveness**, spatial infectiousness and susceptibility is scaled by **quarantine_spatial_effectiveness**, and place infectiousness and susceptibility is scaled by **quarantine_place_effectiveness[k]**, where k is the place type.

### Parameters
**quarantine_delay**: delay of household quarantine intervention.  
**quarantine_duration**: duration of which a person should quarantine.  
**quarantine_house_compliant**: Compliance of the household.  
**quarantine_individual_compliant**: Compliance of an individual in a household.  
**quarantine_house_effectiveness**: scaling household infectiousness when in quarantine.  
**quarantine_spatial_effectiveness**: scaling spatial infectiousness and susceptibility when in quarantine.  
**quarantine_place_effectiveness**: scaling place infectiousness and susceptibility when in quarantine.  

## Place Closure

### Parameters

## Social Distancing

### Parameters

## Vaccination

### Parameters

