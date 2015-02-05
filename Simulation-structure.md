The simulation consists of different classes of objects:

1. **Individuals:** Individuals are objects that contain the present state and attributes of a single user, as well as their history within the simulation. Individuals are characterised by their age and their history: The states they have inhabited, the overdoses they have survived, and their use level histories. Logged outcome information will primarily be drawn from these.
1. **States:** States are objects that contain information on the current and past attributes of states, in so far as these may affect the different risks faced by the individual. For instance: If transmission of "safe use tips" is important, the age distribution or use experience of non-treated individuals may affect the risks of use for new users. If the number of individuals in OMT shifts demand and supply of different substances in the illicit market, this would influence the risks faced by those outside of treatment. There will be three subclasses of States:
  * **NoTreatment**
  * **DrugFreeTreatment**
  * **OMT**
* **Risk** Risks are objects that specify a specific type of risk. The have methods for returning the risk, and for returning the realised result (e.g., calculating an individual's risk of death and drawing a random number to see if the risk is realised). They have an important attribute in the form of a list of free parameters, which list the arguments that need to be specified to the risk-method in order for the risk to be calculated.
* **Society.** The society is the top level object. It contains:
    * *The three states*
    * *The individuals*
    * *Scenario methods* for constructing a new scenario, selecting a pre-existing scenario, or saving a constructed scenario
    * *Output methods* for displaying various results
    * *Argument slider methods* for creating argument sliders that adjust the free arguments of the risk objects. In this way, the impact of the different free arguments can be quickly examined in an intuitive way.


 While this set-up has a certain level of complexity, it should hopefully make the final simulation model clean, easy to run, and easy to maintain.
 * Methods for initializing and running simulations, adjusting, outputting and visualizing results, etc. are in the Society state.
 * Individuals and state objects log the present state and history of any specific simulation run.
 * Risk objects specify all the substantial modelling assumptions, in a format that makes it easy to specify and refer to different sets of assumptions (functional forms and argument values).
