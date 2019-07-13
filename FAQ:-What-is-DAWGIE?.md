# Introduction

It is an application that spans (or selects from) classical Information Systems Software. It is in part System Software because it manages what jobs to run and where to run them. It is in part Application Software because the extensions provided by users define the specific work to be done in the jobs it runs. The specific work to be done can be specific to a certain task like finding exoplanets via a specific technique. The specific work can also be more general like detecting a change in a travel request then updating subsequent required paperwork and sending notifications to those that need to know. The work itself is defined by the person(s) using DAWGIE and can be either vertical or horizontal or somewhere in between.

When developing DAWGIE, it was meant to be a software agent that had awareness of its environment and react to it in order to always have a current best estimate. It has met this goal.

DAWGIE's environment consists of three independent spaces: Software version, data version and target. The environment has a fourth space that is dependent on the independent spaces software and data versions: Time as measured by a run ID and not the wall clock.

When DAWGIE detects, through events and not polling, a change in any of its independent spaces, DAWGIE will determine what elements are affected by the change and begin to orchestrate jobs to propagate the changes throughout to maintain the current best estimate. Rather than execute all jobs possible, DAWGIE is able to determine the minimum amount of work that is required to transition from the current state to the current best estimate from detected changes. While this matters little if the work takes minuscule effort to accomplish, it matters when the work to be done is significant.

# Nomenclature

* current best estimate  
    The lingo used during DAWGIEs development was that computational elements input and output state vectors. Output state vectors represent the state of the computational element with all of it is inputs. Input state vectors are simply output state vectors from other computational elements. Therefore, the current best estimate is the complete set of output state vectors based on the most recent (or best) information.
* data version
* software version
* target

# Awareness
## Software Version
## Data Version
## Time