1. [Tools](https://github.com/pellierd/pddl4j/wiki/Contribute#tools)
2. [CI](https://github.com/pellierd/pddl4j/wiki/Contribute#ci)
3. [How to contribute](https://github.com/pellierd/pddl4j/wiki/Contribute#how-to-contribute)

## Tools

To keep a good readable code easily maintainable, a number of tools are integrated in the project and should be used by developers who contribute to PDDL4J project.

### Checkstyle

> Checkstyle is a development tool to help programmers write Java code that adheres to a coding standard. It automates the process of checking Java code to spare humans of this boring (but important) task. This makes it ideal for projects that want to enforce a coding standard.

The different programming rules are defined in the **checkstyle.xml** file located in the **./config/checkstyle/** folder. A task has also been added in the _build.gradle_ configuration file.

Thus, when building PDDL4J, a report containing the various errors made will automatically be generated allowing the developer to correct his code before committing it. The generated report is located in **./build/report/checkstyle/** folder.

It is possible to disable code analysis with Checkstyle by passing the following parameter to Gradle:

```bash
./gradlew build -PnoCheckStyle
```

### Findbugs

> Findbugs is a static analysis tool to find bugs in java source code. It inspect simple case as Hashcode and equals method definition and usage, cyclic complexity, super class overriding, etc. It is a good tool to ensure developers to not fall into language philosophy trap.

Findbugs can prevent any introduction of bugs or problems in the source code of PDDL4J. Findbugs is not enabled by default because an analysis may take a long time. To perform an analysis during a build, the following command must be used:

```bash
./gradlew build -Pfindbug
```

To manually launch Findbugs: 

```bash
./gradlew findbugsMain
./gradlew findbugsTest
```

The reports containing the various errors and bugs raised by Findbugs are available in **./build/report/findbugs** folder. To read these reports, it is necessary to use a plugin provides by your IDE or uses Findbugs GUI available at the following address: [http://findbugs.sourceforge.net/](http://findbugs.sourceforge.net/).

### JUnit

> JUnit is a unit testing framework for the Java programming language. JUnit has been important in the development of test-driven development, and is one of a family of unit testing frameworks.

As a developer, it is important to include unit tests in your program to ensure that the functions/methods/algorithms return the expected results. In PDDL4J, unit tests are included to test parser, search strategies and planners across IPC benchmarks. To run all these tests, use the following command:

```bash
./gradlew test
```

The reports containing the results of JUnit tests are available in **build/test-results/test/** folder.

## CI

For development process purpose and automated testing we are using Jenkins.
You can find it at [http://pddl4j.imag.fr/jenkins/](http://pddl4j.imag.fr/jenkins/)

In order to keep the code quality higher as possible we are using SonarQube quality gate.
You can find quality reports at [http://pddl4j.imag.fr/sonar/](http://pddl4j.imag.fr/sonar/)

## How to contribute

To contribute to the project, it is important to consider the following procedure:
1. Fork PDDL4J repository
2. Checkout on devel branch
3. Create a new branch and work on it (optional)
4. Merge your work into devel branch (optional)
5. Create a merge request between your devel branch and pellierd/devel branch
6. As comments of your merge request, describe any changes or additions made
7. A contributor will review your code and accept/comment/reject it