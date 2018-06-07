The objective of this tutorial is to design a simple planner based on A* search. 

# Pre-requisite Installations

For this tutorial you need:
  * a [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
  * a text editor such as [Sublime](https://www.sublimetext.com) or [Atom](https://atom.io) or IDE such as [Eclipse](https://www.eclipse.org), [NetBean](https://netbeans.org) or [IntelliJ](https://www.jetbrains.com/idea/).

In the following, we will give the commands line so that the tutorial can be done independently of IDE.

# Create a simple Java project

First, open a terminal and create our development directory ASP (A* Planner)

```
> mkdir ASP
```

Then, create the sub-directories of your project
 
```
> cd ASP 
> mkdir -p src/fr/uga/pddl4j/tutorial/asp
> mkdir classes 
> mkdir lib
```

Finally, get the last binary of PDDL4J and save it in the ```lib``` directory
```
> wget http://pddl4j.imag.fr/repository/pddl4j/binaries/pddl4j-3.6.0.jar \\
       -O lib/pddl4j-3.6.0.jar
```

You are now ready to write your own A* planner.