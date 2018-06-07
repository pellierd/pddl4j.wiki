The objective of this tutorial is to design a simple planner based on A* search. 

## Pre-requisite Installations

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

## Creates the main class of our planner

Create and edit a file called ASP.java in the directory ```src/fr/uga/pddl4j/tutorial/asp```. The skeleton of this class is given bellow:

```java
package fr.uga.pddl4j.tutorial.asp;

import fr.uga.pddl4j.encoding.CodedProblem;
import fr.uga.pddl4j.planners.statespace.AbstractStateSpacePlanner;
import fr.uga.pddl4j.util.Plan;

/**
 * This class implements a simple forward planner based on A* algorithm.
 *
 * @author D. Pellier
 * @version 1.0 - 06.06.2018
 */
public final class ASP extends AbstractStateSpacePlanner {
	
    /**
     * Creates a new HSP planner with the default parameters.
     */
    public ASP() {
        super();
    }

    /**
     * Solves the planning problem and returns the first solution search found.
     *
     * @param problem the problem to be solved.
     * @return a solution search or null if it does not exist.
     */
    @Override
    public Plan search(final CodedProblem problem) {
       // TO DO
       return null;
    }

   /**
    * The main method of the <code>ASP</code> example. The command line syntax is as 
    * follow:
    * <p>
    * <pre>
    * usage of ASP:
    *
    * OPTIONS   DESCRIPTIONS
    *
    * -o <i>str</i>   operator file name
    * -f <i>str</i>   fact file name
    * -w <i>num</i>   the weight used in the a star search (preset: 1)
    * -t <i>num</i>   specifies the maximum CPU-time in seconds (preset: 300)
    * -i <i>num</i>   run-time information level (preset: 1)
    *      0      nothing
    *      1      info on action number, search and search
    *      2      1 + info on problem constants, types and predicates
    *      3      1 + 2 + loaded operators, initial and goal state
    *      4      1 + predicates and their inertia status
    *      5      1 + 4 + goal state and operators with unary inertia encoded
    *      6      1 + actions, initial and goal state after expansion of variables
    *      7      1 + final domain representation
    * -h          print this message
    *
    * </pre>
    * </p>
    *
    * @param args the arguments of the command line.
    */
    public static void main(String[] args) {
        // TO DO
    }
}
```

The class ASP extends the abstract class [AbstractStateSpacePlanner](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/planners/statespace/AbstractStateSpacePlanner.html) that contains the basic methods of any planners based on state space search. The only method left to implement is the method ```search()``` that takes as parameter an instance of the class [CodedProblem](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/encoding/CodedProblem.html) class which contains all the information related to the problem to solve and returns a solution plan if it exists or ```null``` otherwise.

Before writing the search algorithm let's first look at how to get the arguments from the command line. 


## Get the planner arguments from the command line

```java
/**
 * Parse the command line and return the planner's arguments.
 * 
 * @param args the command line.
 * @return the planner arguments or null if an invalid argument is encountered.
 */
private static Properties parseCommandLine(String[] args) {
  
  // Get the default arguments from the super class 
  final Properties arguments = AbstractStateSpacePlanner.getDefaultArguments();
  
  // Parse the command line and update the default argument value 
  for (int i = 0; i < args.length; i += 2) {
    if ("-o".equalsIgnoreCase(args[i]) && ((i + 1) < args.length)) {
      if (!new File(args[i + 1]).exists()) {
        Planner.getLogger().trace("operators file does not exist: " + args[i + 1] + "\n");
	return null;
      }
      arguments.put(Planner.DOMAIN, new File(args[i + 1]));
    } else if ("-f".equalsIgnoreCase(args[i]) && ((i + 1) < args.length)) {
      if (!new File(args[i + 1]).exists()) {
	 Planner.getLogger().trace("facts file does not exist: " + args[i + 1] + "\n");
	 return null;
      }
      arguments.put(Planner.PROBLEM, new File(args[i + 1]));
    } else if ("-t".equalsIgnoreCase(args[i]) && ((i + 1) < args.length)) {
      final int timeout = Integer.parseInt(args[i + 1]) * 1000;
      if (timeout < 0) {
	Planner.getLogger().trace("timeout must be > 0 seconds \n");
	return null;
      }
      arguments.put(Planner.TIMEOUT, timeout);
    } else if ("-w".equalsIgnoreCase(args[i]) && ((i + 1) < args.length)) {
      final double weight = Double.parseDouble(args[i + 1]);
      if (weight < 0) {
        Planner.getLogger().trace("heuristic weight must be >= 0.0 \n");
	return null;
      }
      arguments.put(StateSpacePlanner.WEIGHT, weight);
    } else if ("-i".equalsIgnoreCase(args[i]) && ((i + 1) < args.length)) {
      final int tracelevel = Integer.parseInt(args[i + 1]);
      if (tracelevel < 0) {
	Planner.getLogger().trace("trace level must be in [0;7] \n");
	return null;
      }
      arguments.put(Planner.TRACE_LEVEL, tracelevel);
    } else if ("-h".equalsIgnoreCase(args[i])) {
      return null;
    } else {
      Planner.getLogger().trace("\nUnknown argument for \"" + args[i] + "\" or missing value\n");
      return null;
    }
  }
  if (arguments.get(Planner.DOMAIN) == null || arguments.get(Planner.PROBLEM) == null) {
    Planner.getLogger().trace("\nMissing domain or problem\n");
    return null;
  }
  return arguments;
}