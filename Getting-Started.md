1. [Add Library](#add-library)
2. [Simple Problem Solving](#simple-problem-solving)
3. [Building PDDL4J](#building-pddl4j)
4. [Tools](#tools)

## Add Library

The library is not available from maven repository. In order to include PDDL4J dependency to your project use the [JitPack](https://jitpack.io/) package repository for Git.

With **Gradle**:

First add JitPack to your repositories

    repositories {
        maven { url "https://jitpack.io" }
    }

And add pddl4j to your dependencies

    dependencies {
        compile("com.github.pellierd:pddl4j:v3.5.0")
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
       <version>v3.5.0</version>
    </dependency>


## Simple Problem Solving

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
            //final EHC planner = new EHC();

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


## Building PDDL4J

To checkout the source and build:

    $ git clone https://github.com/pellierd/pddl4j.git
    $ cd pddl4j
    $ ./gradlew build

To do a clean build:

    $ ./gradlew clean build

To skip planning test:

    $ ./gradlew build -DskipTests

Or to include findbugs report:

    $ ./gradlew build -Pfindbug 

## Tools

For development process purpose and automated testing we are using Jenkins.
You can find it at [http://pddl4j.imag.fr/jenkins/](http://pddl4j.imag.fr/jenkins/)

In order to keep the code quality higher as possible we are using SonarQube quality gate.
You can find quality reports at [http://pddl4j.imag.fr/sonar/](http://pddl4j.imag.fr/sonar/)