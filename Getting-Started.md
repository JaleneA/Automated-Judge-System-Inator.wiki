# Getting Started

This guide will help you get started with setting up, building, and running the project locally.

## Table of Contents

- [Prerequisites](#prerequisites)
  - [Java Development Kit (JDK) 21](#java-development-kit-jdk-21)
  - [Apache Maven 3.6 or higher](#apache-maven-36-or-higher)
  - [Git](#git)
  - [JDK and Maven Setup Tutorial Videos](#jdk-and-maven-setup-tutorial-videos)
- [Cloning the Repository](#cloning-the-repository)
- [Building the Project](#building-the-project)
- [Running the Application](#running-the-application)

## Prerequisites

Before you begin, ensure that you have the following software installed:

### Java Development Kit (JDK) 21

The JDK is a core tool required for developing Java applications. It provides the essential libraries, tools, and runtime environment to write, compile, and run Java code.

Running the following command in the command line will print your current JDK version to the terminal:

```bash
java -version
```

If your JDK version is incorrect, you can download a copy of JDK 21 from the [Oracle website](https://www.oracle.com/java/technologies/downloads/#java21).

### Apache Maven 3.6 or higher

Maven is a build automation and dependency management tool. It simplifies the process of building, managing dependencies, and packaging Java applications.

Running the following command in the command line will print your current Maven version to the terminal:

```bash
mvn -version
```

If your Maven version is incorrect, you can download a more up-to-date copy from the [Apache Maven website](https://maven.apache.org/install.html).

### Git

Git is a version control system that helps you track changes in your codebase, collaborate with team members, and manage versions of your software.

Running the following command in the command line will print your current Git version to the terminal:

```bash
git --version
```

If you do not have Git installed, you may download it from the official website [here](https://git-scm.com/downloads).

---

### JDK and Maven Setup Tutorial Videos

This 2022 video by **edureka!** details the setup process for JDK and Maven on Windows 10, including correctly environment/system variable and `PATH` setup:

[![How To Install Maven In Windows 10 | Maven Installation and Setup | Apache Maven | DevOps | Edureka
](https://img.youtube.com/vi/WASIyomqarc/0.jpg)](https://www.youtube.com/watch?v=WASIyomqarc)

This 2020 video by **Jahmal Richard** details the setup process for Maven on a MAC OS:

[![How To Install Maven On Mac OS Step By Step Tutorial](https://img.youtube.com/vi/uZ1yNWKd7zM/0.jpg)](https://www.youtube.com/watch?v=uZ1yNWKd7zM)

## Cloning the Repository

Open a terminal in the directory you want to clone the repository. Once there, run the following command to clone the repository:

```bash
git clone https://github.com/JaleneA/Automated-Judge-System-Inator.git
```

After the cloning is complete, navigate the terminal into the project directory.

```bash
cd Automated-Judge-System-Inator
```

## Building the Project

To build the project, use Apache Maven. This will download any required dependencies, compile the project, and package it.

Open your terminal and navigate to the project directory. Run the following command to clean and install the dependencies:

```bash
mvn clean install
```

This command will:

- Clean up previous builds.
- Compile the project.
- Install all dependencies listed in the pom.xml file.
- Run unit tests (if included in the project).
- Package the project into a .jar or .war file, depending on your project type.

## Running the Application

### Running in an IDE

#### Visual Studio Code

1. Import the project

    - `File > Open Folder`

2. Navigate to `App.java` in the `src/main/java/group12` directory.

3. Right-click `App.java` and select `Run Java`.

### Running the JAR File

After building the project, navigate to the target directory:

```bash
cd target
```

Run the packaged .jar file:

```bash
java -jar Automated-Judge-System-Inator-1.0-SNAPSHOT.jar
```

Note: Ensure that the `Main-Class` attribute is correctly set in the `MANIFEST.MF` file by checking or modifying the `maven-shade-plugin` configuration in your `pom.xml`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.0</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <manifestEntries>
                            <Main-Class>group12.App</Main-Class>
                        </manifestEntries>
                    </transformer>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Rebuild the project to apply the changes:

```bash
mvn clean package
```
