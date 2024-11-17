# Design Patterns

This page outlines the design patterns implemented in the Automated-Judge-System-Inator (AJSI) project. Each pattern is explained with its purpose, benefits, and how it was applied in the project.

[<- Back to Home](Home)

## Pattern Overview

The following patterns were used in this project.

- [Facade](#facade)
- [Factory](#factory)
- [Observer](#observer)
- [Proxy](#proxy)
- [Service Locator](Service-Locator)
- [Template](Template)

## Facade

The [ZipManager](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/template/facade/ZipManager.java) class implements the **Facade** pattern by providing a simplified interface for extracting and preparing student submission files from zip archives. It hides the complexity of the underlying file handling logic, allowing other parts of the system to focus on higher-level operations like grading and feedback generation.

### Purpose (Facade)

- **Simplification**: Provide a clear, high-level interface for extracting files and managing errors, so other system components can interact with the process without needing to understand its complexity.
- **Abstraction**: Hide the details of file traversal, extraction, and error handling. This allows developers and users to focus on core business logic (e.g., grading and feedback) instead of worrying about low-level file operations.

The **Facade** simplifies interactions by centralizing the complex workflows into a single class and method, improving maintainability and ease of use across the project.

### Key Responsibilities (Facade)

- **Delegation**: Delegates the complex task of extracting files to the `ZipExtractor` subsystem, so that the main logic doesn't need to know the specifics of zip file handling.
- **Error Handling**: Catches potential issues such as missing or empty submissions and handles them gracefully, reporting the outcome to the user without disrupting the workflow.
- **Simplification of Interface**: Exposes a simplified method (`extractAndPrepareFiles`) for interacting with the zip extraction system. The user does not need to interact with lower-level components like `ZipExtractor`.

### Relevant Code (Facade)

Below is a code snippet illustrating how the **Facade** pattern is applied within the `ZipManager` class.

```java
public class ZipManager {
    private ZipExtractorTemplate zipExtractor;

    // Constructor: Initializes the subsystem with a specific zip pattern.
    public ZipManager(String mainZipPattern) {
        this.zipExtractor = new ZipExtractor(mainZipPattern);
    }

    /**
     * Simplified method for extracting and preparing student submission files.
     * This method delegates the complex file handling logic to the ZipExtractor subsystem.
     * The client only needs to call this method without worrying about underlying details.
     */
    public List<File> extractAndPrepareFiles(String baseDirectory, File outputDirectory) throws IOException {
        System.out.println("Starting extraction process...\n");

        // Delegating extraction process to the ZipExtractor.
        List<File> studentZipFiles = zipExtractor.extract(baseDirectory, outputDirectory);

        // Reporting the status in a simplified manner.
        if (studentZipFiles.isEmpty()) {
            System.out.println("No student submissions found.");
        } else {
            System.out.println(studentZipFiles.size() + " student submissions processed.");
        }

        return studentZipFiles;
    }
}
```

This code encapsulates the underlying complexity of the extraction process, presenting a simple interface to the rest of the application.

### Limitations

- The **Facade** does not cover more complex error scenarios (e.g., corrupted zip files), as those cases are handled elsewhere in the system. It only addresses basic error reporting (e.g., missing or empty submissions).
  
### Benefits of Using the Facade

- **Simplified Code**: The rest of the system interacts with a simple interface, improving readability and reducing the chance for errors.
- **Reduced Dependencies**: Clients no longer need to directly interact with multiple subsystems (like `ZipExtractor`), reducing coupling and making the system easier to maintain.

---

## Factory

The TestGradingFactory class implements the Factory pattern, which is responsible for creating different types of grading objects based on the student's class. It abstracts the instantiation logic for various grading classes, allowing for easy expansion and maintenance.

### Purpose (Factory)

- **Object Creation:** Provide a central place to instantiate different TestGrading objects based on input parameters, such as the student’s ID and class name.
- **Encapsulation of Instantiation Logic:** Hide the complexity of object creation, ensuring that the correct TestGrading subclass is created based on the provided className. This allows the rest of the system to work with TestGrading objects without worrying about the specific subclass details.
- **Flexibility:** The Factory pattern allows for easy expansion of the system. New grading classes can be added without modifying the rest of the code, simply by updating the factory’s switch statement.

### Key Responsibilities (Factory)
- **Object Creation:** Create and return instances of different TestGrading subclasses depending on the class name (e.g., ChatBotGeneratorTestGrading, ChatBotTestGrading).
**Abstraction:** Abstracts away the details of creating specific TestGrading objects, so that the rest of the system can remain unaware of these details.
**Centralization:** Centralizes the creation logic in one place, making it easier to manage and modify in the future.

### Relevant Code (Factory)
Below is a code snippet illustrating how the Factory pattern is applied in the TestGradingFactory class.

```java
public class TestGradingFactory {

    /**
     * Factory method to create TestGrading objects based on the class name.
     * It abstracts away the logic for creating specific grading classes.
     */
    public static TestGrading createTestGrading(String studentId, String className) {
        switch (className) {
            case "ChatBotGenerator" -> {
                return new ChatBotGeneratorTestGrading(studentId);
            }
                
            case "ChatBot" -> {
                return new ChatBotTestGrading(studentId);
            }
                
            case "ChatBotPlatform" -> {
                return new ChatBotPlatformTestGrading(studentId);
            }

            case "ChatBotSimulation" -> {
                return new ChatBotSimulationTestGrading(studentId);
            }
        }
        // Return null or throw an exception if className doesn't match any known class.
        return null;
    }
}
```
This code defines the Factory pattern by creating different types of TestGrading objects based on the className argument. By centralizing object creation, it simplifies the rest of the codebase, which only needs to interact with TestGrading objects.

### Limitations

- Limited Flexibility: While the Factory pattern centralizes object creation, it relies on a switch statement to decide which object to instantiate. This means that if new grading classes are added, the factory method must be updated, which introduces a slight maintenance overhead.
- No Exception Handling: If an invalid className is provided, the factory method returns null, which could lead to potential NullPointerExceptions if not handled properly. An exception or better error handling could be introduced.
- Benefits of Using the Factory
Centralized Object Creation: The Factory pattern keeps the object creation logic centralized, ensuring that new object types can be added without modifying other parts of the system.
Abstraction: The rest of the system can focus on the interface (TestGrading) without worrying about the details of which specific subclass it needs.
- Flexibility: As new types of TestGrading classes are added, the factory can be easily extended to accommodate them, without changing the core functionality.

---

## Observer

---

### Abstract Observer

```java
public interface TestMarker {
    void markTest(boolean testResult);
    int calculatePassedTests();
    int calculateFailedTests();
    void displayResults();
    void reset();
}
```

### Abstract Subject

### Concrete Observer

### Concrete Subject

---

## Proxy

---

## Service Locator

---

## Template
