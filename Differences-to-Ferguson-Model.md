# Differences to Ferguson Model

This page details the location and nature of any changes we have made to the Ferguson Model in our implementation, where it was not possible/desirable to reimplement the original version exactly.

## Template Issue
**Location:** `pyEpiabm/pyEpiabm/test_file.py`  
**Implementation:** We bulk generate random numbers at the start of the simulation, instead of generating them on the fly.  
**Motivation:** On the fly random number generation is much slower in python than C++ so this had become prohibitively expensive.  
**Behaviour:** This should not change the behaviour of the model.  
**Validation:** This has not been explicitly validated against the Ferguson implementation.

## Pseudorandom Number Generator
**Location:** `py/Epiabm/pyEpiabm/utility/random_methods.py`

**Change:** We use `numpy.random.random()` to generate pseudorandom numbers instead of using the implemented `covid_sim_rand()`, the equivalent of what is used in Ferguson's model. 

**Motivation:** It is simpler and clearer.

**Behaviour:** This should not change the behaviour of the model. 

**Validation:** Validation will be done to compare the distribution of the `covid_sim_rand()` to the uniform distribution, to confirm it has the same behaviour than the `numpy.random.random()`.