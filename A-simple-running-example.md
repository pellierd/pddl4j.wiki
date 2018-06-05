1. [Problem Description: Logistics](#problem-description-logistics)
2. [The Requirements](#the-requirements)
3. [The Types](#the-types)
4. [The Objects](#the-objects)
5. [The Predicates](#the-predicates)
6. [The Initial State](#the-initial-state)
7. [The Goal Specification](#the-goal-specification)
8. [The Operators](#the-operators)

# Problem Description: Logistics

There are one truck and one plane that can move packages between different airports and place in cities. Initially, the truck is located in Paris airport. The plane and two package are located in London airport. Paris has two places : south, north. We want the first package in the north and the second in the south.

* **Requirements:** This problem is a simple STRIPS typed planning problem.
* **Types:** plane, one truck, two packages, two airports, four depots
* **Objects:** One plane, one truck, two packages, two airports, four depots
* **Predicates:** Is t a truck? Is a a plan? Is at t location l?, etc.
* **Initial state:** The truck is in Paris airport. The plane is London airport, etc.
* **Goal specification:** The first packages have to be moved in the north and the second in the south
* **Actions/Operators:** The truck can drive between locations, load or unload, etc.

*** 
#### TO DO : Create the logistics planning domain and problem 

Create a file called ```logistics.pddl``` and file called ```problem.pddl``` in which you will copy the PDDL descriptions of the problem of the running example as you go. You can use the text editor of your choice.

A planning tasks specified in PDDL are separated into two files:
1. A **domain file** for requirements, types, predicates and actions.
2. A **problem file** for objects, initial state and goal specification.

The domain file look like this:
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
where:
  * `<domain name>` is a string that identifies the planning domain. 

and the problem file look like this :
```
(define (problem <problem name>) 
  (:domain <domain name>)
  <PDDL code for objects>
  <PDDL code for initial state> 
  <PDDL code for goal specification>
)
```
where:
  * `<problem name>` is a string that identifies the planning task, e.g. gripper with 4 balls to move.
  * `<domain name> must match the domain name in the corresponding domain file.

***

# Description of the logistics domain 

There are one truck and one plane that can move packages between different airports and place in cities. Initially, the truck is located in Paris airport. The plane and two package are located in London airport. Paris has two places : south, north. We want the first package in the north and the second in the south.

* **Requirements:** This problem is a simple STRIPS typed planning problem.
* **Types:** plane, one truck, two packages, two airports, four depots
* **Objects:** One plane, one truck, two packages, two airports, four depots
* **Predicates:** Is t a truck? Is a a plan? Is at t location l?, etc.
* **Initial state:** The truck is in Paris airport. The plane is London airport, etc.
* **Goal specification:** The first packages have to be moved in the north and the second in the south
* **Actions/Operators:** The truck can drive between locations, load or unload, etc.

*** 
#### TO DO : Create the logistics planning domain and problem 

Create a file called ```logistics.pddl``` and file called ```problem.pddl``` in which you will copy the PDDL descriptions of the problem of the running example as you go. You can use the text editor of your choice.

A planning tasks specified in PDDL are separated into two files:
1. A **domain file** for requirements, types, predicates and actions.
2. A **problem file** for objects, initial state and goal specification.

The domain file look like this:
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
where:
  * `<domain name>` is a string that identifies the planning domain. 

and the problem file look like this :
```
(define (problem <problem name>) 
  (:domain <domain name>)
  <PDDL code for objects>
  <PDDL code for initial state> 
  <PDDL code for goal specification>
)
```
where:
  * `<problem name>` is a string that identifies the planning task, e.g. gripper with 4 balls to move.
  * `<domain name> must match the domain name in the corresponding domain file.

***


# The Requirements

Requirements :
* STRIPS : operators description used only positive preconditions and can have positive and negative effects. Everything else is not allowed.
* typing : Things of the world can be typed.

In PDDL :
```
(:requirements :strips :typing)
```
# The Types

Types :
* Places, cities and physical object are considered as objects
* Packages and vehicle are physical objects.
* Trucks and airplanes are considered as vehicles
* Airports and locations are considered as places.

In PDDL :
```
(:types city place physobj - object
          package vehicle - physobj
          truck airplane - vehicle
          airport location - place
  )
```

# The Objects

Objects :
* Truck : _truck_
* Airplane: _airplane_ 
* Airports : _cdg_, _lhr_
* Places : _north_, _south_
* Cities : _london_, _paris_
* Packages : _p1_, _p2_ 

In PDDL:
```
(:objects plane - airplane
          truck - truck
          cdg lhr - airport
          south north - location
          paris london - city
          p1 p2 - package)
````

# The Predicates

Predicates :
* _in-city(loc, city)_ - true iff a place _loc_ is in the city _city_
* _at(obj, loc)_ - true iff a physical object _obj_ is at place _loc_ 
* _in(pkg, veh)_ - true iff the a package _pkg_ is in a vehicle _veh_ 

In PDDL :
```
(:predicates (in-city ?loc - place ?city - city)
	     (at ?obj - physobj ?loc - place)
	     (in ?pkg - package ?veh - vehicle))
```

# The Initial state

Initial state :
* _in-city(cdg, paris)_ and _in-city(lhr, london)_ are true. 
* _in-city(north, paris)_ and _in-city(south, paris)_ are true.
* _at(plane, lhr)_, _at(truck, cdg)_ are true.
* _at(p1, lhr)_, _at(p2, lhr)_ are true.
* Everything else is false.

In PDDL :
```
(:init (in-city cdg paris)
       (in-city lhr london)
       (in-city north paris)
       (in-city south paris)
       (at plane lhr)
       (at truck cdg)
       (at p1 lhr)
       (at p2 lhr)
  )
```

# The Goal Specification

Goal specification :
* _at(p1, north)_ and _at(p2, south)_ must be true.
* Everything else we don’t care about.

In PDDL :
```
(:goal (and (at p1 north) 
            (at p2 south))
)
```

# The Operators

## Load Truck Operator

Action/Operator :
* **Description** : Load an package _kg_ in a truck _truck_ at a place _loc_.
* **Precondition** : _at(pkg, loc)_ and _at(truck, loc)_ must be true.
* **Effect** : _in(pkg, truck)_ becomes true and _at(pkg, loc)_ becomes false. Everything else doesn’t change.

In PDDL :
```
(:action load-truck
    :parameters (?pkg - package ?truck - truck ?loc - place)
    :precondition (and (at ?truck ?loc) (at ?pkg ?loc))
    :effect (and (not (at ?pkg ?loc)) (in ?pkg ?truck))
)
```

## Load Airplane Operator

Action/Operator :
* **Description** : Load an object _pkg_ in a airplane _airplane_ at a place _loc_.
* **Precondition** : _at(pkg, loc)_ and _at(airplane, loc)_ must be true.
* **Effect** : _in(pkg, airplane)_ becomes true and _at(airplane, loc)_ becomes false. Everything else doesn’t change.

In PDDL :
```
(:action loadd-airplane
   :parameters (?pkg - package ?airplane - airplane ?loc - place)
   :precondition (and (at ?pkg ?loc) (at ?airplane ?loc))
   :effect (and (not (at ?pkg ?loc)) (in ?pkg ?airplane))
)
```

## Unload Truck Operator

Action/Operator :
* **Description** : Unload a package _pkg_ in a truck _truck_ at a place _loc_.
* **Precondition** : _in(pkg, truck)_ and _at(truc, loc)_ must be true.
* **Effect** : _at(pkg, loc)_ becomes true _in(pkg, truck)_ becomes false. Everything else doesn’t change.

In PDDL :
```
(:action unload-truck
   :parameters (?pkg - package ?truck - truck ?loc - place)
   :precondition (and (at ?truck ?loc) (in ?pkg ?truck))
   :effect (and (not (in ?pkg ?truck)) (at ?pkg ?loc))
)
```

## Unload Airplane Operator

Action/Operator :
* **Description** : Unload a package _pkg_ in a airplane _airplane_ at a place _loc_.
* **Precondition** : _in(pkg, airplane)_ and _at(airplane, loc)_ must be true.
* **Effect** : _at(pkg, loc)_ becomes true _in(pkg, airplane)_ becomes false. Everything else doesn’t change.

In PDDL :
```
 (:action unload-airplane
  :parameters (?pkg - package ?airplane - airplane ?loc - place)
  :precondition (and (in ?pkg ?airplane) (at ?airplane ?loc))
  :effect (and (not (in ?pkg ?airplane)) (at ?pkg ?loc))
 )
```

## Fly-airplane Operator

Action/Operator :
* **Description** : Fly airplane _pkg_ from a location _loc-from_ to a location _loc-to_.
* **Precondition** : _at(pkg, loc-from)_ must be true.
* **Effect** : _at(pkg, loc-to)_ becomes true and _at(p, loc-from)_ becomes false. Everything else doesn’t change.

In PDDL :
```
(:action fly-airplane
    :parameters (?airplane - airplane ?loc-from - airport ?loc-to - airport)
    :precondition (at ?airplane ?loc-from)
    :effect (and (not (at ?airplane ?loc-from)) (at ?airplane ?loc-to))
 )
```

## Drive-truck Operator

Action/Operator :
* **Description** : Drive truck _truck_ from a location _loc-from_ to a location _loc-to_.
* **Precondition** : _at(truck, loc-from)_ must be true.
* **Effect** : _at(truck, loc-to)_ becomes true and _at(truck, loc-from)_ becomes false. Everything else doesn’t change.

In PDDL :
```
(:action drive-truck
    :parameters (?truck - truck ?loc-from - place ?loc-to - place ?city - city)
    :precondition (and (at ?truck ?loc-from) (in-city ?loc-from ?city) (in-city ?loc-to ?city))
    :effect (and (not (at ?truck ?loc-from)) (at ?truck ?loc-to))
 )
```

## A Note on Action Effects

Action effects can be more complicated than seen so far. They can be universally quantified :
```
(forall (?v1 ... ?vn) <effect >)
```
They can be conditional : 
```
(when <condition > <effect >)
```

They can have cost.

They can have duration and time constrainst, etc.

A complete description of PDDL is available :  [BNF-PDDL-3.1.pddl](http://pddl4j.imag.fr/redepository/wiki/BNF-PDDL-3.1.pdf)

***

#### TO DO: Run the example with the PDDL4J web application 

 1. Click to [PDDL4J web application](http://pddl4j.imag.fr/remote/app/):
 2. upload your ``logistics.pddl`` file by clicking on button add a domain
 3. upload your ``problem.pddl`` file by clicking on button add a problem
 4. click on the button _Find solution_
 
The result will be displayed as followed:

![PDDL4J Web App](http://pddl4j.imag.fr/redepository/wiki/img/pddl4j-web.png)


**NOTE:** The domain file and the problem file of the logistics running example are available for downloading for those who do not progressively copy paste the running example:
  - [logistics.pddl](http://pddl4j.imag.fr/redepository/wiki/logistics.pddl)
  - [problem.pddl](http://pddl4j.imag.fr/redepository/wiki/problem.pddl)
 

***

***
#### TO DO: Run the example using the binary distribution of PDD4J. 

   1. Open a terminal  
   2. Check that java 8 is installed:
   ```
   > java -version
   ```
   If java 8 is not installed follow this [link](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). 

   3. Create a directory called PDDL4J
   ```
   > mkdir pddl4J
   ```
   4. Go to the directory: 
   ```
   > cd pddl4j
   ```
   5. Download the binary: 
   ```
   > wget http://pddl4j.imag.fr/redepository/pddl4j/binary/pddl4j-VERSION.jar
   ```
   6. Download the binary: 
   ```
   > wget http://pddl4j.imag.fr/redepository/wiki/logistics.pddl
   ```
   7. Download the binary: 
   ```
   > wget http://pddl4j.imag.fr/redepository/wiki/problem.pddl
   ```
   8. Run the example:
   ```
   > java -javaagent:build/libs/pddl4j-VERSION.jar -Xms2048m -Xmx2048m \\ 
          fr.uga.pddl4j.planners.hsp.HSP -o logistics.pddl -f problem.pddl
   ```

  * The JVM (Java Virtual Machine) arguments:
       * ```-javaagent``` allows to get information on the memory usage of the planner 
       * ```-XMS``` and  ```-XMX``` allow to set the maximum heap size and the maximum memory size that can be used by the JVM

The result will be printed as followed:   
  ```
parsing domain file "logistics.pddl" done successfully
parsing problem file "problem.pddl" done successfully

encoding problem done successfully (28 ops, 17 facts)

found plan as follows:

00: (        loadd-airplane p1 plane lhr) [1]
01: (        loadd-airplane p2 plane lhr) [1]
02: (         fly-airplane plane lhr cdg) [1]
03: (       unload-airplane p1 plane cdg) [1]
04: (       unload-airplane p2 plane cdg) [1]
05: (            load-truck p1 truck cdg) [1]
06: (            load-truck p2 truck cdg) [1]
07: (  drive-truck truck cdg south paris) [1]
08: (        unload-truck p2 truck south) [1]
09: (drive-truck truck south north paris) [1]
10: (        unload-truck p1 truck north) [1]

plan total cost: 11,00


time spent:       0,09 seconds parsing 
                  0,03 seconds encoding 
                  0,01 seconds searching
                  0,13 seconds total time

memory used:      0,02 MBytes for problem representation
                  0,01 MBytes for searching
                  0,03 MBytes total

```
***