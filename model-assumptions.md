## Introduction
The purpose of the overdose model is to create a structure that draws out the implications for *total overdose mortality trends* that would follow from *a set of assumptions regarding functional forms and parameters*. Some of these assumptions will be based on estimates from data or the judgment of researchers familiar with the topic. Others will be unknown or known within bounds. Functional forms and assumptions are expected to be a topic of debate within the group. It is important that the assumptions used in any specific simulation run can be easily displayed, explained and discussed, that they are easily stored as documentation, and that they can be quickly and easily modified to construct new scenarios.

## Desired flexibility

For each type of risk modelled, the functional form and parameter assumptions should be modelled separately from that of other risks.

* *Reproducible* The outcome of the study is likely to be a comparison of model outcomes under different assumptions. A set of assumptions for all the different risks involved could be called a "scenario." Such scenarios should be easy to store, refer to, modify and reapply.
* *Independence of assumptions* It should be possible to switch out functions and assumptions for one type of risk without affecting the rest of the model.
* *Interpretability* The specification for a specific type of risk should be coded in a way that is understandable to non-coders, so that chosen assumptions are understood and alternative proposals can be suggested and coded almost "on the fly"
* *Flexibility within simulation runs* In practice, drug markets, treatment availability, disease risks and other factors might change over time. It should be possible to model such changes within a period in a transparent way.
* *Adjustable variables* When a particular set of assumptions is used, the model will generate the likely mortality path that a user population would have experienced under these assumptions. It is expected that a number of parameters will be unknown, or known only within bounds or with high uncertainty. For such parameters, we will want to specify these as variables in the function that runs the simulation. In this way, we will be able to quickly change and adjust these variables so as to identify combinations of assumptions that would make "predicted" mortality trends similar to the ones that were actually observed in the 2000-2014 period.
* *Flexibility across simulation runs* Different scenarios may have different sets of free/fixed assumptions. The set-up for the adjustable variables has to be able to accommodate this "automatically" - while ensuring that all variables are specified.

## Types of "risks" modelled

* *Transitions risks* - Users outside of treatment will enter treatment, others may be in treatment and exit. The probability of making a transition could depend on rules (e.g., the age limits initially placed on OMT treatment), the capacity of the treatment system, past use, experienced problems, etc.
* *Use* - Use will change over time. As individuals enter drug free treatment, they are likely to use less. If they leave such treatment, they are likely to use more. Their use may also change with prices in the illicit market, etc.
* *Overdose risk* - Using a given quantity of drugs carries different health risks in different contexts. A user out of treatment may have reduced tolerance, a user in treatment may be in better physical shape due to a more stable life situation and better nutrition, an older user may have less robust health on average, etc.
* *Death* - Death may be due to overdoses, but it may also be due to other causes. In both cases, the risk is likely to vary with context, such as age, the access to health care in treatment and outside of treatment, the stability of drug use levels, etc.
