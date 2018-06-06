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

### Clean PDDL4J
Clean the workspace with:

    $ ./gradlew clean

This command remove _build_ folder, _out_ folder and the generated parser in the source code.
    