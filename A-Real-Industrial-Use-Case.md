# Industrial Problem Description 

This is a real case that we tackled for a manufacturing company. This company devises supply chains to make pieces of medical equipments. A supply chain consists of independent robotized units/cells, which realize specific operations on the pieces: cleaning, checking, marking, assembling etc. The pieces are put on trays, and mobile robots are programmed to take and to transport the trays between the different units. The image below illustrates this process:

![Robotics Use Case](http://pddl4j.imag.fr/repository/wiki/img/robotics-use-case.png "Robotics Use Case")

There are different kind of pieces at the beginning of the supply chain. A tray contains only one kind of pieces, and, each piece undergoes a sequence of operations from the beginning to the end of the supply chain. At the beginning of the supply chain, a unit is used to store all the trays. The units can have several inputs named "conveyors". The conveyors and the units are specific to a set of pieces: pieces are admissible to identified conveyors and units. Initially, every processing (unit loading/unloading, robot movements etc.) was hard-coded in a database by human operators. Automated planning is now used to optimize unit/robot scheduling and to increase production efficiency.

Try to write and test your own domain/problem files before reading the proposed solution below.

## Robotic Supply Chain Domain

```
;; Defining types
  (:types
    robot - agent
    conveyor unit - location
    piece operation tray - object
  )
```