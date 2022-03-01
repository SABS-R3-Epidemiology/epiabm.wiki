Here is a description of the parameters used in the Epiabm model. Most are taken from CovidSim parameter file `preUK_R0=2.0.txt` that can be found in [their repository](https://github.com/mrc-ide/covid-sim/tree/master/data/param_files). When possible, original references for the parameters are given. 

# Parameters in Host Progression

## Infection Status Probabilities

## Transition Times
Severity progression ICDFs/quantiles (ICDF is Inverse Cumulative Distribution Function). 
- **latent_period_icdf** : _ICDF of the transition from latent (exposed) to infectious (either asymptomatic, mild or of severity to consult a GP). Notes from Ferguson: Using State E (Latent infection) from KW._   
latent_period_icdf = [0, 0.098616903, 0.171170649, 0.239705594, 0.307516598, 0.376194441, 0.446827262, 0.520343677, 0.597665592, 0.679808341, 0.767974922, 0.863671993, 0.968878064, 1.086313899, 1.219915022, 1.37573215, 1.563841395, 1.803041398, 2.135346254, 2.694118208, 3.964172493]
- _asympt_infect_icdf_ : ICDF of the transition from the asymptomatic infected status to recovered. Notes from Ferguson: Using State I_A^i (Asymptomatic infection) from KW. In CovidSim, asymptomatics (or everyone if not doing severity) just use ICDF for Infectious Period, so this is Infectious Period ICDF.   
_asympt_infect_icdf_ = [0, 0.171566836, 0.424943468, 0.464725594, 0.50866631, 0.55773764, 0.613298069, 0.67732916, 0.752886568, 0.843151261, 0.895791527, 0.955973422, 1.026225109, 1.110607115, 1.216272375, 1.336349102, 1.487791911, 1.701882384, 1.865779085, 2.126940581, 2.524164972]
- 

## Mortality Risks