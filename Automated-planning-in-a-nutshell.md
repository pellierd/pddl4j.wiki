# What is planning ?

"Planning is a discipline of Artificial Intelligence that aims at the development of generic algorithms allowing **autonomous systems** to choose and organize their actions to achieve a goal by anticipating their effects (Ghallab, M. and al., 2004)"

![Automated Planning](http://pddl4j.imag.fr/repository/wiki/img/planning.png "Automated Planning")

# An example: robot dockers

![Robot docker problem](http://pddl4j.imag.fr/repository/wiki/img/planning-example.png "Robot docker problem")
![Robot docker plan](http://pddl4j.imag.fr/repository/wiki/img/planning-example7.png "Robot docker plan")

# The planning model
![Planning model](http://pddl4j.imag.fr/repository/wiki/img/conceptual-planning-model.png "Planning model")
The conceptual model of planning can be described by \alert{the interaction of three components:}
      \begin{enumerate}
      \item \em{A state transition system} that models the evolution of the environment
      \item \em{A controller} that chooses the next action to execute and controls its execution
      \item \em{A planner} that from the specification of a problem in a descriptive language, e.g., PDDL, synthesizes a plan, i.e., an ordered set of actions, to achieve a goal
      \end{enumerate}
      \item[$\Rightarrow$] \alert{declarative (non-procedural) way of specifying what to do rather than how to do it}