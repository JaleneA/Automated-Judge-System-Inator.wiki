# Design Patterns

This page outlines the design patterns implemented in the Automated-Judge-System-Inator (AJSI) project. Each pattern is explained with its purpose, benefits, and how it was applied in the project.

[<- Back to Home](Home)

## Class Diagram
![Class Diagram](https://i.imgur.com/Y3DlyIQ.png)

## Pattern Overview

The following patterns were used in this project.

- [Facade](#facade)
- [Factory](#factory)
- [Observer](#observer)
- [Proxy](#proxy)
- [Service Locator](#service-locator)
- [Template](#template)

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

The `TestGradingFactory` class implements the Factory pattern, which is responsible for creating different types of grading objects based on the student's class. It abstracts the instantiation logic for various grading classes, allowing for easy expansion and maintenance.

### Purpose (Factory)

- **Object Creation:** Provide a central place to instantiate different TestGrading objects based on input parameters, such as the student’s ID and class name.
- **Encapsulation of Instantiation Logic:** Hide the complexity of object creation, ensuring that the correct TestGrading subclass is created based on the provided className. This allows the rest of the system to work with TestGrading objects without worrying about the specific subclass details.
- **Flexibility:** The Factory pattern allows for easy expansion of the system. New grading classes can be added without modifying the rest of the code, simply by updating the factory’s switch statement.

### Key Responsibilities (Factory)

- **Object Creation:** Create and return instances of different TestGrading subclasses depending on the class name (e.g., ChatBotGeneratorTestGrading, ChatBotTestGrading).
- **Abstraction:** Abstracts away the details of creating specific TestGrading objects, so that the rest of the system can remain unaware of these details.
- **Centralization:** Centralizes the creation logic in one place, making it easier to manage and modify in the future.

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

### Limitations (Factory)

- Limited Flexibility: While the Factory pattern centralizes object creation, it relies on a switch statement to decide which object to instantiate. This means that if new grading classes are added, the factory method must be updated, which introduces a slight maintenance overhead.
- No Exception Handling: If an invalid className is provided, the factory method returns null, which could lead to potential NullPointerExceptions if not handled properly. An exception or better error handling could be introduced.
- Benefits of Using the Factory
Centralized Object Creation: The Factory pattern keeps the object creation logic centralized, ensuring that new object types can be added without modifying other parts of the system.
Abstraction: The rest of the system can focus on the interface (TestGrading) without worrying about the details of which specific subclass it needs.
- Flexibility: As new types of TestGrading classes are added, the factory can be easily extended to accommodate them, without changing the core functionality.

---

## Observer
The **TestGradingObserver** class implements the Observer pattern, which is responsible for keeping track of passing and failing tests that are graded for multiple files, and gives a total accumulation of results. It subscribes to the relevant TestGrading classes to perform its task.

### Purpose (Observer)

- **Dynamic Relationships**: Observers' ability to subscribe or unsubscribe to a subject at runtime provides the flexibility to build systems where relationships between components can change dynamically based on the system's current state, user interactions, or other conditions.
- **Decoupling of Objects**: Facilitates a loose coupling between the subject (the observed object) and its observers by establishing a one-to-many relationship where the subject only knows that it is managing a list of observers, but not the specific details about their implementation.

The **Observer** defines a one-to-many dependency between all involved parties. When the TaskMarker changes its state (PASS/FAIL), the subscribed observer is notified and updated automatically.

### Key Responsibilities (Observer)
- **Test Status Tracking**: Upon being subscribed, the observer actively keeps track of the status of different tests (PASS/FAIL), which is then used in the PDF Generation aspect of the system.

### Relevant Code (Observer)
```java
gradingObserver = TestGradingManager.getGradingObserver();
    if (!observers.contains(gradingObserver)) {
        observers.add(gradingObserver);
    }
```

#### Abstract Observer

```java
public interface TestMarker {
    void markTest(boolean testResult);
    int calculatePassedTests();
    int calculateFailedTests();
    void displayResults();
    void reset();
}
```

### Limitations (Observer)
- **Uncontrolled Notification Cascade**: Notifications can trigger additional updates in other observers, potentially leading to a chain reaction of unintended behaviors or performance issues.

### Benefits (Observer)
- **Loose Coupling**: The subject and observers are decoupled, allowing independent development and maintenance of both components.

---

## Proxy
The `ChatBot_Proxy` classes implements the Proxy pattern, which is responsible for being a placeholder and gateway between the ChatBot_Test classes and the original client provided files, that are not available immediately.

### Purpose (Proxy)

- **Access Control**: Enables access to objects in this case, not yet available by providing a local placeholder that represents the object. This allows clients to interact with the proxy as if it were the actual object, while the proxy handles the communication with the remote system.
- **Remote Access**: Enforces access control by acting as a gatekeeper to the real object.

### Key Responsibilities (Proxy)
- **Gateway Duties**: Larps as the real object that the varies test wants to interact with, but as those original files are not available upon start up, the proxy stands as a placeholder and gateway between the relevant test and the original file.

### Relevant Code (Proxy)

Below is an example of one of the proxies present in the system, especially for one of the files that is expected to be unzipped before use.

```java
public class ChatBotGeneratorProxy implements ChatBotGeneratorService {
    @Override
    public String generateChatBotLLM(int LLMcode) {
        try {
            String studentName = StudentService.getCurrentStudentName();
            String classFilePath = "src/main/java/students/" + studentName + "/ChatBotGenerator.class";

            CustomClassLoader classLoader = new CustomClassLoader();
            Class<?> chatBotGeneratorClass = classLoader.loadClassFromFile(classFilePath);
            Method method = chatBotGeneratorClass.getMethod("generateChatBotLLM", int.class);

            if (Modifier.isStatic(method.getModifiers())) {
                // Invoke static method
                return (String) method.invoke(null, LLMcode);
            } else {
                // Invoke instance method
                Object instance = chatBotGeneratorClass.getDeclaredConstructor().newInstance();
                return (String) method.invoke(instance, LLMcode);
            }
        } catch (ClassNotFoundException | NoSuchMethodException | IllegalAccessException
                | InvocationTargetException | InstantiationException e) {
            return "Error: Could not invoke method.";
        }
    }

    private class CustomClassLoader extends ClassLoader {
        public Class<?> loadClassFromFile(String filePath) throws ClassNotFoundException {
            try {
                File classFile = new File(filePath);
                byte[] classData = new byte[(int) classFile.length()];

                try (FileInputStream fis = new FileInputStream(classFile)) {
                    fis.read(classData);
                }

                // Define and load the class using the parent ClassLoader
                return defineClass(null, classData, 0, classData.length);
            } catch (IOException e) {
                throw new ClassNotFoundException("Class file not found at: " + filePath, e);
            }
        }
    }
}
```

### Limitations (Proxy)
- The multiple **Proxy** layers introduces extra complexity to the system.

### Benefits (Proxy)
- **Controlled Access:** The proxy can manage and restrict access to the real object, providing an additional layer of security and ensuring that only authorized users or operations are allowed.
---

## Service Locator
The `StudentSevice` class implements the Service Locator pattern, which is responsible for keeping track of the student ID of the current student submission being processed. Its purpose is to decouple the process of obtaining the student ID from the actual student submission folder provided by the client to offer it for other processes, enabling more flexible and manageable dependency injection.

### Purpose (Service Locator)
- **Centralized Access to Services**: Acts as a registry where services can be registered and later retrieved by processes who needs them. This allowing to access that service without needing to know how to instantiate or manage them, centralizing service management in one location.

### Key Responsibilities (Service Locator)
- **Student ID Tracking**: Keeps up-to-date with the Student ID extracted from the student submission currently being processed.

### Relevant Code (Service Locator)
```java
package servicelocator;

public class StudentService {
    private static String currentStudentName;

    public static String getCurrentStudentName() {
        return currentStudentName;
    }

    public static void setCurrentStudentName(String studentName) {
        currentStudentName = studentName;
    }
}
```

### Limitations (Service Locator)
- **Hidden Dependencies**: The Service Locator can obscure the dependencies of a class, making it harder to understand what services the class actually requires. This can lead to code that is difficult to test, maintain, or refactor, as the dependencies are not explicitly declared.

### Benefits (Service Locator)
- **Centralized Management**: The Service Locator provides a centralized point for managing and configuring services, making it easier to manage dependencies and replace or update services without affecting the client code.

---

## Template

The **Template Pattern** defines the structure of an algorithm in a method, allowing subclasses to implement specific steps of the algorithm without changing its overall structure. It is commonly used when you have a common workflow that involves certain fixed steps but allows specific variations in some steps.

### Purpose (Template Pattern)

- To define the skeleton of an algorithm in a base class, deferring some steps to subclasses.
- To allow subclasses to override certain steps of the algorithm without changing its overall structure.
- To enable code reuse by centralizing common behavior and isolating variations in subclasses.

### Key Responsibilities (Template Pattern)

- Define the algorithm's structure in the base class with the **template method**.
- Allow subclasses to implement specific steps of the algorithm without modifying the algorithm's structure.
- Maintain control over the overall process while offering flexibility for variations.
  
### Relevant Code (Template Pattern)

The following code snippet demonstrates the **Template Pattern** in action. In this case, the [ZipExtractorTemplate](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/template/ZipExtractorTemplate.java) class defines the overall algorithm for extracting files, while subclasses like [ZipExtractor](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/template/ZipExtractor.java) can implement the specific extraction logic.

```java
public abstract class ZipExtractorTemplate {
    // Concrete template method defining the overall extraction process
    public List<File> extract(String baseDirectory, File outputDir) throws IOException {
        // Call the abstract methods that subclasses must implement

        // Step Uno: Find The Main Zip Folder
        File mainZipFile = findZipFile(baseDirectory);

        // Step Dos: Extract Main Zip & Collect Student Zip Folders
        List<File> studentZipFiles = extractMainZip(mainZipFile, outputDir);
        return studentZipFiles;
    }

    // Abstract methods for subclasses to implement: Extraction logic
    protected abstract File findZipFile(String baseDirectory) throws IOException;
    protected abstract List<File> extractMainZip(File mainZipFile, File outputDir) throws IOException;   
}


public class ZipExtractor extends ZipExtractorTemplate {
    // Implement the specific extraction logic for this subclass
    @Override
    protected List<File> extractMainZip(File mainZipFile, File outputDir) throws IOException {
        List<File> studentZips = new ArrayList<>();

        File submissionsDir = new File(outputDir, "submissions");
        if (!submissionsDir.exists()) {
            submissionsDir.mkdirs();
        }

        try (ZipInputStream zipInputStream = new ZipInputStream(new FileInputStream(mainZipFile))) {
            ZipEntry entry;
            while ((entry = zipInputStream.getNextEntry()) != null) {
                if (!entry.isDirectory() && entry.getName().endsWith(".zip")) {
                    String zipFileName = entry.getName();

                    // Skip files that don't follow the naming convention
                    if (!studentZipPattern.matcher(zipFileName).matches()) {
                        String message = "Skipping Folder: " + zipFileName + " (Invalid Naming Convention For Student Submission)\n";
                        System.out.println(message);
                        logMissingFiles(message);
                        continue;
                    }

                    File studentZip = new File(submissionsDir, zipFileName);
                    try (FileOutputStream fileOutputStream = new FileOutputStream(studentZip)) {
                        byte[] buffer = new byte[1024];
                        int bytesRead;
                        while ((bytesRead = zipInputStream.read(buffer)) != -1) {
                            fileOutputStream.write(buffer, 0, bytesRead);
                        }
                    }
                    studentZips.add(studentZip);
                }
                zipInputStream.closeEntry();
            }
        }
        return studentZips;
    }
    
    @Override
    protected File findZipFile(String baseDirectory) throws IOException {
        File dir = new File(baseDirectory);
        File[] files = dir.listFiles((d, name) -> name.matches(mainZipPattern));

        if (files == null || files.length == 0) {
            throw new IOException("Main zip file not found in directory: " + baseDirectory);
        }
        return files[0];
    }

    // Other business logic methods, helper methods, etc.
}
```

### Limitations of Template Pattern

1. **Inflexibility for Non-Linear Workflows**: The Template Pattern works best when the algorithm has a clear, linear structure. For workflows that involve dynamic decision-making, it might not be suitable.

2. **Increased Complexity in Subclasses**: While the pattern promotes code reuse, it can lead to overly complex subclasses when too many steps need to be customized. The base class may become overly abstract, leading to confusion or hard-to-maintain code.

3. **Difficulty with Changing Common Behavior**: If the common behavior (in the template method) needs to change frequently, this may require modifications to the base class, affecting all subclasses. In such cases, a more flexible design might be needed.

4. **Hard to Adapt for Parallel Steps**: If the algorithm contains steps that can run in parallel or independent stages, the Template Pattern might not be the best choice, as it inherently enforces a sequential flow of execution.
