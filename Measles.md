# Motivation

Measles is a very age-dependent disease with it being much more apparent in younger people. We have seen that sometimes random-based sampling produces a result that is just as good as age-stratified sampling in EpiOS. We wish to see whether age stratification is needed for such an age-dependent disease or if random sampling produces a good enough method.

# Description of Measles

- No waning immunity
- Young children and infants are most effected - older ages are negligible
- incubation period is typically around 10 to 12 days from exposure to onset of symptoms but
can vary from 7 to 21 days [^2] [^5]
- The period of infectiousness generally starts from 4 days before the rash and lasts up to 4 full
days after the onset of rash [^2] [^5]
- Vaccine is >90% effective [^2]. Are we considering a country without lots/any vaccination widespread ...?
- 15 < R0 < 20 [^2] [^3]

# Modification to Covid Parameters

## Disease Parameters

**Basic reproduction number**
* We will experiment with numbers between 15-20 [^7]

**Latent period**
* We will use 11 days (midpoint of 10 and 12) [^8]

**Asympt infect period (= infectiousness period)**
* We will use (4 before rash onset + 4 after rash onset) = 8 days [^8]

**Means**
* days from early symptoms to rash = 2-4 days [^9] (in InfectGP people therefore spend 2-4 days before developing a rash) - Maybe choose 4 days to match with the fact that people are infectious 4 days before a rash [^8]
* mean_mild_to_recov = 4-7 days [^8]
* mean_gp_to_recov = 7-10 days [^9]
* mean_hosp_to_recov = 3.7 days [^10]
* mean_gp_to_hosp = 4 days [^9] + 1-2 days [^11] [^12] 
* The above is maybe enough and we keep the other parameters involving ICU and death

**Latent to sympt delay**
* In epiabm currently, this value corresponds to a delay from InfectMild or InfectGP to other statuses, but ends up having no effect, as the delay ends up being np.floor(0.5)
* For this reason, I do not see any reason to update this further

**Prob symptomatic, sympt infectiousness, asympt infectiousness**
* Prob_symptomatic roughly equal 0.7 according to chatgpt (no source) simiilar to 0.66 already there
* No info or confirmation on asymptomatics existing, perhaps set sympt and asympt to 1

**Infectiousness profile**
* No clear indications of viral load
* Peak around the rash phenotype time about 14 days according to [^14] (same as covid model)

**Household transmission**

**Host progression lists**
* Could be of the form [a, b, c, 0, 0, ...] as only probabilities for younger age-groups are significant
* 90% of non-immune people exposed to an infective person contract the disease [^13]

## Household parameters [^15]

A table of parameter estimate using two separate datasets on Rhode Island measles cases. These datasets contain observations of symptom onset intervals between two infected individuals in one household.
- 1917-1923 (N = 5762) [^16]
- 1929-1934 (N = 4516) [^17]

Furthermore, another dataset containing incubation period for one individual was extracted.
- 1931 (N = 116) [^18]

|Parameter|1917-1923|1929-1934|
|--------|-----|-----|
|Incubation period|11.6|11.3|
|Generation time|12.2|11.2|
|Time onset-secondary transmission|0.6|0.0|
|Serial interval|12.2|11.2|

where
- Incubation period
Time between contact and infection
- Generation time
Time between infection of a primary case and infection of a secondary case by a primary case
- Time onset-secondary transmission
Time between primary case symptomatic and infection of a secondary case by a primary case
- Serial interval
Time between primary case symptomatic and secondary case symptomatic

## Complications by age

Below is a table adapted from Table 2 of [^19] summarising any complication, hospitalisation and death by age group for reported measles cases in the United States, 1987-2000. We will take any complication to mean InfectGP, hospitalisation to mean InfectHosp and death to mean Death.
||<5 years|5-9 years|10-19 years|20-29 years|>30 years|
|------|----|----|----|----|----|
|Sample Size|28730|6492|18580|9161|4069|
|Any Complication|11883|1173|2369|2656|1399|
|Hospitalisation|7470|612|1612|2075|1107|
|Death|97|9|18|26|27|





# Sources

