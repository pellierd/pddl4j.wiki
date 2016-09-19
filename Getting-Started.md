1. [Add Library](#add-library)
2. [Simple Problem Solving](#simple-problem-solving)
3. [Building PDDL4J](#building-pddl4j)

##Add Library

The library is not avialble from maven repository. In order to include PDDL4J dependency to your project use the [JitPack](https://jitpack.io/) package repository for Git.

With **Gradle**:

First add JitPack to your repositories

`repositories {
    maven { url "https://jitpack.io" }
}`

And add pddl4j to your dependencies

`dependencies {
    compile("com.github.pellierd:pddl4j:v3.0.5")
}`

With **Maven**:

First add JitPack to your repositories

`  <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>`

And add pddl4j to your dependencies
'<dependencies>
        <!-- JitPack dependency -->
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
</dependencies>`

##Simple Problem Solving


##Building PDDL4J