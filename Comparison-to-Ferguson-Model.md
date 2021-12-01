# Comparison to Ferguson Model

This page details the location and nature of any alternative implementations we have added alongside the Ferguson Model in our implementation, allowing comparison of both methods.

## Template Issue
**Location:** `pyEpiabm/pyEpiabm/test_file.py`, the `sweeper()` function  
**Ferguson:** They randomly determine the entire fate of an individual upon exposure.  
**Alternative:** We randomly determine the fate of an individual on a stage-by-stage basis, so the time of progression of an individual to the next stage is only determined when entering the previous stage.  
**Motivation:** This allows for reaction to changing policy, or updating hospital densities etc.  
**Behaviour:** This should only change the behaviour of the model if further progression is time dependant (i.e. a new drug is made available, or medical treatment effectiveness depends on (time-dependant) patient numbers), which is favourable behaviour for the model.  
**Validation:** This has not been explicitly validated against the Ferguson implementation.

