1. [Logistics Problem Description](#problem-description-logistics)
2. [The Requirements](#the-requirements)
3. [The Types](#the-types)
4. [The Objects](#the-objects)
5. [The Predicates](#the-predicates)
6. [The Initial State](#the-initial-state)
7. [The Goal Specification](#the-goal-specification)
8. [The Operators](#the-operators)

# Logistics Domain Description

We will use this domain to illustrate how to represent a planning task in PDDL.

In logistics, there are trucks and airplanes that can move packages between different airports and cities. We assume that in the initial state there is a truck in Paris airport. An airplane and two packages are in London airport. Paris has two places : south and north. The goal is to have one package in the north location and the other one in the south location.

Create two text files respectively called ```logistics_domain.pddl``` and ```logistics_p0.pddl```. You can choose whatever text editor you want.

Remember that PDDL requires two files:
1. A **domain file** for requirements, types, predicates and actions.
2. A **problem file** for objects, initial state and goal specification.

The domain file is like this:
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
  * `<domain name>` is a string that identifies the planning domain. Here is "logistics".

and the problem is like this :
```
(define (problem <problem name>) 
  (:domain <domain name>)
  <PDDL code for objects>
  <PDDL code for initial state> 
  <PDDL code for goal specification>
)
```
where:
  * `<problem name>` is the string that identifies the planning problem to solve, e.g. "logistics_p0",
  * `<domain name> must match the domain name in the corresponding domain file. Therefore, you must use "logistics" here.

# The Requirements

The requirements for this logistics example are:
* strips : the actions will only use positive preconditions (predicates that must be true in the current state to trigger actions) and deterministic effects (effects that necessarily follow action triggering). Nothing else is allowed.
* typing : we will use "types" like in OO programming to represent sets of objects in the world.

In ```logistics_domain.pddl``` file, write :
```
(:requirements :strips :typing)
```
# The Types

We will use the following types:
* Places, cities and physical objects are considered as objects,
* Packages and vehicles are physical objects,
* Trucks and airplanes are vehicles,
* Airports and locations are places.

In PDDL, we write:
```
(:types city place physobj - object
          package vehicle - physobj
          truck airplane - vehicle
          airport location - place
  )
```

# The Objects

In this example, we use the following objects:
* A Truck : _truck_
* An airplane: _airplane_ 
* Two airports : _cdg_, _lhr_
* Two places : _north_, _south_
* Two cities : _london_, _paris_
* Two packages : _p1_, _p2_ 

In PDDL, we write:
```
(:objects plane - airplane
          truck - truck
          cdg lhr - airport
          south north - location
          paris london - city
          p1 p2 - package)
````

# The Predicates

We will use the following predicates:
* _in-city(loc, city)_ - true iff a place _loc_ is in the city _city_
* _at(obj, loc)_ - true iff a physical object _obj_ is at place _loc_ 
* _in(pkg, veh)_ - true iff the a package _pkg_ is in a vehicle _veh_ 

In PDDL, question marks are used for variables:
```
(:predicates (in-city ?loc - place ?city - city)
	     (at ?obj - physobj ?loc - place)
	     (in ?pkg - package ?veh - vehicle))
```

# The Initial state

The initial state is a set of ground predicates. A predicate is ground iff all the variables are bound to objects. The ground predicates in the initial state represent true facts in this state. Any fact that is not represented in a state is false:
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

The goal is to have _at(p1, north)_ and _at(p2, south)_ in the final state (no matter the truth value of the other predicates). In PDDL, we write:
```
(:goal (and (at p1 north) 
            (at p2 south))
)
```

# The Operators

In this tutorial, we will use indifferently the words "action" and "operator" (though in planning community, actions are ground operators). Operators are the means to change the states of the world. 

## Load Truck Operator

For instance, in the logistics domain, a truck can be loaded... And to load a truck, we need a package _kg_ and a truck _truck_ at a place _loc_. To load _kg_ in _truck_, these two objects must be at the same place _loc_. The effects of loading _kg_ in _truck_ are that _in(pkg, truck)_ becomes true and _at(pkg, loc)_ becomes false. Any other fact in the current state does not change:
```
(:action load-truck
    :parameters (?pkg - package ?truck - truck ?loc - place)
    :precondition (and (at ?truck ?loc) (at ?pkg ?loc))
    :effect (and (not (at ?pkg ?loc)) (in ?pkg ?truck))
)
```

## Load Airplane Operator

Action/Operator :
* **Description** : Load a package _pkg_ in an airplane _airplane_ at a place _loc_,
* **Precondition** : _at(pkg, loc)_ and _at(airplane, loc)_ must be true,
* **Effect** : _in(pkg, airplane)_ becomes true and _at(airplane, loc)_ becomes false.

In PDDL:
```
(:action load-airplane
   :parameters (?pkg - package ?airplane - airplane ?loc - place)
   :precondition (and (at ?pkg ?loc) (at ?airplane ?loc))
   :effect (and (not (at ?pkg ?loc)) (in ?pkg ?airplane))
)
```

## Unload Truck Operator

Action/Operator :
* **Description** : Unload a package _pkg_ in a truck _truck_ at a place _loc_,
* **Precondition** : _in(pkg, truck)_ and _at(truc, loc)_ must be true,
* **Effect** : _at(pkg, loc)_ becomes true and _in(pkg, truck)_ becomes false.

In PDDL:
```
(:action unload-truck
   :parameters (?pkg - package ?truck - truck ?loc - place)
   :precondition (and (at ?truck ?loc) (in ?pkg ?truck))
   :effect (and (not (in ?pkg ?truck)) (at ?pkg ?loc))
)
```

## Unload Airplane Operator

Action/Operator :
* **Description** : Unload a package _pkg_ in an airplane _airplane_ at a place _loc_,
* **Precondition** : _in(pkg, airplane)_ and _at(airplane, loc)_ must be true,
* **Effect** : _at(pkg, loc)_ becomes true and _in(pkg, airplane)_ becomes false.

In PDDL:
```
 (:action unload-airplane
  :parameters (?pkg - package ?airplane - airplane ?loc - place)
  :precondition (and (in ?pkg ?airplane) (at ?airplane ?loc))
  :effect (and (not (in ?pkg ?airplane)) (at ?pkg ?loc))
 )
```

## Fly-airplane Operator

Action/Operator :
* **Description** : Fly airplane _pkg_ from a location _loc-from_ to a location _loc-to_,
* **Precondition** : _at(pkg, loc-from)_ must be true,
* **Effect** : _at(pkg, loc-to)_ becomes true and _at(p, loc-from)_ becomes false.

In PDDL:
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

A complete description of PDDL is available :  [BNF-PDDL-3.1.pddl](http://pddl4j.imag.fr/repository/wiki/BNF-PDDL-3.1.pdf)

***

#### TO DO: Run the example with the PDDL4J web application 

 1. Click to [PDDL4J web application](http://pddl4j.imag.fr/remote/app/):
 2. upload your ``logistics.pddl`` file by clicking on button add a domain
 3. upload your ``problem.pddl`` file by clicking on button add a problem
 4. click on the button _Find solution_
 
The result will be displayed as followed:

![PDDL4J Web App](http://pddl4j.imag.fr/repository/wiki/img/pddl4j-web.png)


**NOTE:** The domain file and the problem file of the logistics running example are available for downloading for those who do not progressively copy paste the running example:
  - [logistics.pddl](http://pddl4j.imag.fr/repository/wiki/logistics.pddl)
  - [problem.pddl](http://pddl4j.imag.fr/repository/wiki/problem.pddl)
 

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
   > mkdir pddl4j
   ```
   4. Go to the directory: 
   ```
   > cd pddl4j
   ```
   5. Download the binary: 
   ```
   > wget http://pddl4j.imag.fr/repository/pddl4j/binary/pddl4j-VERSION.jar
   ```
   6. Download the binary: 
   ```
   > wget http://pddl4j.imag.fr/repository/wiki/logistics.pddl
   ```
   7. Download the binary: 
   ```
   > wget http://pddl4j.imag.fr/repository/wiki/problem.pddl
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


time spent:     0,09 seconds parsing 
                  0,03 seconds encoding 
                  0,01 seconds searching
                  0,13 seconds total time

memory used:    0,02 MBytes for problem representation
                  0,01 MBytes for searching
                  0,03 MBytes total

```
***