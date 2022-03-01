Here is a description of the parameters used in the Epiabm model. Most are taken from CovidSim parameter file `preUK_R0=2.0.txt` that can be found in [their repository](https://github.com/mrc-ide/covid-sim/tree/master/data/param_files). When possible, original references for the parameters are given. 

# Parameters in Host Progression

## Infection Status Probabilities

## Transition Times
Severity progression ICDFs/quantiles (ICDF is Inverse Cumulative Distribution Function). In the Python model, these are stored in a numpy array.    

- **latent_period_icdf** : _ICDF of the transition from latent (exposed) to infectious (either asymptomatic, mild or of severity to consult a GP). Notes from Ferguson: Using State E (Latent infection) from KW._   
latent_period_icdf = [0, 0.098616903, 0.171170649, 0.239705594, 0.307516598, 0.376194441, 0.446827262, 0.520343677, 0.597665592, 0.679808341, 0.767974922, 0.863671993, 0.968878064, 1.086313899, 1.219915022, 1.37573215, 1.563841395, 1.803041398, 2.135346254, 2.694118208, 3.964172493]
- **asympt_infect_icdf** : _ICDF of the transition from the asymptomatic infection status to recovered. Notes from Ferguson: Using State I_A^i (Asymptomatic infection) from KW. In CovidSim, asymptomatics (or everyone if not doing severity) just use ICDF for Infectious Period, so this is Infectious Period ICDF._   
asympt_infect_icdf = [0, 0.171566836, 0.424943468, 0.464725594, 0.50866631, 0.55773764, 0.613298069, 0.67732916, 0.752886568, 0.843151261, 0.895791527, 0.955973422, 1.026225109, 1.110607115, 1.216272375, 1.336349102, 1.487791911, 1.701882384, 1.865779085, 2.126940581, 2.524164972]
- **mild_to_recov_icdf** : _ICDF of the transition from the mild infection status to recovered. Notes from Ferguson: MildToRecovery = ILIToRecovery = ILIToSARI. Using State I_C^i (Symptomatic infection) from KW._    
mild_to_recov_icdf = [0, 0.341579599, 0.436192391, 0.509774887, 0.574196702, 0.633830053, 0.690927761, 0.74691114, 0.802830695, 0.859578883, 0.918015187, 0.97906363, 1.043815683, 1.113669859, 1.190557274, 1.277356871, 1.378761429, 1.50338422, 1.670195767, 1.938414132, 2.511279379]
- **gp_to_recov_icdf** : _ICDF of the transition from the GP infection status to recovered. Notes from Ferguson: MildToRecovery = ILIToRecovery = ILIToSARI. Using State I_C^i (Symptomatic infection) from KW._    
gp_to_recov_icdf = [0, 0.341579599, 0.436192391, 0.509774887, 0.574196702, 0.633830053, 0.690927761, 0.74691114, 0.802830695, 0.859578883, 0.918015187, 0.97906363, 1.043815683, 1.113669859, 1.190557274, 1.277356871, 1.378761429, 1.50338422, 1.670195767, 1.938414132, 2.511279379]
- **gp_to_hosp_icdf** : _ICDF of the transition from the GP infection status to the hospitalised infection status. Notes from Ferguson: MildToRecovery = ILIToRecovery = ILIToSARI. Using State I_C^i (Symptomatic infection) from KW._    
gp_to_hosp_icdf = [0, 0.341579599, 0.436192391, 0.509774887, 0.574196702, 0.633830053, 0.690927761, 0.74691114, 0.802830695, 0.859578883, 0.918015187, 0.97906363, 1.043815683, 1.113669859, 1.190557274, 1.277356871, 1.378761429, 1.50338422, 1.670195767, 1.938414132, 2.511279379]
- **gp_to_death_icdf** : _ICDF of the transition from the GP infection status to death. Notes from Ferguson: Sum of I_C^i -> G_D -> Death._   
gp_to_death_icdf = [0, 2.257735908, 3.171065856, 3.924183798, 4.608738224, 5.260437017, 5.898728066, 6.53669783, 7.184755068, 7.852438367, 8.549591424, 9.287408763, 10.07967529, 10.94457146, 11.90769274, 13.00769447, 14.3081531, 15.92655201, 18.12320384, 21.71626849, 29.58154704]


## Mortality Risks