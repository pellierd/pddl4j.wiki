# What is PDDL ?

PDDL (Planning Domain Description Language) is a standard encoding language for “classical” planning tasks.

The components of a PDDL planning task:
* **Objects:** Things in the world that interest us.
* **Predicates:** Properties of objects that we are interested in; can be true or false.
* **Initial state:** The state of the world that we start in.
* **Goal specification:** Things that we want to be true.
* **Actions/Operators:** Ways of changing the state of the world.

# How to Put the Pieces Together

A planning tasks specified in PDDL are separated into two files:
1. A **domain file** for predicates and actions.
2. A **problem file** for objects, initial state and goal specification.

## Domain Files

Domain files look like this:
```
( define (domain <domain name>) 
    <PDDL code for predicates> <PDDL code for first action>
    [...]
    <PDDL code for last action>
)
```
`<domain name>` is a string that identifies the planning domain. 

Examples are available in the redepository: [Logistics](https://github.com/pellierd/pddl4j/tree/master/pddl/logistics/domain.pddl) [Depots](https://github.com/pellierd/pddl4j/tree/master/pddl/depots/domain.pddl), [Gripper](https://github.com/pellierd/pddl4j/tree/master/pddl/gripper/domain.pddl) [Blocksworld](https://github.com/pellierd/pddl4j/tree/master/pddl/blocksworld/domain.pddl), etc.

## Problem Files

Problem files look like this :
```
(define (problem <problem name>) ( : domain <domain name>)
<PDDL code for objects>
<PDDL code for initial state> <PDDL code for goal specification >
)
```

`<problem name>` is a string that identifies the planning task, e.g. gripper with 4 balls to move.
`<domain name> must match the domain name in the corresponding domain file.

Examples are available in the redepository: [Logistics](https://github.com/pellierd/pddl4j/tree/master/pddl/logistics/pb01.pddl) [Depots](https://github.com/pellierd/pddl4j/tree/master/pddl/depots/pb01.pddl), [Gripper](https://github.com/pellierd/pddl4j/tree/master/pddl/gripper/pb01.pddl) [Blocksworld](https://github.com/pellierd/pddl4j/tree/master/pddl/blocksworld/pb01.pddl), etc.