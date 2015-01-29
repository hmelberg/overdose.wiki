The simulation consists of objects at three levels. Starting from the bottom:

1. **Individuals:** Individuals are characterized by their age and their history (their recent use level and which states they have been in). These objects have methods that determine their risk of overdose death, non-overdose death, and their current use level.
1. **States:** A state contains a set of individuals residing in that state. These individuals may also appear in one of the other sets within the state: The set of individuals that have died in the current period, the set of individuals that have died from OD in the current period, and the set of individuals that will shift to each of the other states at the end of the current period. Each state also affects use levels and the risks associated with any use level (e.g., in OMT a high level of use will have a lower risk of overdose). Each state has methods to identify who will be transferred to other states, as well as methods for updating the individuals. In practice, all individuals will be allocated across the three subclasses of States:
  * **NoTreatment** - Users who have never received, or who have exited from, treatment.
  * **DrugFreeTreatment** - Users who receive "traditional" forms of treatment for substance use
  * **OMT** - Users receiving some form of medication meant to replace their use of heroin.
 **Society.** The society contains the three states. It also contains methods for introducing new users into society (recruitment), for initializing the society, and for running the society and outputting simulation results.

 While this set-up has a certain level of complexity, it should hopefully make the final simulation model clean, easy to run, and easy to maintain.
 * Methods for initializing and running a simulation, outputting and visualizing results, etc. are in the Society state.
 * Modelling of (partly) observable shifts between the three states is handled at the state level. Since the individuals are held in a set within the state, the state-transfer risks are free to depend on any set of individual characteristics - but they are still methods of the state-object.
 * Modelling of use trajectories, heterogeneity in use, and death and overdose risks is modelled within the individual object. Updates are called from the state within which an individual resides, and the name of this state is passed along so that use and mortality risks are influenced by the current state.

 Note that the transfer risks from NoTreatment and DrugFreeTreatment into OMT has to be particularly flexibly, as we will need to model movements of users throughout a period in which OMT became gradually more available (age limits, waiting lines etc)