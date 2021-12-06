# Differences to Ferguson Model

This page details the location and nature of any changes we have made to the Ferguson Model in our implementation, where it was not possible/desirable to reimplement the original version exactly.

## Template Issue
**Location:** `pyEpiabm/pyEpiabm/test_file.py`  
**Implementation:** We bulk generate random numbers at the start of the simulation, instead of generating them on the fly.  
**Motivation:** On the fly random number generation is much slower in python than C++ so this had become prohibitively expensive.  
**Behaviour:** This should not change the behaviour of the model.  
**Validation:** This has not been explicitly validated against the Ferguson implementation.

