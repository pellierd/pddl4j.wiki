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
1. Compile Javacc
2. Compile Java
3. Generate jar file
4. Checkstyle Main
5. Checkstyle Test
6. Findbug Main
7. Findbug Test
8. Test

### Clean PDDL4J
Clean the workspace with:

    $ ./gradlew clean

This command remove _build_ folder, _out_ folder and the generated parser in the source code.
    