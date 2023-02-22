# Interventions

This page details the implementation of interventions. Our model include the following interventions: case isolation, household quarantine, place closure, social distancing, and vaccination. Comparison to the Ferguson Model are documented on the [Comparison to Ferguson Model](https://github.com/SABS-R3-Epidemiology/epiabm/wiki/Comparison-to-Ferguson-Model) page.

## General implementation
Epiabm models interventions by reading in intervention parameters from the parameter file. The `InterventionSweep` will be the first sweep run during the simulation. The sweep will check if interventions are active for each intervention for which parameters are provided in the parameter file. Activation depends on time and a threshold for the number of infectious cases, i.e. when **start_time** is within current simulation time and **policy_duration**, and the number of infectious cases exceed **case_threshold** the intervention is active. If activation of the intervention should only depend on **start_time** and **policy_duration**, **case_threshold** should be set to zero. If activation of the intervention should only depend on **case_threshold**, **start_time** should be set to zero and **policy_duration** should exceed the runtime of simulation. 



### Parameters
Every intervention should have the following three parameters:  
**start_time**: The start time of the intervention.  
**policy_duration**: The duration for which the policy should take place.   
**case_threshold**: The threshold for the number of infectious cases to activate the intervention.

 
## Case Isolation

### Parameters

## Household quarantine

### Parameters

## Place Closure

### Parameters

## Social Distancing

### Parameters

## Vaccination

### Parameters

