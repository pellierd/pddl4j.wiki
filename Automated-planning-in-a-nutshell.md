# What is planning ?

"Planning is a discipline of Artificial Intelligence that aims at the development of generic algorithms allowing **autonomous systems** to choose and organize their actions to achieve a goal by anticipating their effects (Ghallab, M. and al., 2004)"

![Automated Planning](http://pddl4j.imag.fr/repository/wiki/img/planning.png "Automated Planning")

# An example: robot dockers

![Robot docker problem](http://pddl4j.imag.fr/repository/wiki/img/planning-example.png "Robot docker problem")
![Robot docker plan](http://pddl4j.imag.fr/repository/wiki/img/planning-example7.png "Robot docker plan")

# The planning model
<p align="right">
![alt](http://pddl4j.imag.fr/repository/wiki/img/conceptual-planning-model.png "Planning model")
</p>
![Planning model](http://pddl4j.imag.fr/repository/wiki/img/conceptual-planning-model.png "Planning model")

The conceptual model of planning is made of three components:
* [A state transition system] that models the evolution of the environment,
* [A controller] that chooses the next action to execute and controls its execution,
* [A planner] that, from the specification of a problem in PDDL, synthesizes a plan, i.e., a set of ordered actions, to achieve a goal.

# Model Assumptions

Often, planning models do many simplifying assumptions about the real world:
* The environment is finished
* The environment is completely observable
* The environment is deterministics
* The solution plans are sequential
* The notion of time is implicit, e.g., actions have no duration
* Planning does not interleave action execution 
* Planning is a centralized procedure etc.
   
Simplifying assumptions allow to avoid the combinatorial explosion of the search procedure.

# A set of techniques

Classical representations of planning problems are based on logical representations, e.g., PDDL, OPL, etc. or state variables which are often more compact.

Planning algorithms can be classified in different approaches:
* State space planning
* Plan space planning 
* SAT and CSP techniques 
* Hierarchical planning techniques  (HTN)
* Planning Graph techniques 
* Markov Decision Process techniques 
* Model Checking techniques etc.