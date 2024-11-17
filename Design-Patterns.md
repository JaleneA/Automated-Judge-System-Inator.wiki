# Design Patterns

This page outlines the design patterns implemented in the Automated-Judge-System-Inator (AJSI) project. Each pattern is explained with its purpose, benefits, and how it was applied in the project.

[<- Back to Home](Home)

## Pattern Overview

The following patterns were used in thius project to ensure modularity, scalability, and maintainability.

- [Facade](#facade)
- [Factory](#factory)
- [Observer](#observer)
- [Proxy](#proxy)
- [Service Locator](Service-Locator)
- [Template](Template)

## Facade

The ```ZipManager``` class serves as the **Facade**  in AJSI. It simplifies the process of extracting and preparing student submission files from zip archives, hiding the complexity of the underlying file handling logic.

### Purpose

Provide a straightforward interface for tasks such as extracting files and managing errors.
Hide the details of file traversal and error handling, enabling the rest of the system to focus on higher-level operations like grading and feedback generation.

### Key Responsibilities

- Delegating extraction tasks to the ZipExtractor subsystem.
- Handling errors (e.g., missing files, empty submissions) gracefully.
- Reporting progress (e.g., if submissions were found or not).

### Relevant Code

Below is a code snippet illustrating the **Facade** pattern in action.

```java
public class ZipManager {
    private ZipExtractorTemplate zipExtractor;

    // Constructor: Initializes the subsystem with a specific zip pattern.
    public ZipManager(String mainZipPattern) {
        this.zipExtractor = new ZipExtractor(mainZipPattern);
    }

    /**
     * Simplified method for extracting and preparing student submission files.
     * Delegates complex file handling logic to the ZipExtractor subsystem.
     */
    public List<File> extractAndPrepareFiles(String baseDirectory, File outputDirectory) throws IOException {
        System.out.println("Starting extraction process...\n");

        List<File> studentZipFiles = zipExtractor.extract(baseDirectory, outputDirectory);

        if (studentZipFiles.isEmpty()) {
            System.out.println("No student submissions found.");
        } else {
            System.out.println(studentZipFiles.size() + " student submissions processed.");
        }

        return studentZipFiles;
    }
}
```

---

## Factory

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
