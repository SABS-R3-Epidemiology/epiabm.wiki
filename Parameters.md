Here is a description of the parameters used in the Epiabm model. Most are taken from CovidSim parameter file `preUK_R0=2.0.txt` that can be found in [their repository](https://github.com/mrc-ide/covid-sim/tree/master/data/param_files). When possible, original references for the parameters are given. Intervention parameters are documented on the [Interventions](https://github.com/SABS-R3-Epidemiology/epiabm/wiki/Interventions) page

# Population Data
Population is defined by 17 categories (5 year steps and 80+). Individuals are not currently given an actual age, but rather an index of this list to show which category they lie within.
- **age_proportions** = [6.2, 5.6, 5.8, 6.3, 6.8, 6.8, 6.5, 6.6, 7.3,
                         7.3, 6.5, 5.7, 6.0, 4.8, 3.9, 3.2, 4.7]
- **age_contact** = [0.6, 0.7, 0.75, 1, 1, 1, 1, 1,
                     1, 1, 1, 1, 1, 1, 1, 0.75, 0.5]  - (Relative spatial contact rates by age - POLYMOD, averaging 20-70)

Whether to use this age distribution can be toggled with the `use_ages` flag in the parameters file, however note that the `age_proportions` list is required even when this is not set. This is because the data source for infection probabilities gives age stratified data, so this list is used to generate a weighted average of this data across all age groups.

## Parameters to Configure Places
Parameter to configure the different places were taken from the UK data given in CovidSim, in file `United_Kingdom_admin.txt` that can be found in [their repository](https://github.com/mrc-ide/covid-sim/tree/master/data/admin_units).
From the supplementary material we deduce that Covidsim considers four place types in the UK, respectively Primary and Secondary schools, Sixth Form centres, and Workplaces. Much of the data is therefore presented in lists of length four where the entries correspond to each place type. As these centres all have relatively fixed populations, people are assigned to the places at the beginning of the simulation.

### Place Size
Covidsim allows different methods of allocating place numbers depending on the place type. All three school types are assigned by a Poisson distribution with the parameter given by the mean place size. Workplaces use a more complicated power law which takes as parameters a maximum size, a minimum size (the UK data uses the default as one), an offset and a power. This function is described below.

<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/power_law_eqn.svg" width="500">

This has a very different distribution to the Poisson used for schools, as shown in a comparison here.

<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/workplace_dist.svg" width="1000">

The relevant parameters are
- **mean_size** = [230, 1010, 3300, 14.28]
- **max_size** = [0, 0, 0, 5927]
- **size_power** = [0, 0, 0, 1.34]
- **size_offset** = [0, 0, 0, 5.35]
where most of the zeros are placeholders for unused variables.


### Age dependancy
CovidSim allows up to three age groups in each place, and gives the age range, and relative proportions for each place type.
- **age_group1_min_age** = [5, 11, 18, 16, 25]   
- **age_group1_max_age** = [11, 16, 65, 18, 64]   
- **age_group1_prop** = [0.976396125, .98390173, 0, .37097869299999997, 0.0115]   
- **age_group2_min_age** = [3, 16, 18, 65]   
- **age_group2_max_age** = [5, 18, 21, 80]   
- **age_group2_prop** = [1,	0.959727307, .629021307, 040272693000000026, 0.0113]   
- **age_group3_min_age** = [21, 21, 21, 80]   
- **age_group3_max_age** = [65, 65, 65, 1000]   
- **age_group3_prop** = [0.005292966, .006331515, .064144615, 0.742058813, 0.123]

This data was used to create list of potential attendees for each place, and a corresponding weights list giving the likelihood that each person would be added to a specific place.
The values relating to care homes are taken from *Report 41 - The 2020 SARS-CoV-2 epidemic in England: key epidemiological drivers and impact of interventions*.

### Place Group Stratification
Separate to the different age groups in each place, CovidSim stratifies the population of each place into arbitrary groups, where grouped people interact and may infect each other, but not people in other groups. The data includes parameters for the average size of each group, and the actual number of groups in each place is taken from a Poisson distribution with argument (number of people in place/ average group size). People are then assigned randomly into each group.

- **mean_group_size** = [25, 25, 100, 10, 20]

A care home is constructed of two groups: residents and workers. It is assumed that the number of residents relative to the number of workers is a 1:1 relationship (as per *Report 41*). 

### Care Home Parameters
Being a resident or a worker in a care home modulates the person's infectiousness and/or susceptibility according to the following scaling factors:

- **carehome_resident_household_scaling** = 1
- **carehome_resident_place_scaling** = 1
- **carehome_resident_spatial_scaling** = 1
- **carehome_worker_group_scaling** = 1

Additional parameters are used to control whether people in care homes are used as initial infections, the minimum age of care home residents, and the probability that a care home resident survives given hospitalisation:

- **carehome_allow_initial_infections** = 0
- **carehome_minimum_age** = 65
- **carehome_rel_prob_hosp** = 1

These parameters follow those used in CovidSim.

# Parameters in Host Progression

## Infection Status Matrix
First, we retrieved the parameters that were used in CovidSim, the proportion of people for each of the final severity infection status, depending on their age group (the missing infection status is mild, which is the remaining of the proportions), once they are set to be symptomatic infectious:
- _Prop_ILI_ByAge_ = [0.333122437 0.333153617 0.333001453 0.332654731 0.33181821 0.330417289 0.328732618 0.326716425 0.325130732 0.322392505 0.316971878 0.312809664 0.304540269 0.300182488 0.2919304 0.283276936 0.282323232]
- _Prop_SARI_ByAge_ = [0.000557744 0.000475283 0.000877703 0.001794658 0.004006955 0.007711884 0.012167229 0.017359248 0.021140307 0.027047193 0.03708932 0.039871236 0.040788928 0.027444452 0.101605674 0.142001415 0.150469697]
- _Prop_Critical_ByAge_ = [7.49444E-05 6.38641E-05 0.000117937 0.000241149 0.000538417 0.00103625 0.001634918 0.002491477 0.003467496 0.005775292 0.011995047 0.021699771 0.045590266 0.072008084 0.022603126 0.008167778 0.002560606]    

We used these to obtain the average proportion for each final severity infection status, weighted by the proportion of the population in each infection status, and we obtained (using now our notation for the infection status) :
- _prop_final_gp_ = 0.31964747836399987   
- _prop_final_hosp_ = 0.030503192961999995
- _prop_final_icu_ = 0.0105543719934
- _prop_final_mild_ = 0.6392949567579999

We used the Bayesian theorem to obtain the probability of a person to go to the next infection status knowing their current infection status, but not their final infection status. For example, people with final severity infection status of GP, Hosp or ICU all go through the GP status, and thus the probability of someone going to the GP infection status once they are symptomatic is 0.378695381426471. From the GP infection status, the proportion of people transferring to the hospital are everyone except those whose final severity status is mild or GP, among the people who are already in the GP infection status. Similarly, the other probabilities are obtained and we have

- _prob_gp_ = 0.36070504331939995
- _prob_gp_to_hosp_ = 0.10425932734446226
- _prob_hosp_to_icu_ = 0.19555352565087258

To have these probabilities from the exposed infection status (instead of the symptomatic infection status), we retrieved from CovidSim the probability of an exposed person to become symptomatic _prob_symptomatic_ = 0.66. Then, knowing an exposed individual either becomes asymptomatic (inverse of symptomatic), mild case (a subcase of being symptomatic) or GP case (the other subcase of being symptomatic), we calculated
- _prob_exposed_to_asympt_ = 0.34
- _prob_exposed_to_mild_ = 0.42193467146028 
- _prob_exposed_to_gp_ = 0.23806532859080398


We also retrieved the mortality risks from CovidSim, that vary depending on the person's group age, and that are applied in CovidSim only once the final severity infection status is determined. For example, for someone whose final infection status is hospitalised, which means they will not transfer to the ICU, they would apply the mortality risk then to decide if the person will die or recover. Their mortality risks are
- _CFR_ILI_ByAge_ = [0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]
- _CFR_SARI_ByAge_ = [0.125893251 0.12261338 0.135672867 0.152667869 0.174303077 0.194187895 0.209361731 0.224432564 0.237013516 0.257828065 0.290874602 0.320763971 0.362563751 0.390965457 0.421151485 0.447545892 0.482]
- _CFR_Critical_ByAge_ = [0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896 0.5234896]

These case fatality ratios (CFR) seem to be taken from [Verity et al. (2020)](https://www.thelancet.com/journals/laninf/article/PIIS1473-3099(20)30243-7/fulltext), according to Ferguson et al. in [Report 9](https://www.imperial.ac.uk/media/imperial-college/medicine/mrc-gida/2020-03-16-COVID19-Report-9.pdf).

We used these to obtain the average mortality risk for each of these final severity infection states:
- _mortality_prob_gp_ = 0
- _mortality_prob_hosp_ = 0.252871655055
- _mortality_prob_icu_ = 0.5234896

Finally, we calculated the remaining direct probabilities to move to each next infection status (or recovery or death status). The complete list of probabilities are below, which will be stocked in a matrix. 
- **prob_exposed_to_asympt** = 0.34
- **prob_exposed_to_mild** = 0.42193467146028
- **prob_exposed_to_gp** = 0.23806532859080398
- **prob_asympt_to_recov** = 1
- **prob_mild_to_recov** = 1
- **prob_gp_to_recov** = 0.8957406726555377
- **prob_gp_to_hosp** = 0.10425932734446226 
- **prob_gp_to_death** = 0
- **prob_hosp_to_recov** = 0.6078534557805789
- **prob_hosp_to_icu** = 0.19555352565087258  
- **prob_hosp_to_death** = 0.1965930185685483
- **prob_icu_to_icurecov** = 0.4765104
- **prob_icu_to_death** = 0.5234896
- **prob_icurecov_to_recov** = 1

The completed state transition matrix is then used to stochastically change the infection state of a single person vector. This is done by treating the state transition matrix as a stochastic matrix for a Markov process. The calculation is completed by multiplying the single person vector by the state transition matrix from the left.

## Waning Infection Matrix
First, we retrieved the parameters from [COVID-19 vaccine quarterly surveillance reports](https://www.gov.uk/government/publications/covid-19-vaccine-weekly-surveillance-reports), the probability of not entering the next infection status given a level of waning. i.e. the level of protection an individual currently has:
- protect_partially_waned_sympt = 0.4
- protect_fully_waned_sympt = 0.2
- protect_partially_waned_hosp = 0.85
- protect_fully_waned_hosp = 0.6
- protect_partially_waned_death = 0.85
- protect_fully_waned_death = 0.6

We can simply use these values to obtain the probability of entering the next infection status, given a level of waning immunity. We then used the Bayesian theorem to obtain the probability of a person to go to the next infection status knowing their current infection status, and whether they were partially or fully waned. For example, people with final severity infection status of Hosp or ICU all go through the GP status, and thus the probability of someone going to the GP infection status will need to be taken into account when calculating these other probabilities. These probabilities are
- **exposed_to_mild** = [0.75 0.842105263]: p(t)
- **exposed_to_gp** = [0.75 0.842105263]: p(t)
- **gp_to_hosp** = [0.25 0.421052632]: q(t)
- **gp_to_death** = 0: r(t)
- **hosp_to_icu** = []: s(t)
- **hosp_to_death** = []: v(t)
- **icu_to_death** = []: u(t)

We then used these parameters to fit functions of the form n = A * 2^(-b * t) to represent the decreasing protection waning immunity provides over time. There are five functions which represent the effect that immunity has on transitioning to a given infection status, with a maximum value of 1 being no effect, and a minimum of 0 being maximal effect. These functions when evaluated at the number of days since an individual has recovered act as multipliers to the original state transition matrix.

Given that we wish for the sum across all change of status probabilities given the current status to be equal to 1, we construct expressions for the probability of transitions for which we do not have the exact function.

The complete list of probabilities are below, which will be stocked in a matrix as lambda functions.
- **exposed_to_asympt** = prob_exposed_to_asympt + (1-p(t)) * prob_exposed_to_mild + (1-p(t)) * prob_exposed_to_gp
- **exposed_to_mild** = p(t) * prob_exposed_to_mild
- **exposed_to_gp** = p(t) * prob_exposed_to_gp
- **asympt_to_recov** = 1 
- **mild_to_recov** = 1 
- **gp_to_recov** = prob_gp_to_recov + (1 - q(t)) * prob_gp_to_hosp + (1 - r(t)) * prob_gp_to_death
- **gp_to_hosp** = q(t) * prob_gp_to_hosp
- **gp_to_death** = 0 
- **hosp_to_recov** = prob_hosp_to_recov + (1 – s(t)) * prob_hosp_to_icu + (1 – v(t)) * prob_hosp_to_death
- **hosp_to_icu** = s(t) * prob_hosp_to_icu
- **hosp_to_death** = v(t) * prob_hosp_to_death
- **icu_to_icurecov** = prob_icu_to_icurecov + (1 – u(t)) * prob_icu_to_death
- **icu_to_death** = u(t) * prob_icu_to_death
- **icurecov_to_recov** = 1
- **recov_to_susc** = 1

The completed waning transition matrix is then used to stochastically change the infection state of a single person vector. This is done by treating the waning transition matrix as a stochastic matrix for a Markov process. The calculation is completed by multiplying the single person vector by the waning transition matrix from the left.

## Age-dependence
All of these parameters above have an associated list of age-dependent values, calculated in the same way as the weighted means above (and from the same sources). They are listed below:

- **prob_gp_to_hosp** = [0.001896, 0.001616, 0.002981, 0.006083,
                        0.013513, 0.025793, 0.040294, 0.057278,
                        0.070361, 0.092402, 0.13409, 0.164461,
                        0.220964, 0.248858, 0.298479, 0.346454,
                        0.351508]
- **prob_gp_to_recov** = [0.998104, 0.998384, 0.997019, 0.993917,
                            0.986487, 0.974207, 0.959706, 0.942722,
                            0.929639, 0.907598, 0.86591, 0.835539,
                            0.779036, 0.751142, 0.701521, 0.653546,
                            0.648492]

- **prob_exposed_to_asympt** = [0.34, 0.34, 0.34, 0.34, 0.34, 0.34,
                                0.34, 0.34, 0.34, 0.34, 0.34, 0.34,
                                0.34, 0.34, 0.34, 0.34, 0.34]
- **prob_exposed_to_gp** = [0.220278, 0.220237, 0.220438, 0.220896,
                            0.222, 0.223849, 0.226073, 0.228734,
                            0.230827, 0.234442, 0.241597, 0.247091,
                            0.258007, 0.263759, 0.274652, 0.286074,
                            0.287333]
- **prob_exposed_to_mild** = [0.439722, 0.439763, 0.439562, 0.43910,
                                0.438, 0.436151, 0.433927, 0.431266,
                                0.429173, 0.425558, 0.418403, 0.41291,
                                0.401993, 0.396241, 0.385348,
                                0.373926, 0.372667]

- **prob_hosp_to_death** = [0.110981, 0.108089, 0.119602, 0.134584,
                            0.153656, 0.171186, 0.184562, 0.196264,
                            0.203616, 0.212462, 0.219792, 0.207716,
                            0.171205, 0.107889, 0.344512, 0.423204,
                            0.473935]
- **prob_hosp_to_recov** = [0.770565, 0.773457, 0.761945, 0.746962,
                            0.72789, 0.710361, 0.696984, 0.678225,
                            0.655474, 0.611583, 0.535832, 0.43985,
                            0.301002, 0.168066, 0.473511, 0.522406,
                            0.509332]
- **prob_hosp_to_icu** = [0.118454, 0.118454, 0.118453, 0.118454,
                            0.118454, 0.118454, 0.118454, 0.125511,
                            0.14091, 0.175955, 0.244376, 0.352435,
                            0.527792, 0.724045, 0.181977, 0.054391,
                            0.016733]

- **prob_icu_to_death** = [0.52349, 0.52349, 0.52349, 0.52349,
                            0.52349, 0.52349, 0.52349, 0.52349,
                            0.52349, 0.52349, 0.52349, 0.52349,
                            0.52349, 0.52349, 0.52349, 0.52349,
                            0.52349]
- **prob_icu_to_icurecov** = [0.47651, 0.47651, 0.47651, 0.47651,
                                0.47651, 0.47651, 0.47651, 0.47651,
                                0.47651, 0.47651, 0.47651, 0.47651,
                                0.47651, 0.47651, 0.47651, 0.47651,
                                0.47651]

These can be generated from the CovidSim variables (stored as `numpy` arrays) using the script:
```python
prob_gp = Prop_ILI_ByAge + Prop_SARI_ByAge + Prop_Critical_ByAge
prob_gp_to_hosp = (Prop_SARI_ByAge + Prop_Critical_ByAge) / prob_gp
prob_gp_to_recov = 1 - prob_gp_to_hosp

prop_exposed_to_asympt = [(1 - x) for x in Prop_Symptomatic_ByAge]
prop_exposed_to_mild = Prop_Symptomatic_ByAge * Prop_Mild_ByAge
prop_exposed_to_gp = Prop_Symptomatic_ByAge * prob_gp

prob_hosp_to_icu = Prop_Critical_ByAge / (prob_gp * prob_gp_to_hosp)
prob_hosp_to_death = (1 - prob_hosp_to_icu) * CFR_SARI_ByAge
prob_hosp_to_recov = (1 - prob_hosp_to_icu) * (1 - CFR_SARI_ByAge)

prob_icu_to_death = CFR_Critical_ByAge
prob_icu_to_icurecov = 1 - CFR_Critical_ByAge
```


## Infectiousness
An infected person has an associated infectiousness. An initial infectiousness is given once they leave the exposed infection status, and their infectiousness is updated every time step while they are infectious. The infectiousness is updated using the initial infectiousness and an infectiousness profile, an input parameter of the model. 

The initial infectiousness is sampled from a gamma(1,1) distribution (see figure below to see the distribution). Then, a scaling is applied based on the infection status of the person. If the person is asymptomatic, the initial infectiousness is multiplied by **asympt_infectiousness**. If the person is symptomatic, ie if the person is in the mild infection status or the GP infection status, the initial infectiousness is multiplied by **sympt_infectiousness**. In our model, these are
- **asympt_infectiousness** = 1
- **sympt_infectiousness** = 1.5

These values correspond (_almost_) to the ones used in CovidSim. In [Report 9](https://www.imperial.ac.uk/media/imperial-college/medicine/mrc-gida/2020-03-16-COVID19-Report-9.pdf), Ferguson et al. report:    
_We assume that symptomatic individuals are 50% more infectious than asymptomatic individuals. Individual infectiousness is assumed to be variable, described by a gamma distribution with mean 1 and shape parameter alpha = 0.25._     
This is not what is found in the most recent source code of CovidSim (2022), where they sample from a gamma distribution of beta and alpha parameter = `1 / (P.InfectiousnessSD * P.InfectiousnessSD)`, where we have found that `P.InfectiousnessSD` = 1. The distribution of gamma(0.25, 1) is illustrated below as well.

![Distribution gamma(1,1)](https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/infectiousness_dist_gamma11.png)
![Distribution gamma(0.25,1)](https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/infectiousness_dist_gamma251.png)


Some parameters are needed to update the infectiousness. The infectiousness profile is set for CovidSim in [their repository](https://github.com/mrc-ide/covid-sim/tree/master/data/param_files).
- **infectiousness_profile** = [0.487464241, 1, 1.229764827, 1.312453175, 1.307955665, 1.251658756, 1.166040358, 1.065716869, 0.960199498, 0.855580145, 0.755628835, 0.662534099, 0.577412896, 0.500665739, 0.432225141, 0.371729322, 0.318643018, 0.272340645, 0.232162632, 0.19745264, 0.167581252, 0.141960133, 0.120049578, 0.101361532, 0.085459603, 0.071957123, 0.060514046, 0.050833195, 0.04265624, 0.035759641, 0.029950735, 0.025064045, 0.02095788, 0.017511251, 0.014621091, 0.012199802, 0.010173075, 0.008477992, 0.007061366, 0.005878301, 0.00489096, 0.004067488, 0.003381102, 0.00280931, 0.002333237, 0.001937064, 0.001607543, 0.001333589, 0.001105933, 0.00091683, 0.000759816, 0.000629496, 0.000521372, 0.000431695, 0.000357344, 0.000295719, 0.000244659]

The infectious period is the same parameter as **asympt_infect_period**, defined under another name for the transition times.
- **infectious_period** = 14

In pyEpiabm, the method `infectiousness_progression` in `host_progression_sweep` uses the infectiousness profile to generate the infectiousness progression of the disease since the start of the infection. It gives back an array of infectiousness values, depending on the length of the infectious period and on the length of the time steps in the model, of length 2550 (fixed maximum length of the array). Conceptually, it is equivalent of extracting values corresponding to certain times from a function of infectiousness progression (but here, no such continuous function is defined). An approximation of what would such a continuous function look like for the infectiousness progression is illustrated below, created with time steps of length 0.1 day (aka having 10 time steps per day). Two examples of infectiousness progression obtained by the method are given below, when varying the time step length.

- For time steps length of 1 day, **infectiousness_progression** = [1.73493455, 4.65514653, 3.41744715, 2.05507091, 1.13408274, 0.596438629, 0.304159372, 0.151817873, 0.0745912150, 0.0362070030, 0.0174074214, 0.00830422652, 0.00393612742, 0.00185561569, 0, 0, 0,..., 0]      
These points are illustrated in red in the second graph below.    
- For time steps length of 0.5 day, **infectiousness_progression** = [1.73496105, 4.37692429, 4.65521764, 4.15011899, 3.41749936, 2.68940055, 2.05510230, 1.53835650, 1.13410006, 0.826302916, 0.596447740, 0.427275120, 0.304164019, 0.215378902, 0.151820193, 0.106599324, 0.0745923546, 0.0520387369, 0.0362075562, 0.0251324999, 0.0174076873, 0.0120338679, 0.00830435338, 0.00572149556, 0.00393618756, 0.00270430332, 0.00185564404, 0.00127184287, 0, 0, 0,..., 0]     
These points are illustrated in green in the third graph below.

<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/infectiousness_progression/infectiousness_prog.png"  width="275">
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/infectiousness_progression/infectiousness_prog_timestep1.png" width="275">
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/infectiousness_progression/infectiousness_prog_timestep2.png" width="275">

We see that, after reaching the last time step in the infectious period, the infectiousness is 0 for the ulterior time steps. This implies that, if a person can be in an infected status for more than 14 days, the infectiousness of the person becomes 0 after 14 days, aka the person is only infectious for maximum 14 days (or less if they recover or die before).


## Transition Times
Severity progression ICDFs/quantiles (ICDF is Inverse Cumulative Distribution Function). In the Python model, these are stored in a numpy array. These ICDFs are taken from the CovidSim parameter file `preUK_R0=2.0.txt` that can be found in [their repository](https://github.com/mrc-ide/covid-sim/tree/master/data/param_files). They reportedly took those from the Supplementary Material (table S2) of the [preprint from Knock et al.](https://www.medrxiv.org/content/10.1101/2021.01.11.21249564v1.full.pdf). This article has now been published as [Key epidemiological drivers and impact of interventions in the 2020 SARS-CoV-2 epidemic in England](https://www.science.org/doi/epdf/10.1126/scitranslmed.abg4262), with some changes in the parameters in the Supplementary Materials. The parameters of the Erlang distribution for the transition times have changed from the preprint to the publication. In either case, the distributions given do not match the inverse cumulative distributions provided. 

- **latent_period_icdf** : _ICDF of the transition from latent (exposed) to infectious (either asymptomatic, mild or of severity to consult a GP). Notes from Ferguson: Using State E (Latent infection) from KW._      
latent_period_icdf = [0, 0.098616903, 0.171170649, 0.239705594, 0.307516598, 0.376194441, 0.446827262, 0.520343677, 0.597665592, 0.679808341, 0.767974922, 0.863671993, 0.968878064, 1.086313899, 1.219915022, 1.37573215, 1.563841395, 1.803041398, 2.135346254, 2.694118208, 3.964172493]
- **asympt_infect_icdf** : _ICDF of the transition from the asymptomatic infection status to recovered. Notes from Ferguson: Using State I_A^i (Asymptomatic infection) from KW. In CovidSim, asymptomatics (or everyone if not doing severity) just use ICDF for Infectious Period, so this is Infectious Period ICDF._   
asympt_infect_icdf = [0, 0.171566836, 0.424943468, 0.464725594, 0.50866631, 0.55773764, 0.613298069, 0.67732916, 0.752886568, 0.843151261, 0.895791527, 0.955973422, 1.026225109, 1.110607115, 1.216272375, 1.336349102, 1.487791911, 1.701882384, 1.865779085, 2.126940581, 2.524164972]
- **mild_to_recov_icdf** : _ICDF of the transition from the mild infection status to recovery. Notes from Ferguson: MildToRecovery = ILIToRecovery = ILIToSARI. Using State I_C^i (Symptomatic infection) from KW._    
mild_to_recov_icdf = [0, 0.341579599, 0.436192391, 0.509774887, 0.574196702, 0.633830053, 0.690927761, 0.74691114, 0.802830695, 0.859578883, 0.918015187, 0.97906363, 1.043815683, 1.113669859, 1.190557274, 1.277356871, 1.378761429, 1.50338422, 1.670195767, 1.938414132, 2.511279379]
- **gp_to_recov_icdf** : _ICDF of the transition from the GP infection status to recovery. Notes from Ferguson: MildToRecovery = ILIToRecovery = ILIToSARI. Using State I_C^i (Symptomatic infection) from KW._    
gp_to_recov_icdf = [0, 0.341579599, 0.436192391, 0.509774887, 0.574196702, 0.633830053, 0.690927761, 0.74691114, 0.802830695, 0.859578883, 0.918015187, 0.97906363, 1.043815683, 1.113669859, 1.190557274, 1.277356871, 1.378761429, 1.50338422, 1.670195767, 1.938414132, 2.511279379]
- **gp_to_hosp_icdf** : _ICDF of the transition from the GP infection status to the hospitalised infection status. Notes from Ferguson: MildToRecovery = ILIToRecovery = ILIToSARI. Using State I_C^i (Symptomatic infection) from KW._    
gp_to_hosp_icdf = [0, 0.341579599, 0.436192391, 0.509774887, 0.574196702, 0.633830053, 0.690927761, 0.74691114, 0.802830695, 0.859578883, 0.918015187, 0.97906363, 1.043815683, 1.113669859, 1.190557274, 1.277356871, 1.378761429, 1.50338422, 1.670195767, 1.938414132, 2.511279379]
- **gp_to_death_icdf** : _ICDF of the transition from the GP infection status to death. Notes from Ferguson: Sum of I_C^i -> G_D -> Death._     
 gp_to_death_icdf = [0, 2.257735908, 3.171065856, 3.924183798, 4.608738224, 5.260437017, 5.898728066, 6.53669783, 7.184755068, 7.852438367, 8.549591424, 9.287408763, 10.07967529, 10.94457146, 11.90769274, 13.00769447, 14.3081531, 15.92655201, 18.12320384, 21.71626849, 29.58154704]
- **hosp_to_recov_icdf** : _ICDF of the transition from the hospitalised infection status to recovery. Notes from Ferguson: Using State H_R^i._    
hosp_to_recov_icdf = [0, 0.634736097, 1.217461548, 1.805695261, 2.41206761, 3.044551205, 3.71010552, 4.415905623, 5.170067405, 5.982314035, 6.864787504, 7.833196704, 8.908589322, 10.12027655, 11.51100029, 13.14682956, 15.13821107, 17.69183155, 21.27093904, 27.35083955, 41.35442157]
- **hosp_to_icu_icdf** : _ICDF of the transition from the hospitalised infection status to the ICU infection status. Notes from Ferguson: Using State ICU_pre^i (Triage to ICU) from KW, they separate general ward (what we call SARI) into pre-ICU, hospitalised leading to death, hospitalised leading to recovery._   
hosp_to_icu_icdf = [0, 0.108407687, 0.220267228, 0.337653773, 0.46159365, 0.593106462, 0.733343356, 0.88367093, 1.045760001, 1.221701998, 1.414175806, 1.62669998, 1.864032461, 2.132837436, 2.442868902, 2.809242289, 3.257272257, 3.834402667, 4.647120033, 6.035113821, 9.253953212]
- **hosp_to_death_icdf** : _ICDF of the transition from the hospitalised infection status to death. Notes from Ferguson: Using State H_D^i (hospitalised on general ward leading to death) from KW._   
hospt_to_death_icdf = [0, 1.703470233, 2.39742257, 2.970367222, 3.491567676, 3.988046604, 4.474541783, 4.960985883, 5.455292802, 5.964726999, 6.496796075, 7.06004732, 7.665014091, 8.325595834, 9.061367792, 9.901900127, 10.8958347, 12.133068, 13.81280888, 16.56124574, 22.5803431]
- **icu_to_icurecov_icdf** : _ICDF of the transition from the ICU infection status to the ICU recovery infection status._    
icu_to_icurecov_icdf = [0, 1.308310071, 1.87022015, 2.338694632, 2.76749788, 3.177830401, 3.581381361, 3.986127838, 4.398512135, 4.824525291, 5.270427517, 5.743406075, 6.252370864, 6.809125902, 7.430338867, 8.141231404, 8.983341913, 10.03350866, 11.46214198, 13.80540164, 18.95469153]
- **icu_to_death_icdf** : _ICDF of the transition from the ICU infection status to death. Notes from Ferguson: Using State ICU_D^i._   
icu_to_death_icdf = [0, 1.60649128, 2.291051747, 2.860938008, 3.382077741, 3.880425012, 4.37026577, 4.861330415, 5.361460943, 5.877935626, 6.4183471, 6.991401405, 7.607881726, 8.282065409, 9.034104744, 9.894486491, 10.91341144, 12.18372915, 13.9113346, 16.74394356, 22.96541429]
- **icurecov_to_recov_icdf** : _ICDF of the transition from the ICU recovery infection status to recovery._    
icurecov_to_recov_icdf = [0, 0.133993315, 0.265922775, 0.402188416, 0.544657341, 0.694774487, 0.853984373, 1.023901078, 1.206436504, 1.403942719, 1.619402771, 1.856711876, 2.121118605, 2.419957988, 2.763950408, 3.169692564, 3.664959893, 4.301777536, 5.196849239, 6.7222126, 10.24997697]     

To obtain the transition time between two specific statuses, the ICDF and the mean transition times are used. The mean transition times are taken from the CovidSim parameter file `preUK_R0=2.0.txt` that can be found in [their repository](https://github.com/mrc-ide/covid-sim/tree/master/data/param_files), and were defined at the same place as the icdf in the articles referred above.
- **latent_period** = 4.59, mean transition time from the exposed infection status to the next infected infection status. 
- **asympt_infect_period** = 14, mean transition time from the asymptomatic infected status to recovered.
- **mean_mild_to_recov** = 7
- **mean_gp_to_recov** = 7
- **mean_gp_to_hosp** = 5
- **mean_gp_to_death** = 7
- **mean_hosp_to_recov** = 1
- **mean_hosp_to_icu** = 1
- **mean_hosp_to_death** = 1
- **mean_icu_to_icurecov** = 1
- **mean_icu_to_death** = 1
- **mean_icurecov_to_recov** = 1

We are aware that the values given for mean time in hospitalised and icu state are all 1 day. This appears to be a problem with the values taken from CovidSim. The values we have used are from https://github.com/mrc-ide/covid-sim/blob/master/data/param_files/preUK_R0%3D2.0.txt 
We recommend that other researchers consider whether this is desired behaviour for their own research.

Updated values for the UK have been found from the multistate method in work done by Vekaria, B. et al. (2021) (https://doi.org/10.1186/s12879-021-06371-6):
- **mean_hosp_to_recov** = 8.0
- **mean_hosp_to_icu** = 2.3
- **mean_hosp_to_death** = 8.0
- **mean_icu_to_icurecov** = 8.8
- **mean_icu_to_death** = 8.8
- **mean_icurecov_to_recov** = 18.9

The distribution of the sampled transition times are illustrated below for each transition.    
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/latent_time.png" width=400>
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/mild_to_recov_time.png" width=400>
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/asympt_to_recov_time.png" width="700">

<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/gp_to_recov_time.png" width="275">
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/gp_to_hosp_time.png" width="275">
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/gp_to_dead_time.png" width="275">

<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/hosp_to_icu_time.png" width="375">
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/hosp_to_dead_time.png" width="425">
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/hosp_to_recov_tume.png" width="700">

<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/icu_to_dead_time.png" width="275">
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/icu_to_icurecov_time.png" width="275">
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/transition_times_dist/icurecov_to_recov_time.png" width="275">



# Parameters in Infection Sweeps
## Household Infections

- **household_transmission** = 0.1 - (Household Attack Rate adjusted to be the same as Cauchemez 2004 for R<sub>0</sub> = 1.3)
- **false_positive_rate** = 0 - (Assume to be zero initially)
- **place_transmission** = 0.1 (Longini AJE 1988 infection attack rates for R<sub>0</sub> = 1.3., comparable with 1957 pandemic attack rates from Chin.)

# Parameters in Assign Household Ages Sweep

- **mean_child_age_gap** = 2
- **min_adult_age** = 19
- **max_MF_partner_age_gap** = 5, the largest number of years older than a female partner that a male partner can be.
- **min_parent_age_gap** = 19, the minimum number of years older than a child that a parent must be.
- **max_FM_partner_age_gap** = 5, the largest number of years older than a male partner that a female partner can be.
- **max_parent_age_gap** = 44, the maximum number of years older than a child that a parent must be.
- **max_child_age** = 20
- **one_child_two_pers_prob** = 0.08, probability that in a two person household one of the people is a child.
- **two_child_three_pers_prob** = 0.11, probability that in a three person household two of the people are children.
- **one_pers_house_prob_old** = 0.5, probability that the person in a one person household is considered old.
- **two_pers_house_prob_old** = 0.5, probability that in a two person household both people are considered old.
- **one_pers_house_prob_young** = 0.23, probability that the person in a one person household is a young adult.
- **two_pers_house_prob_young** = 0.23, probability that in a two person household both people are young adults.
- **one_child_prob_youngest_child_under_five** = 0.5, probability that in a household with one child that child is under the age of 5.
- **two_children_prob_youngest_under_five** = 0.0, probability that in a household with two children the youngest child is under the age of 5.
- **prob_youngest_child_under_five** = 0.0,
- **zero_child_three_pers_prob** = 0.25, probability that in a three person household there are no children.
- **one_child_four_pers_prob** = 0.2, probability that in a four person household one of the people is a child.
- **young_and_single_slope** = 0.7
- **young_and_single** = 36, maximum age someone is considered young and single.
- **no_child_pers_age** = 44, age that people won't have children after.
- **old_pers_age** = 60
- **three_child_five_pers_prob** = 0.5, probability that in a five person household three of the people are children.
- **older_gen_gap** = 19, age difference between parents and grandparents.
- **prop_other_parent_away** = 0.0 \\

A comparison between the population age distribution generated by InitialHouseholdSweep() and the UK age distribution for 1000000 people is shown below.
    
![epiabm_age_distribution](https://user-images.githubusercontent.com/92574778/192740475-812e2eae-47ca-466b-8918-da7030576b6f.png)


An error was found in the initial_household_sweep.py file which changed the chance of people being added to households by using incorrect conditional probability. A random number between 0 and 1 was generated and compared against different probabilities. The first comparison was correct (r < a) but when a second case was considered the previous code checked r < b/(1-a). This leads to a too small chance of the second condition being satisfied as we have already checked if r < a so the condition we are checking for is a < r < b/(1-a) rather than a < r < b. To see this clearly let's use some dummy values, a = 0.1 and b = 0.3. Then if r<0.1 this is correct however if r > 0.1 then the CovidSim condition is r < 0.3/(1-0.1) which is r < 1/3. However we know that r > 0.1 so the condition is only satisfied if 0.1 < r < 1/3. This error was carried forward from CovidSim so this is a deviation from CovidSim. We have changed the equations for the if statements to rectify this situation. We have also written histogram plotting code in the age_stratified_example to show the effect.

This population is still not correct but this is due to a combination of parameter values for assigning people to households.
The greatest error is in 5-15 year olds (there are too many of them) and a few too few 20-30s. This is probably due to the incorrect assumption that for any household of 4 or more there MUST be children. This leads to too many children being added as well as a few too few young adults being added as they cannot be parents of children of this age in our parameter assumptions (19 year age difference needed).

The new histograms we get for the population are below.

<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/Histograms/Withoutsim.png" width="400">
<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/main/images/Histograms/Withsim.png" width="400">

# Travel parameters
- **ratio_introduce_cases**: ratio of the number of infected individuals in the population that will be introduced as travellers every day.
- **constant_introduce_cases**: list of length 1 or length equal to the number of time-steps in the simulation. At every time step this number of infected individuals will be introduced to the population.
- **duration_travel_stay**: [2, 14], duration of travellers staying in the population.
- **prob_existing_household**: 0.8, probability of assigning individuals introduced to an existing household.

# Antibody Levels

For waning immunity, we must consider the number of antibodies in people after infection. 

To do this, we need to modify the force of infection when a person goes from Suceptible to Exposed.

[Lumley, S.F. et al.](https://academic.oup.com/cid/article/73/3/e699/6064824?login=true) (2021) (https://doi.org/10.1093/cid/ciab004) provides some numerical values for a model of the number of antibodies in people of different ages after a PCR test.

This model is assumed to take the form: 

n = A * 2^(-b * t)

where,

n is the number of antibodies in a person (arbitrary units) \
A is the maximum number of antibodies a person can have (arbitrary units) \
b is the reciprocal of the half-life of the antibodies (days^-1) \
t is the time (days)

We considered the parameter values in the paper and tried to recreate some of the graphs they produced in the Supplement material. The graphs in question are shown below:

<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/waning-immunity/python_examples/antibody_igG_test/Lumley_paper_igG_levels_graph.png" width="1000">

We found that we needed to use the parameters from the 'Baseline model' and the change-parameters from the 'Age Model'. Doing so, we reproduced the graphs ourselves, see below:

<img src="https://raw.githubusercontent.com/SABS-R3-Epidemiology/epiabm/waning-immunity/python_examples/antibody_igG_test/IgG_validation_graphs.png" width="1000">

Note that the graph is not normalised, in order to be compared with the paper's results. However, in epiabm, the graph is normalised, such that the highest antibody level of age group 16 is set to 1. Therefore, the antibody levels lie between 0 and 1, and so can be used as a multiplier for the force of infection.

The script for these graphs, along with the image outputs, are located in `epiabm\epiabm\python_examples\antibody_igG_test`

We have implemented their parameter values in the parameters file, as below:

## Antibody Level Parameters
- **igg_peak_at_age_41**: 4.26, the maximum amount of antibodies a person aged 41 can possibly have. (arbitrary units)
- **igg_half_life_at_age_41**: 85.38, the time taken for the amount of antibodies a person aged 41 has to half, where the time is measured from the point at which the person has the maximum number of antibodies. (days)
- **peak_change_per_10_yrs_age**: 0.21, the change in the maximum amount of antibodies a person has for every 10 years older they are than 41. This number is subtracted for every 10 years they are younger than 41. (arbitrary units)
- **half_life_change_per_10_yrs_age**: 4.07, the change in the half-life of the antibodies a person has for every 10 years older they are than 41. This number is subtracted for every 10 years they are younger than 41. (days)
- **days_positive_pcr_to_max_igg**: 24, the number of days following a positive PCR until the person has the maximum possible number of antibodies. (days)