[1] - [UK government stats 2023](https://www.gov.uk/government/publications/measles-epidemiology-2023/confirmed-cases-of-measles-in-england-by-month-age-and-region-2023)

[2] - [2024 National Measles Guidelines](https://assets.publishing.service.gov.uk/media/65ddd0e9f1cab3001afc4774/national-measles-guidelines-Feb-2024.pdf)

[3] - [Case Study: Measles transmission on Marshall Islands](https://academic.oup.com/cid/article/42/3/315/377130)

[4] - [Example Measles model](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8117973/)

[5] - [Measles Information](https://assets.publishing.service.gov.uk/media/5e021b9140f0b6665e80187b/Greenbook_chapter_21_Measles_December_2019.pdf)

[6] - [R0 of measles](https://www.thelancet.com/journals/laninf/article/PIIS1473-3099(17)30307-9/abstract)

[7] - [2024 National Measles Guidance (2024)](https://assets.publishing.service.gov.uk/media/65ddd0e9f1cab3001afc4774/national-measles-guidelines-Feb-2024.pdf)

[8] - [Hester et al. (2019) Measles Hospitalizations at a United States Children’s Hospital 2011–2017 Table 1](https://www.who.int/news-room/fact-sheets/detail/measles)

[9] - [WHO Measles outbreak guide (2022) pg 3](https://www.who.int/publications/i/item/9789240052079)

[10] - [Measles Hospitalizations in US](https://journals.lww.com/pidj/fulltext/2019/06000/measles_hospitalizations_at_a_united_states.1.aspx)

[11] - [Donadel et al. (2021) Risk factors for measles deaths among children during a Nationwide measles outbreak – Romania, 2016–2018 (duration between measles rash onset and hospitalization = 2 days)](https://bmcinfectdis.biomedcentral.com/articles/10.1186/s12879-021-05966-3)

[12] - [Lee et al. (2019) Increase in Infant Measles Deaths During a Nationwide Measles Outbreak—Mongolia, 2015–2016 (days between rash onset and hospitalization < 2 days)](https://academic.oup.com/jid/article/220/11/1771/5421809)

[13] - [European Centre for Disease Prevention and Control Factsheet](https://www.ecdc.europa.eu/en/measles/facts)

[14] - [Rubella, Measles](https://wwwnc.cdc.gov/travel/yellowbook/2024/infections-diseases/rubeola-measles)

[15] - [Analysis table](https://www.sciencedirect.com/science/article/pii/S0022519311003146)

[16] - [1917-1923 Dataset](https://academic.oup.com/aje/article/5/5/635/103736)

[17] - [1929-1934 Dataset](https://www.jstor.org/stable/984949)

[18] - [1931 Dataset](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2313398/)

[19]: [Perry and Halsey (2004) - The Clinical Significance of Measles: A Review](https://doi.org/10.1086/377712)



[^1]: https://www.gov.uk/government/publications/measles-epidemiology-2023/confirmed-cases-of-measles-in-england-by-month-age-and-region-2023

[^2]: https://assets.publishing.service.gov.uk/media/65ddd0e9f1cab3001afc4774/national-measles-guidelines-Feb-2024.pdf

[^3]: https://academic.oup.com/cid/article/42/3/315/377130

[^4]: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8117973/

[^5]: https://assets.publishing.service.gov.uk/media/5e021b9140f0b6665e80187b/Greenbook_chapter_21_Measles_December_2019.pdf

[^6]: https://www.thelancet.com/journals/laninf/article/PIIS1473-3099(17)30307-9/abstract

[^7]: https://assets.publishing.service.gov.uk/media/65ddd0e9f1cab3001afc4774/national-measles-guidelines-Feb-2024.pdf

[^8]: https://www.who.int/news-room/fact-sheets/detail/measles

[^9]: https://www.who.int/publications/i/item/9789240052079

[^10]: https://journals.lww.com/pidj/fulltext/2019/06000/measles_hospitalizations_at_a_united_states.1.aspx

[^11]: https://bmcinfectdis.biomedcentral.com/articles/10.1186/s12879-021-05966-3

[^12]: https://academic.oup.com/jid/article/220/11/1771/5421809

[^13]: https://www.ecdc.europa.eu/en/measles/facts

[^14]: https://wwwnc.cdc.gov/travel/yellowbook/2024/infections-diseases/rubeola-measles

[^15]: https://www.sciencedirect.com/science/article/pii/S0022519311003146 

[^16]: https://academic.oup.com/aje/article/5/5/635/103736

[^17]: https://www.jstor.org/stable/984949

[^18]: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2313398/

[^19]: https://doi.org/10.1086/377712

