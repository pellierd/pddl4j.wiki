1. [What is PDDL?](#what-is-pddl)
2. [How to Put the Pieces Together?](#how-to-put-the-pieces-together)
3. [What is next?](#what-is-next)

# What is PDDL?

PDDL (Planning Domain Description Language) is a standard encoding language for “classical” planning tasks.

The components of a PDDL planning task:
* **Requirements:** The requirements defines the types of planning problem, e.g., STRIPS, temporal, etc.
* **Types:** The types of the things in the world that interest us.
* **Objects:** Things in the world that interest us.
* **Predicates:** Properties of objects that we are interested in; can be true or false.
* **Initial state:** The state of the world that we start in.
* **Goal specification:** Things that we want to be true.
* **Actions/Operators:** Ways of changing the state of the world.

# How to Put the Pieces Together?

A planning tasks specified in PDDL are separated into two files:
1. A **domain file** for requirements, types, predicates and actions.
2. A **problem file** for objects, initial state and goal specification.

## Domain Files

Domain files look like this:
```
(define (domain <domain name>) 
    <PDDL code for requirements>
    <PDDL code for types>
    <PDDL code for predicates>
    <PDDL code for first action>
    [...]
    <PDDL code for last action>
)
```
`<domain name>` is a string that identifies the planning domain. 

Examples are available in the redepository: [Logistics](https://github.com/pellierd/pddl4j/tree/master/pddl/logistics/domain.pddl), [Depots](https://github.com/pellierd/pddl4j/tree/master/pddl/depots/domain.pddl), [Gripper](https://github.com/pellierd/pddl4j/tree/master/pddl/gripper/domain.pddl), [Blocksworld](https://github.com/pellierd/pddl4j/tree/master/pddl/blocksworld/domain.pddl), etc.

## Problem Files

Problem files look like this :
```
(define (problem <problem name>) 
  (:domain <domain name>)
  <PDDL code for objects>
  <PDDL code for initial state> 
  <PDDL code for goal specification>
)
```

`<problem name>` is a string that identifies the planning task, e.g. gripper with 4 balls to move.
`<domain name> must match the domain name in the corresponding domain file.

Examples are available in the redepository: [Logistics](https://github.com/pellierd/pddl4j/tree/master/pddl/logistics/p01.pddl), [Depots](https://github.com/pellierd/pddl4j/tree/master/pddl/depots/p01.pddl), [Gripper](https://github.com/pellierd/pddl4j/tree/master/pddl/gripper/p01.pddl), [Blocksworld](https://github.com/pellierd/pddl4j/tree/master/pddl/blocksworld/p01.pddl), etc.

# What is next ?

For those who are newbies in PDDL, start by doing the [Simple Running Example Tutorial](https://github.com/pellierd/pddl4j/wiki/A-simple-running-example). For the others, go directly to the [Real Industrial Use case Tutorial](https://github.com/pellierd/pddl4j/wiki/A-Real-Industrial-Use-Case)