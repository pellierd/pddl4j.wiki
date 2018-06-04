# Industrial Problem Description 

A robotics integrator company  wants to improve the movement of robots in a warehouse by using automated planning. The robots have for role to load and unload trays of parts in conveyors connected to robotized cells  which carry out the assembly / manufacture of parts. The image below simply represents this problem:

![Robotics Use Case](http://pddl4j.imag.fr/redepository/wiki/img/robotics-use-case.png "Robotics Use Case")

Currently, the list of orders (loading, unloading, moving, etc.) that robots receive is hard programmed into a database: robots follow instructions in the order in which they appear in that database.

The objective is therefore to propose an automated planning solution for these robots in order to optimize the scheduling of their tasks and thus improve robot availability, minimize travel times, increase part production efficiency, etc. To summarize, it is necessary to determine the optimal scheduling in terms of time.