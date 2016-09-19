1. [Add Library](#add-library)
2. [Simple Problem Solving](#simple-problem-solving)
3. [Building PDDL4J](#building-pddl4j)

##Add Library

The library is not available from maven repository. In order to include PDDL4J dependency to your project use the [JitPack](https://jitpack.io/) package repository for Git.

With **Gradle**:

First add JitPack to your repositories

    repositories {
        maven { url "https://jitpack.io" }
    }

And add pddl4j to your dependencies

    dependencies {
        compile("com.github.pellierd:pddl4j:v3.0.5")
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


##Simple Problem Solving

The simplest use of ppddl4j is as follow:

    public static void main(String[] args) {
          // Creates the planner
          final HSP planner = new HSP();
          // Creates the problem factory
          final ProblemFactory factory = new ProblemFactory();

          String domain = args[1];
          String problem = args[2];

          ErrorManager errorManager = factory.parseString(domain, problem);
          if (errorManager.isEmpty()) {
                final CodedProblem pb = factory.encode();
                final Plan plan = planner.search(pb);
                System.Out.Println(pb.toString(plan));
          }
    }



##Building PDDL4J