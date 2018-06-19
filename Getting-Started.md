It is possible to use the PDDL4J library in three different ways depending on its needs:
* [In user mode](https://github.com/pellierd/pddl4j/wiki/Getting-Started#pddl4j-in-user-mode): The user retrieves the library and compiles it via Gradle. He can then use the library to solve planning problems.
* [In library mode](https://github.com/pellierd/pddl4j/wiki/Getting-Started#pddl4j-in-library-mode): The user integrates in his own tools the PDDL4J library allowing him to add planning functions to its software.
* [In Saas mode](https://github.com/pellierd/pddl4j/wiki/Getting-Started#application-&-service) (Work in progress).
* In developer mode: The user wants to contribute to the PDDL4J project to add new features (see the [Contribute](https://github.com/pellierd/pddl4j/wiki/Contribute) dedicated page).


## PDDL4J in user mode  

### Get PDDL4J
Checkout the source from git repository:

    $ git clone https://github.com/pellierd/pddl4j.git
    $ cd pddl4j

### Build PDDL4J
Build PDDL4J according to your need:
* `$ ./gradlew jar`: Generate PDDL4J jar file. 
* `$ ./gradlew javadoc`: Generate PDDL4J javadoc.
* `$ ./gradlew build [options]`: Build PDDL4J.
  * `-PnoCheckStyle`: skip checkstyle.
  * `-Pfindbug`: include findbugs report.
  * `-PnoTest`: skip tests.

The different build stages are the following:
1. Compile Javacc (used to generate the parser)
2. Compile Java
3. Generate jar file
4. Checkstyle Main (automate the process of checking Java main code), report in _build/reports/checkstyle/main.xml_
5. Checkstyle Test (automate the process of checking Java test code), report in _build/reports/checkstyle/test.xml_
6. Findbug Main (use static analysis to look for bugs in Java main code), report in _build/reports/findbugs/main.xml_
7. Findbug Test (use static analysis to look for bugs in Java test code), report in _build/reports/findbugs/test.xml_
8. Test (use JUnit testing framework to test PDDL4J functions), report in _build/test-results/test_

### Use PDDL4J

Planners are available in the "planners" package of the distribution. For instance, this archive contains a simple planner based on A* search strategy called HSP. To launch this planner use the following command line:

> java -javaagent:build/libs/pddl4j-3.6.0.jar -server -Xms2048m -Xmx2048m fr.uga.pddl4j.planners.statespace.StateSpacePlannerFactory -o pddl/blocksworld/domain.pddl -f pddl/blocksworld/p15.pddl

> java -jar build/libs/pddl4j-3.6.0.jar -o pddl/blocksworld/domain.pddl -f pddl/blocksworld/p15.pddl

Or use the gradle run command:
> gradle run -PArgs=-o,pddl/blocksworld/domain.pddl,-f,pddl/blocksworld/p15.pddl

Note: A set of planning problems is available in the web site of the international planning competition: [IPC](http://ipc.icaps-conference.org).

### Clean PDDL4J
Clean the workspace with:

    $ ./gradlew clean

This command remove _build_ folder, _out_ folder and the generated parser in the source code.

### PDD4J GUI

For people who do not want to use the command lines, it is possible to use PDDL4GUI which is a graphical interface of PDDL4J available at the address: [PDDL4GUI](https://github.com/ehermellin/pddl4gui).

## PDDL4J in library mode 

### Add the library
The library is not available from maven repository. In order to include PDDL4J dependency to your project use the [JitPack](https://jitpack.io/) package repository for Git.

With **Gradle**:

First add JitPack to your repositories

    repositories {
        maven { url "https://jitpack.io" }
    }

And add pddl4j to your dependencies

    dependencies {
        compile("com.github.pellierd:pddl4j:v3.6.0")
    }

With **Maven**:

First add JitPack to your repositories

    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

Also JitPack and PDDL4J dependencies 

    <!--  JitPack dependency -->
    <dependency>
       <groupId>com.github.jitpack</groupId>
       <artifactId>maven-simple</artifactId>
       <version>1.1</version>
    </dependency>

    <!-- PDDL4J dependency -->
    <dependency>
       <groupId>com.github.pellierd</groupId>
       <artifactId>pddl4j</artifactId>
       <version>v3.6.0</version>
    </dependency>

You can also add the PDDL4J jar to your project via the classpath or via your IDE.

### How to use the parser

In order to parse and encode the PDDL domain and problem files, all preprocessing tasks that must be performed to find a solution plan are accessible via the [ProblemFactory](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/planners/ProblemFactory.html) object. A instance of this class can be obtained with the following java instruction:

```java
final ProblemFactory factory = ProblemFactory.getInstance();
```

This class allows you to :
  1. Parse the PDDL domain and the problem files to check the syntax
  2. Instantiate and encode the planning problem in a compact manner for the search.

The parsing is done by using the code below:

```java
ErrorManager errorManager = null;
try {
  errorManager = factory.parse(domain, problem);
} catch (IOException e) {
  System.out.println("Unexpected error when parsing the PDDL planning problem description.");
  System.exit(0);
}
```

In the previous example, both domain and problem are files passed in parameters of the ```parse()``` method. But, the ```parse()``` method also accept:
* ```parse(File domain, File problem)``` where *domain* and *problem* are files containing the domain and the problem.
* ```parse(String domainPath, String problemPath)``` where *domainPath* and *problemPath* are path to the corresponding files.
* ```parse(String domain, String problem)``` where *domain* and *problem* are String containing the domain and the problem.
* ```parse(File domainAndProblem)``` where *domainAndProblem* is a file containing both the domain and the problem.
* ```parse(String domainAndProblemPath)``` where *domainAndProblem* is the path to the corresponding file.
* ```parse(String domainAndProblem)``` where *domainAndProblem* is a String containing both the domain and the problem.
* ```parse(InputStream domain, InputStream problem)``` where *domain* and *problem* are InputStream for the domain and the problem.
* ```parse(InputStream domainAndProblem)``` where *domainAndProblem* is an InputStream for the domain and the problem.

> **Warning.** This method can throw an IOException produced by failed or interrupted I/O operations. 

The PDDL parser in PDDL4J implements PDDL 3.1. It ensures the lexical, syntaxical and semantical analysis of the domain and problem files. So, it can be interesting to display the errors and the warnings detected by the parser. To do this you have to use the class [ErrorManager](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/parser/ErrorManager.html) (an instance of this class is returned by the method ```parse()``` given above) and simply add the following code:

```java
if (!errorManager.isEmpty()) {
  errorManager.printAll();
  System.exit(0);
} else {
  System.out.println("Parsing domain file and problem file done successfully");
}
```

If the error manager reports errors then print them all and exit, otherwise display that parsing went well.

### How to instantiate and encode a planning problem

Most planners instantiate and encode planning problem in a compact representation before searching of a solution plan. The encoding process consists in encoding instantiated operator or more simply actions in a compact bit set representation to speedup the search and be less greedy in memory.

With PDDL4J, to get a compact and instantiate representation of a planning problem, you just have to use the following code: 

```java
final CodedProblem pb = factory.encode();
```  

The class [CodedProblem](http://pddl4j.imag.fr/repository/pddl4j/api/current/index.html?fr/uga/pddl4j/encoding/CodedProblem.html) contains all the information related to the problem to solve. For instance, you can print the number of actions and relevant fluents instantiated by adding the code below:

```java
System.out.println("Encoding problem done successfully (" 
        		    + pb.getOperators().size() + " ops, "
        		    + pb.getRelevantFacts().size() + " facts).");
```

Then, it is important to check that the planning problem instantiated and simplified is always solvable. This can be tested by adding the following instruction:

```java
if (!pb.isSolvable()) {
  System.out.println("Goal can be simplified to FALSE. No search will solve it.");
  System.exit(0);
}
```

The method ```isSovable()``` does a time-polynomial test asserting whether a solution is possible after the encoding step.

### How to use a planner

As the planning problem is instantiated, simplified and solvable, we can use a planner to search for a solution. The simplest way to do this is to call the ```search(codedProblem)``` method from the planner (which take the coded problem as a parameter):

```java
final HSP planner = new HSP();

final Plan plan = planner.search(pb);
if (plan != null) {
    System.out.println("Found plan as follows:");
    System.out.println(pb.toString(plan));
} else {
    System.out.println("No plan found.");
}
```

Actually, two planner are implemented in PDDL4J:
* HSP (Heuristic Search Planner) with AStar search strategy.
* FF (Fast Forward Planner) with Enforced Hill Climbing and Greedy Best First Search search strategies.

Each planner can be created as follow:
* ```HSP planner = new HSP()``` with default parameters.
* ```HSP planner = new HSP(statisticState, traceLevel)``` where *statisticState* is the boolean to generate statistics  and *traceLevel* is the trace level of the planner.
* ```HSP planner = new HSP(timeout, heuristicType, weight, statisticState, traceLevel)``` where *timeout* is the time out of the planner, *heuristicType* is the heuristic used to help the search strategy to solve the planning problem and *weight* is the weight used by the heuristic.

You can also use [PlannerFactory](http://pddl4j.imag.fr/repository/pddl4j/api/current/fr/uga/pddl4j/planners/statespace/StateSpacePlannerFactory.html) class which return a [StateSpacePlanner](http://pddl4j.imag.fr/repository/pddl4j/api/current/fr/uga/pddl4j/planners/statespace/StateSpacePlanner.html) according to the [Name](http://pddl4j.imag.fr/repository/pddl4j/api/current/fr/uga/pddl4j/planners/Planner.Name.html) given in parameter.

```java
final StateSpacePlannerFactory stateSpacePlannerFactory = StateSpacePlannerFactory.getInstance();

final Planner planner = stateSpacePlannerFactory.getPlanner(plannerName, timeout,
                heuristicType, weight, saveStats, traceLevel);
```

As for planners below, the planner factory creates planner according to the parameters set:
* ```stateSpacePlannerFactory.getPlanner(plannerName);``` with default parameters.
* ```stateSpacePlannerFactory.getPlanner(plannerName, statisticState, traceLevel);``` with default parameters for search strategy.
* ```stateSpacePlannerFactory.getPlanner(plannerName, timeout, heuristicType, weight, statisticState, traceLevel);```

### How to use a search strategy

There are four search strategies implemented in PDDL4J (see the API [StateSpaceStrategy](http://pddl4j.imag.fr/repository/pddl4j/api/current/fr/uga/pddl4j/planners/statespace/search/strategy/StateSpaceStrategy.html)):
* AStar
* Greedy Best First Search
* Enforced Hill Climbing
* Hill Climbing
* (more to come like Breadth First Search)

To directly use a search strategy or to use them in your [own planner](https://github.com/pellierd/pddl4j/wiki/A-tutorial-to-develop-your-own-planner), you need to create one instance of the search strategy of your choice:

```java
StateSpaceStrategy astar = new AStar(timeout, Heuristic.Type.FAST_FORWARD, weight);
StateSpaceStrategy astar = new AStar(); //with default parameters.
```

Then you can call the method that will return you either a plan or a solution node to your problem:

```java
astar.searchSolutionNode(codedProblem);
astar.searchPlan(codedProblem);
```

### Launch your project

For the project to run properly with memory inspection, you must pass the following parameters to the JVM:

> -javaagent:path/to/pddl4j-VERSION.jar -server -Xms2048m -Xmx2048m

In the case where the domain and the problem are passed as argument, it is necessary to add as arguments to your project the following line:

> -o pddl/gripper/domain.pddl -f pddl/gripper/problem.pddl

### Go further

* [How to create your how planner](https://github.com/pellierd/pddl4j/wiki/A-tutorial-to-develop-your-own-planner) 
* [API](http://pddl4j.imag.fr/repository/pddl4j/api/current/)
* [Contribute to PDDL4J](https://github.com/pellierd/pddl4j/wiki/Contribute)

## Apllication & Service (Work in progress)

1. [Simple Webapp Integration](#simple-webapp-intergation)
2. [Web Service](#web-service)

### Simple Webapp Integration

We have started to work on a simple web app to illustrate what pddl4j can do and how it is simple to use it.
This application is develop entirely with Java based on Spring framework.

Got to [PDDL4J application](http://pddl4j.imag.fr/remote/app)

### Web Service

To offert to every developer an access to pddl solving through PDDL4J we have deployed pddl4j as web service. This service is also destributed from Spring framework. It is available from pddl4j.imag.fr/remote/service.

Here is the API you can use in order to drive your searching request:

    POST /search
       use to start a computation on the server in order to find a solution
       body params
          domain:  Stringify domain text description
          problem: Stringify problem text description
       return:
          id: the id of the corresponding computation use to get results

    GET /search/<id>
       use to retreive computation results or computation status if it is already running
       return:
          res: the plan as string, "error" if something wrong happened or "searching" if the computation is not yet finished

    GET /search/json/<id>
       use to retreive a more detailed computation results or computation status if it is already running.
       return
          res: the detailed plan as a json object, "{status:'error'}" if something wrong happened, {status:'searching'} if the computation is not yet finished

    DELETE /search/<id>
       use to cancel a running computation thread
       return
          res: true if the computation is cancelled and deleted, false otherwise


We also provide a test page to "play" with the API and illustrate the way to use it in a web application. The page test is available at [API test](http://pddl4j.imag.fr/apitest/#/)

### Angular Service source code

This is a simple AngularJS service to match PDDL4j REST API. You can simply copy/paste this service into your AngularJS code to integrate automated planning solving into your application.
Don't forget to replace the "APP_NAME_HERE" tag by your application name. 

    'use strict';

    /* Services */
    var app = angular.module('<APP_NAME_HERE>.services', []);

    app.factory('Pddl4jService', ['$http', function($http) {
       return{
          resolve: function(domain, problem) {
             $http({
                method: 'POST',
                url: 'http://pddl4j.imag.fr/remote/service/search',
                data: JSON.stringify({domain:domain, problem:problem})
             }).then(function successCallback(response) {
                console.log(response.data);
             }, function errorCallback(response) {
                alert("Some error occured: " + response.status);
             });
          },
          getResult: function(id) {
             $http({
                method: 'GET',
                url: 'http://pddl4j.imag.fr/remote/service/search/'+id,
             }).then(function successCallback(response) {
                if(response.data.startsWith('0:') || response.data.startsWith('00:')) {
                   console.log("plan: " + response.data);
                } else {
                   console.log("status: " + response.data);
                }                
             }, function errorCallback(response) {
                alert("Some error occured: " + response.status);
             });
          },
          getJSONResult: function(id) {
             $http({
                method: 'GET',
                url: 'http://pddl4j.imag.fr/remote/service/search/json/'+id,
             }).then(function successCallback(response) {
                if(response.data.status != undefined) {
                   console.log(response.data.status);
                } else {
                   console.log(response.data);
                }                
             }, function errorCallback(response) {
                alert("Some error occured: " + response.status);
             });
          },
          delete: function(id) {
             $http({
                method: 'DELETE',
                url: 'http://pddl4j.imag.fr/remote/service/search/'+id,
             }).then(function successCallback(response) {
                if(response.data === 'true') {
                   console.log("Searching n°" + id + " deleted");
                } else {
                   console.log(response.data);
                }
             }, function errorCallback(response) {
                alert("Some error occured: " + response.status);
             });
          }
       }
    }]);

