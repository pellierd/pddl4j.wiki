It is possible to use the PDDL4J library in three different ways depending on its needs:
* [In user mode](https://github.com/pellierd/pddl4j/wiki/Getting-Started#pddl4j-in-user-mode): The user retrieves the library and compiles it via Gradle. He can then use the library to solve planning problems.
* [In library mode](https://github.com/pellierd/pddl4j/wiki/Getting-Started#pddl4j-in-library-mode): The user integrates in his own tools the PDDL4J library allowing him to add planning functions to its software.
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

## PDDL4J in library mode 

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

## Building PDDL4J



## Using PDDL4J

### PDDL4J in user mode

### PDDL4J in library mode

The simplest use of pddl4j is as follow:
```java
    public static void main(String[] args) {

        // Get the domain and the problem paths from the command line
        File domain = new File(args[0]); //String domain = args[0]
        File problem = new File(args[1]); //String problem = args[1]

        // Create the problem factory
        final ProblemFactory factory = new ProblemFactory();

        // Parse the domain and the problem
        try {
            ErrorManager errorManager = factory.parse(domain, problem);
            if (!errorManager.isEmpty()) {
                errorManager.printAll();
                System.exit(0);
            }

            // Encode and simplify the planning problem in a compact representation
            final CodedProblem pb = factory.encode();
            if (!pb.isSolvable()) {
                System.out.println("goal can be simplified to FALSE. "
                    + "no search will solve it");
                System.exit(0);
            }

            // Create the planner
            final HSP planner = new HSP();
            //final FF planner = new FF();

            // Search for a solution plan
            final Plan plan = planner.search(pb);
            if (plan != null) {
                System.out.println("found plan as follows:");
                System.out.println(pb.toString(plan));
            } else {
                System.out.println("no plan found");
            }
        } catch (IOException ioe) {
            ioe.printStackTrace();
        }
    }
```

Using this code, the VM options are the following:

    -javaagent:build/libs/pddl4j-VERSION.jar -server -Xms2048m -Xmx2048m

and program arguments are the following:

    -o pddl/gripper/domain.pddl -f pddl/gripper/problem.pddl


You can also directly search for a plan from source code with the following command line

With **Gradle**:

    gradlew run -PArgs=-o,<DOMAIN FILE PATH>,-f,<PROBLEM FILE PATH>

With **Java**:

    java -javaagent:build/libs/pddl4j-VERSION.jar -server -Xms2048m -Xmx2048m fr.uga.pddl4j.planners.hsp.HSP -o <DOMAIN FILE PATH> -f <PROBLEM FILE PATH>