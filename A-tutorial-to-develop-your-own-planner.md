The objective of this tutorial is to design a simple planner based on A* search. 

  1. [Create a simple Java project with PDDL4J](#step-1-create-a-simple-java-project-with-pddl4j)
  2. [Create the main class of our planner](#step-2-create-the-main-class-of-our-planner)
  3. [Get the planner arguments from the command line](#step-3-get-the-planner-arguments-from-the-command-line)
  4. [Create an instance of your planner](#step-4-create-an-instance-of-your-planner)
  5. [Parse and encode the PDDL domain and problem files](#step-5-parse-and-encode-the-pddl-domain-and-problem-files)
  6. [Searching for a solution plan](#step-6-searching-for-a-solution-plan)
  7. [Get and print the solution plan](#step-7-get-and-print-the-solution-plan)
  8. [Measure time and memory used](#step-8-measure-time-and-memory-used)
  9. [Write your own A* search strategy](https://github.com/pellierd/pddl4j/wiki/A-tutorial-to-develop-your-own-planner#step-9-write-your-own-a-search-strategy)

## Pre-requisite Installations

For this tutorial you need:
  * a [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
  * a text editor such as [Sublime](https://www.sublimetext.com) or [Atom](https://atom.io) or IDE such as [Eclipse](https://www.eclipse.org), [NetBean](https://netbeans.org) or [IntelliJ](https://www.jetbrains.com/idea/).

In the following, we will give the commands line so that the tutorial can be done independently of any IDE.

## Step 1. Create a simple Java project with PDDL4J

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
> wget http://pddl4j.imag.fr/repository/pddl4j/binaries/pddl4j-3.7.0.jar
> mv pddl4j-3.7.0.jar lib/pddl4j-3.7.0.jar
```

You are now ready to write your own A* planner.

## Step 2. Create the main class of our planner

Create and edit a file called ASP.java in the directory ```src/fr/uga/pddl4j/tutorial/asp```. The skeleton of this class is given bellow:

```java
package fr.uga.pddl4j.tutorial.asp;

import fr.uga.pddl4j.encoding.CodedProblem;
import fr.uga.pddl4j.planners.statespace.AbstractStateSpacePlanner;
import fr.uga.pddl4j.util.Plan;

import java.util.Properties;

/**
 * This class implements a simple forward planner based on A* algorithm.
 *
 * @author D. Pellier
 * @version 1.0 - 06.06.2018
 */
public final class ASP extends AbstractStateSpacePlanner {
	
  /*
   * The arguments of the planner.
   */
  private Properties arguments;
	
  /**
   * Creates a new ASP planner with the default parameters.
   * 
   * @param arguments the arguments of the planner.
   */
  public ASP(final Properties arguments) {
    super();
    this.arguments = arguments;
  }

  /**
   * Solves the planning problem and returns the first solution search found.
   *
   * @param problem the problem to be solved.
   * @return a solution search or null if it does not exist.
   */
  @Override
  public Plan search(final CodedProblem problem) {
    // To be completed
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
  * -h              print this message
  *
  * </pre>
  * </p>
  *
  * @param args the arguments of the command line.
  */
  public static void main(String[] args) {
    // To be completed
  }
}
```

The class ASP extends the abstract class [AbstractStateSpacePlanner](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/planners/statespace/AbstractStateSpacePlanner.html) that contains the basic methods of any planners based on state space search. Two methods must be implemented:
  1. The method ```search()``` is an abstract method the class  [AbstractStateSpacePlanner](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/planners/statespace/AbstractStateSpacePlanner.html). This method takes as parameter an instance of the class [CodedProblem](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/encoding/CodedProblem.html) class which contains all the information related to the problem to solve and returns a solution [Plan](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/util/Plan.html) if it exists or ```null``` otherwise.
  2. The method ```main()``` is the main method of the planner. The method takes as parameter an array of strings that contains the command line arguments. 

Before writing the search algorithm let's first look at how to get the arguments from the command line. 

## Step 3. Get the planner arguments from the command line

Our planner takes as inputs at least a domain file that contains the description of the planning operators and a problem file that define the initial state and the goal to reach. Both files domain and problem rely on PDDL (Planning Domain Description Language). For those who are not familiar with PDDL, first have a look to the tutorial [Getting started with PDDL](https://github.com/pellierd/pddl4j/wiki/A-tutorial-to-start-with-PDDL). The domain file is specified with the option ```-o``` and the problem with the option ```-f```. 

Three optional inputs are also available:
  1. ```-w``` to specify the weight of the heuristic used in the search procedure (preset to 1.0).
  2. ```-t``` to specify the maximum  CPU-time in seconds (preset to 300s) allocated to the search.
  3. ```-h``` to display the planner usage. 

The code of the method ```printUsage()```below prints the options of the planner.

```java
/**
 * Print the usage of the ASP planner.
 */
private static void printUsage() {
  final StringBuilder strb = new StringBuilder();
  strb.append("\nusage of PDDL4J:\n")
    .append("OPTIONS   DESCRIPTIONS\n")
    .append("-o <str>    operator file name\n")
    .append("-f <str>    fact file name\n")
    .append("-w <num>    the weight used in the a star seach (preset: 1.0)\n")
    .append("-t <num>    specifies the maximum CPU-time in seconds (preset: 300)\n")
    .append("-h          print this message\n\n");
  Planner.getLogger().trace(strb.toString());
}
```

> **Note.** Every planner can get a logger instance. This logger is based on [Log4j](https://logging.apache.org/log4j/) library developed by Apache and specialized in logging. A great benefit of Log4j is that different levels of logging can be set for your planner. The levels are hierarchical and are as follows: TRACE, DEBUG, INFO, WARN, ERROR, and FATAL. Have a look to the web site of [Log4j](https://logging.apache.org/log4j/) for more details.

The code below parses the command line and return the planner's arguments in a Properties object or null is an invalid argument is encountered. To use it, add the method in your class ASP.
```java
import fr.uga.pddl4j.planners.Planner;
import fr.uga.pddl4j.planners.statespace.StateSpacePlanner;

import java.io.File;
import java.util.Properties;
```

```java
/**
 * Parse the command line and return the planner's arguments.
 * 
 * @param args the command line.
 * @return the planner arguments or null if an invalid argument is encountered.
 */
private static Properties parseCommandLine(String[] args) {
  
  // Get the default arguments from the super class 
  final Properties arguments = StateSpacePlanner.getDefaultArguments();
  
  // Parse the command line and update the default argument value 
  for (int i = 0; i < args.length; i += 2) {
    if ("-o".equalsIgnoreCase(args[i]) && ((i + 1) < args.length)) {
      if (!new File(args[i + 1]).exists()) return null;
      arguments.put(Planner.DOMAIN, new File(args[i + 1]));
    } else if ("-f".equalsIgnoreCase(args[i]) && ((i + 1) < args.length)) {
      if (!new File(args[i + 1]).exists()) return null;
      arguments.put(Planner.PROBLEM, new File(args[i + 1]));
    } else if ("-t".equalsIgnoreCase(args[i]) && ((i + 1) < args.length)) {
      final int timeout = Integer.parseInt(args[i + 1]) * 1000;
      if (timeout < 0) return null;
      arguments.put(Planner.TIMEOUT, timeout);
    } else if ("-w".equalsIgnoreCase(args[i]) && ((i + 1) < args.length)) {
      final double weight = Double.parseDouble(args[i + 1]);
      if (weight < 0) return null;
      arguments.put(StateSpacePlanner.WEIGHT, weight);
    } else {
      return null;
    }
  }
  // Return null if the domain or the problem was not specified 
  return (arguments.get(Planner.DOMAIN) == null 
      || arguments.get(Planner.PROBLEM) == null) ? null : arguments;
}
```

Now, you just have to call the methods in the main method of your class ASP. If an error occurs when parsing arguments the method ```printUsage()``` is called and the planner exits.
```java
  final Properties arguments = ASP.parseCommandLine(args);
  if (arguments == null) {
    ASP.printUsage();
    System.exit(0);
  }
```

## Step 4. Create an instance of your planner
 
All the arguments of your planner are correctly parsed and stored in a Properties object. Thus, we can create an instance of the planner with the parsed arguments. To do it add the following code in method ```main()``` of the class ASP:

```java
final ASP planner = new ASP(arguments);
```

The java instructions create a new instance of ASP and set the planner parameters: The search timeout, the heuristic to used to guide the search and the heuristic weight. In our case, we chose to use the classical relaxation heuristic of the FastForward planner. 

> **Note.** 
>  * A heuristic is a function that estimates the remaining distance to the goal. In order to find this estimation an heuristic function tries to solve a relaxed problem.
>  * To know the exhaustive list of the heuristics available in the library, let's have a look to the [ Heuristics](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/heuristics/relaxation/Heuristic.html). This interface defines the methods accessible from all heuristics developed in PDDL4J. 

## Step 5. Parse and encode the PDDL domain and problem files

All preprocessing tasks that must be performed to find a solution plan are accessible via the [ProblemFactory](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/planners/ProblemFactory.html) object. A instance of this class can be obtained with the following java instruction:
```java
import fr.uga.pddl4j.planners.ProblemFactory;
```

```java
final ProblemFactory factory = ProblemFactory.getInstance();
```

This class allows you to :
  1. Parse the PDDL domain ans the problem files to check the syntax
  2. Instantiate and encode the planning problem defines in this two file in a compact manner for the search.

### Step 5.1 Parse the PDDL domain and the problem files

The parsing is done by adding the code below to your method ```main()```:
```java
import fr.uga.pddl4j.parser.ErrorManager;

import java.io.IOException;
```

```java
File domain = (File) arguments.get(Planner.DOMAIN);
File problem = (File) arguments.get(Planner.PROBLEM);
ErrorManager errorManager = null;
try {
  errorManager = factory.parse(domain, problem);
} catch (IOException e) {
  Planner.getLogger().trace("\nunexpected error when parsing the PDDL planning problem description.");
  System.exit(0);
}
```

Both files (domain and problem) are passed in parameters of the ```parse()```. 

> **Warning.** This method can throw an IOException produced by failed or interrupted I/O operations. 

The PDDL parser in PDDL4J implements PDDL 3.1. It ensures the lexical, syntaxical and semantical analysis of the domain and problem files.

The PDDL4J parser is based on [JavaCC](https://javacc.org), "the Java Compiler Compiler", which is a parser and lexical analyzer generator. It takes as input file a description of the PDDL language, i.e., its lexical and grammar specifications (the BNF), and generates the Java parser. JavaCC is particularly adapted to PDDL4J because it allows new PDDL language extensions and the different versions of PDDL to be easily managed without any hand-coding. Moreover, JavaCC has good error reporting, which is very useful for domain debugging. 

The semantic layer of the parser proceeds to verifications. Some of them just raise warnings:
  * a constant, a quantified parameter, a predicate, a function or a type declared and never used in the domain and problem files,
  * a declared parameter never used in the operator,
  *  the domain name used in the domain file does not match with the domain name defined in the problem file, etc.

The parser also detects different errors:
  * a type, a predicate, a constant or a function used but not declared,
  * an inconsistent type hierarchy, 
  * a quantified parameter without type etc.

You are certainly experts in PDDL, but not necessarily all users of your planner. Therefore, it can be interesting to display the errors and the warnings detected by the parser. To do this you have to use the class [ErrorManager](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/parser/ErrorManager.html). An instance of this class is returned by the method ```parse()```given above.

Simply add the following code to your ```main()``` method:

```java
if (!errorManager.isEmpty()) {
  errorManager.printAll();
  System.exit(0);
} else {
  Planner.getLogger().trace("\nparsing domain file done successfully");
  Planner.getLogger().trace("\nparsing problem file done successfully\n");
}
```

If the error manager reports errors then print them all and exit, otherwise display that parsing went well.

To check that everything works well I propose you to compile and run your planner on the logistics example of the [Getting started with PDDL](https://github.com/pellierd/pddl4j/wiki/A-tutorial-to-start-with-PDDL) tutorial. So first, get the logistics domain file and problem file and put them both at the root directory of your planner project.

```
> wget http://pddl4j.imag.fr/repository/wiki/logistics.pddl
> wget http://pddl4j.imag.fr/repository/wiki/problem.pddl
```
Then, compile the code source of your planner:
```
> javac -d classes -cp classes:lib/pddl4j-3.7.0.jar src/fr/uga/pddl4j/tutorial/asp/*.java
```
Finally, run your planner:
```
> java -cp classes:lib/pddl4j-3.7.0.jar fr.uga.pddl4j.tutorial.asp.ASP -o logistics.pddl -f problem.pddl
```

> **TO DO.** To take the parser in hand, you can voluntarily add errors in the domain and/or the problem description to seen the errors reported. 

### Step 5.2 Instantiate and encode the planning problem

Most planners instantiate and encode planning problem in a compact representation before searching of a solution plan. The instantiation process consists in transforming the operators of the planning domain into ground actions. Given an operator, for example [drive-truck](https://github.com/pellierd/pddl4j/wiki/A-simple-running-example#drive-truck-operator) of the logistics domain, the instantiation consists in replacing all the typed parameters (quantified or not) of this operator by all the corresponding typed constants declared in the planning problem. This process relies on some possible simplifications reducing the number of generated actions and consequently the planner's search space.

> **Note.** Some planners use the instantiation in order to encode planning problems into different formalisms such as [SAT](https://en.wikipedia.org/wiki/Boolean_satisfiability_problem) or [CPS](https://en.wikipedia.org/wiki/Constraint_satisfaction_problem). Other planners use the instantiation to efficiently compute heuristics.

The encoding process consists in encoding instantiated operator or more simply actions in a compact bit set representation to speedup the search and be less greedy in memory.

> **Note.** To get technical details about both processes, refer to:
>  * D. Pellier and H. Fiorino. [PDDL4J: a planning domain description library for java](https://www.tandfonline.com/doi/abs/10.1080/0952813X.2017.1409278?journalCode=teta). Journal
Journal of Experimental & Theoretical Artificial Intelligence, volume 30, issue 1, pages 143-176, 2018.

Both processes are implemented in PDDL4J. To get a compact and instantiate representation of a planning problem, you just have to add the following Java instruction in your ```main()``` method: 

```java
final CodedProblem pb = factory.encode();
```  

The class [CodedProblem](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/encoding/CodedProblem.html) contains all the information related to the problem to solve. For instance, you can print the number of actions and relevant fluents instantiated by adding the code below:

```java
Planner.getLogger().trace("\nencoding problem done successfully (" 
        		    + pb.getOperators().size() + " ops, "
        		    + pb.getRelevantFacts().size() + " facts)\n");
```
We're almost there. We will now be able to focus on the ```search()``` procedure. But before we have to check that the planning problem instantiated and simplified is always solvable. This can be tested by adding the following instruction:

```java
if (!pb.isSolvable()) {
  Planner.getLogger().trace(String.format("goal can be simplified to FALSE." 
                                            +  "no search will solve it%n%n"));
  System.exit(0);
}
```
The method ```isSovable()``` does a time-polynomial test asserting whether a solution is possible after the encoding step.

> **TO DO** 
>  * To verify that you have reached this milestone, compile and re-run your planner on the logistics domain. 
>  * Remove the truck object from the PDDL problem file. What happen ? 
>  * To display internal information on the preprocessing done by the method ```encode()```, use the method ```setTraceLevel()```of the class [ProblemFactory](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/planners/ProblemFactory.html). 

## Step 6. Searching for a solution plan

You finally think we're here. How write my search procedure ? Two possibilities or the search procedure you want to use already exists in PDDL4J. In this case, it's extremely simple just call the right procedure in the ```search()```method. Otherwise, you have to write your own procedure. Let us first consider the first case. The second will consider in last part of this tutorial.

All the search strategies for state space planning already implemented in PDDL4J are available in the package [fr.uga.pddl4j.planners.statespace.search.strategy](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/parser/ErrorManager.html). In our case, we would like to use the [AStar](http://pddl4j.imag.fr/repository/pddl4j/api/current/fr/uga/pddl4j/planners/statespace/search/strategy/AStar.html) search strategies. Thus, your ```search()``` must look like as follow:
```java
import fr.uga.pddl4j.heuristics.relaxation.Heuristic;
import fr.uga.pddl4j.planners.statespace.search.strategy.AStar;
import fr.uga.pddl4j.planners.statespace.search.strategy.StateSpaceStrategy;
```

```java
/**
 * Solves the planning problem and returns the first solution search found.
 *
 * @param problem the problem to be solved.
 * @return a solution search or null if it does not exist.
 */
@Override
public Plan search(final CodedProblem problem) {
  int timeout = (int) this.arguments.get(Planner.TIMEOUT);
  double weight = (double) arguments.get(StateSpacePlanner.WEIGHT);         
  StateSpaceStrategy astar = new AStar(timeout, Heuristic.Type.FAST_FORWARD, weight);
  return astar.searchPlan(problem);
}
```
First, we create an instance of the search strategy for the problem to solve and then, we try to find a plan for this problem. If you need to get the solution node find by the search strategy you can also write:
```java
import fr.uga.pddl4j.heuristics.relaxation.Heuristic;
import fr.uga.pddl4j.planners.statespace.search.strategy.AStar;
import fr.uga.pddl4j.planners.statespace.search.strategy.Node;
import fr.uga.pddl4j.planners.statespace.search.strategy.StateSpaceStrategy;
```

```java
/**
 * Solves the planning problem and returns the first solution search found.
 *
 * @param problem the problem to be solved.
 * @return a solution search or null if it does not exist.
 */
@Override
public Plan search(final CodedProblem problem) {
  int timeout = (int) this.arguments.get(Planner.TIMEOUT);
  double weight = (double) arguments.get(StateSpacePlanner.WEIGHT);         
  StateSpaceStrategy astar = new AStar(timeout, Heuristic.Type.FAST_FORWARD, weight);
  Node goalNode = astar.searchSolutionNode(problem);
  Planner.getLogger().trace(problem.toString(goalNode));
  return astar.extractPlan(goalNode, problem);
}
```

## Step 7. Get and print the solution plan

To get and print the solution plan found or the absence of a solution plan you can add the following instruction in the method ```main()```of your planner. 

```java
final Plan plan = planner.search(pb);
if (plan != null) {
  // Print plan information
  Planner.getLogger().trace(String.format("%nfound plan as follows:%n%n" + pb.toString(plan)));
  Planner.getLogger().trace(String.format("%nplan total cost: %4.2f%n%n", plan.cost()));
} else {
  Planner.getLogger().trace(String.format(String.format("%nno plan found%n%n")));
}
```

> **TO DO** 
>  * To verify that you have reached this milestone, compile and re-run your planner on the logistics domain. Your AStar is now ready to use.

## Step 8. Measure time and memory used

Measure time and memory used could be very useful to compare different planners and search strategies. All planners  of PDDL4J have an object [Statistics](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/planners/Statistics.html) that allows you to store or get information about the execution. If you use a planner already available in PDDL4J, nothing has to be done. You have just to get of instance of the [Statistics](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/planners/Statistics.html) object and print the information you want. For instance, you can add this code at the end of the method ```main()``` of your planner: 
```java
import fr.uga.pddl4j.planners.Statistics;
```

```java
// Get the runtime information from the planner
Statistics info = planner.getStatistics();
    	
// Print time information
long time = info.getTimeToParse() +  info.getTimeToEncode() + info.getTimeToSearch();
Planner.getLogger().trace(String.format("%ntime spent:   %8.2f seconds parsing %n", info.getTimeToParse()/1000.0));
Planner.getLogger().trace(String.format("              %8.2f seconds encoding %n", info.getTimeToEncode()/1000.0));
Planner.getLogger().trace(String.format("              %8.2f seconds searching%n", info.getTimeToSearch()/1000.0));
Planner.getLogger().trace(String.format("              %8.2f seconds total time%n", time/1000.0));
    	
// Print memory usage information
long memory = info.getMemoryUsedForProblemRepresentation() + info.getMemoryUsedToSearch();
Planner.getLogger().trace(String.format("%nmemory used:  %8.2f MBytes for problem representation%n", info.getMemoryUsedForProblemRepresentation()/(1024.0*1024.0)));
Planner.getLogger().trace(String.format("              %8.2f MBytes for searching%n", info.getMemoryUsedToSearch()/(1024.0*1024.0)));
Planner.getLogger().trace(String.format("              %8.2f MBytes total%n%n%n", memory/(1024.0*1024.0)));
```

But in our case, we have to fill in this information, because we develop our own planner. Consider the code to measure the time spent searching a plan for problem and store the information, you will write:

```java
long begin = System.currentTimeMillis();
final Plan plan = planner.search(pb);
planner.getStatistics().setTimeToSearch(System.currentTimeMillis() - begin);
```

Now, if you want to measure the memory used by a [CodedProblem](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/encoding/CodedProblem.html): 
```java
import fr.uga.pddl4j.util.MemoryAgent;
```

```java
planner.getStatistics().setMemoryUsedForProblemRepresentation(MemoryAgent.getDeepSizeOf(pb));
```

The class [MemoryAgent](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/util/MemoryAgent.html) computes an approximation of the size of any java object. To use it you have to set of new argument ```-javaagent``` to your JVM at runtime.  The command line to run you planner is now:

```
> java -javaagent:lib/pddl4j-3.7.0.jar -cp classes:lib/pddl4j-3.7.0.jar fr.uga.pddl4j.tutorial.asp.ASP -o logistics.pddl -f problem.pddl
```

> **TO DO** 
>  Modify the method ```main()```of your planner to store the following runtime information:
>    1. the parsing time 
>    2. the encoding time
>    3. the searching time
>    4. the memory used to store the coded problem
>    5. the memory used to store the search space

## Step 9. Write your own A* search strategy

Before writing your own A* search strategy, you need to create a class Node. This class represents a node of search tree  developed by A*.

### Step 9.1 Writing your own class Node

For state space planning a Node is a data structure with 5 components:
  1. A state, i.e., the state in the state space to which the node corresponds;
  2. A parent node, i.e., the node in the search tree that generated this node;
  3. An action, i.e., the action that was applied to the parent node to produce this node;
  4. A cost, i.e., the cost of the path from the initial state to the node, as indicated by the parent pointer; and
  5. A heuristics value, i.e., a estimation of the cost from this node to a solution one.

The easiest way to write your own node class is to inherit the [BitState](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/util/BitState.html) class that models a state in a compact way. The skeleton of the class Node is given below:

```java

package fr.uga.pddl4j.tutorial.asp;

import fr.uga.pddl4j.util.BitState;

/**
 * This class implements a node of the tree search.
 *
 * @author D. Pellier
 * @version 1.0 - 06.06.2018
 */
public final class Node extends BitState {

  /**
   * Creates a new node from a specified state.
   *
   * @param state the state.
   */
  public Node(BitState state) {
    super(state);
  }

  /**
   * Creates a new node with a specified state, parent node, operator, cost and
   * heuristic value.
   *
   * @param state     the logical state of the node.
   * @param parent    the parent node of the node.
   * @param operator  the operator applied to reached the node from its parent.
   * @param cost      the cost to reach the node from the root node.
   * @param heuristic the estimated distance to reach the goal from the node.
   */
  public Node(BitState state, Node parent, int operator, int cost, int heuristic) {
    super(state);
    this.parent = parent;
    this.operator = operator;
    this.cost = cost;
    this.heuristic = heuristic;
  }

  // To complete

}
```

> **TO DO**
>  - Create a file ```Node.java``` in the repertory src/fr/uga/pddl4j/tutorial/asp/. 
>  - Copy and paste the skeleton of the class Node above and complete the class.

> **Note.** For those who want to go faster, you can download the complete Node class [here](http://pddl4j.imag.fr/repository/wiki/Node.java).

### Step 9.2 Writing your own A* search 

[A*](https://en.wikipedia.org/wiki/A*_search_algorithm) is an informed search algorithm, or a best-first search, meaning that it solves problems by searching among all possible paths to the solution (goal) for the one that incurs the smallest cost (least distance traveled, shortest time, etc.), and among these paths it first considers the ones that appear to lead most quickly to the solution. It is formulated in terms of weighted graphs: starting from a specific node of a graph, it constructs a tree of paths starting from that node, expanding paths one step at a time, until one of its paths ends at the predetermined goal node (see the [pseudocode A*](https://en.wikipedia.org/wiki/A*_search_algorithm#Pseudocode) for more details).

At each iteration of its main loop, A* needs to determine which of its partial paths to expand into one or more longer paths. It does so based on an estimate of the cost (total weight) still to go to the goal node. Specifically, A* selects the path that minimizes _f(n)=g(n)+h(n)_ where :
  * _n_ is the last node on the path, 
  * _g(n)_ is the cost of the path from the start node to _n_, and 
  * _h(n)_ is a heuristic that estimates the cost of the cheapest path from _n_ to the goal. 

For the algorithm to find the actual shortest path, the heuristic function must be admissible, meaning that it never overestimates the actual cost to get to the nearest goal node. 

Typical implementations of A* use a priority queue to perform the repeated selection of minimum (estimated) cost nodes to expand. This priority queue is known as the open set or fringe. At each step of the algorithm, the node with the lowest _f(x)_ value is removed from the queue, the _f_ and _g_ values of its neighbors are updated accordingly, and these neighbors are added to the queue. The algorithm continues until a goal node has a lower f value than any node in the queue (or until the queue is empty). The _f_ value of the goal is then the length of the shortest path, since _h_ at the goal is zero in an admissible heuristic. After this algorithm is run, the ending node will point to its predecessor, and so on, until some node's predecessor is the start node (see the ```extract``` procedure below). 

Consider the implementation of A* now with PDDL4J and the new ```search()```procedure:
```java
import fr.uga.pddl4j.encoding.CodedProblem;
import fr.uga.pddl4j.heuristics.relaxation.Heuristic;
import fr.uga.pddl4j.heuristics.relaxation.HeuristicToolKit;
import fr.uga.pddl4j.parser.ErrorManager;
import fr.uga.pddl4j.planners.Planner;
import fr.uga.pddl4j.planners.ProblemFactory;
import fr.uga.pddl4j.planners.Statistics;
import fr.uga.pddl4j.planners.statespace.AbstractStateSpacePlanner;
import fr.uga.pddl4j.planners.statespace.StateSpacePlanner;
import fr.uga.pddl4j.util.BitOp;
import fr.uga.pddl4j.util.BitState;
import fr.uga.pddl4j.util.CondBitExp;
import fr.uga.pddl4j.util.MemoryAgent;
import fr.uga.pddl4j.util.Plan;

import java.io.File;
import java.io.IOException;
import java.util.Comparator;
import java.util.HashSet;
import java.util.List;
import java.util.PriorityQueue;
import java.util.Properties;
import java.util.Set;
```

```java
/**
 * Solves the planning problem and returns the first solution search found.
 *
 * @param problem the problem to be solved.
 * @return a solution search or null if it does not exist.
 */
@Override
public Plan search(final CodedProblem problem) {
  
  // First we create an instance of the heuristic to use to guide the search
  final Heuristic heuristic = HeuristicToolKit.createHeuristic(Heuristic.Type.FAST_FORWARD, problem);
  
  // We get the initial state from the planning problem
  final BitState init = new BitState(problem.getInit());
        
  // We initialize the closed list of nodes (store the nodes explored)
  final Set<Node> close = new HashSet<>();
        
  // We initialize the opened list to store the pending node according to function f
  final double weight = (double) arguments.get(StateSpacePlanner.WEIGHT);
  final PriorityQueue<Node> open = new PriorityQueue<>(100, new Comparator<Node>() {
    public int compare(Node n1, Node n2) {
      double f1 =  weight * n1.getHeuristic() + n1.getCost();
      double f2 = weight * n2.getHeuristic() + n2.getCost();
      return Double.compare(f1, f2);
    }
  });
        
  // We create the root node of the tree search
  final Node root = new Node(init, null, -1, 0, heuristic.estimate(init, problem.getGoal()));
   
  // We adds the root to the list of pending nodes
  open.add(root);
  Plan plan = null;

   final int timeout = ((int) this.arguments.get(Planner.TIMEOUT)) * 1000;
  long time = 0;
        
  // We start the search
  while (!open.isEmpty() && plan == null && time < timeout) {
     
    // We pop the first node in the pending list open
    final Node current = open.poll();
    close.add(current);
            
    // If the goal is satisfy in the current node then extract the search and return it
    if (current.satisfy(problem.getGoal())) {
      return this.extractPlan(current, problem);
    } 
            
    // Else we try to apply the operators of the problem to the current node
    else {    
      for (int i = 0; i < problem.getOperators().size(); i++) {
        // We get the its operator of the problem
        BitOp a = problem.getOperators().get(i);
        // If the operator is applicable in the current node
        if (a.isApplicable(current)) {
          Node next = new Node(current);
          // We apply the effect of the operator
          final List<CondBitExp> effects = a.getCondEffects();
          for (CondBitExp ce : effects) {
            if (current.satisfy(ce.getCondition())) {
              next.apply(ce.getEffects());
            }
          }
          // We set the new child node information
          final int g = current.getCost() + 1;
          if (!close.contains(next)) {
            next.setCost(g);
            next.setParent(current);
            next.setOperator(i);
            next.setHeuristic(heuristic.estimate(next, problem.getGoal()));
            open.add(next);
          }
        }
      }
    }
  }

  // We compute the memory by the search
  this.getStatistics().setMemoryUsedToSearch(MemoryAgent.sizeOf(open) + MemoryAgent.sizeOf(close));
   
  // Finally, we return the search computed or null if no search was found
  return plan;   
}
```

Finally, we find below the method ```extractPlan()```:
```java
import fr.uga.pddl4j.util.SequentialPlan;
```

```java
/**
  * Extracts a search from a specified node.
  *
  * @param node the node.
  * @param problem the problem.
  * @return the search extracted from the specified node.
  */
private Plan extractPlan(final Node node, final CodedProblem problem) {
  Node n = node;
  final Plan plan = new SequentialPlan();
  while (n.getOperator() != -1) {
    final BitOp op = problem.getOperators().get(n.getOperator());
    plan.add(0, op);
    n = n.getParent();
  }
  return plan;
}
```

The final ASP planner code is available [here](http://pddl4j.imag.fr/repository/wiki/ASP.java).