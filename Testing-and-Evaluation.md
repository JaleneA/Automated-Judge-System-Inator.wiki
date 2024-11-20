# Testing and Evaluation

## Project Tests

### SystemEvaluation Class

The `SystemEvaluation` class contains tests to validate the structure, existence, and integrity of files and directories related to student submissions and results. These tests ensure that the project complies with its expected file organization and content requirements.

1. **`testNoSubmissionsFolderExists`:**
    - **Objective:** Verify that the `submissions` folder does not exist in the root directory.
    - **Details:**
        - **Input:** The `submissions` directory.
        - **Expected Result:** The `submissions` folder does not exist.
    - **Failure Message:** `"The 'submissions' folder should not exist in the root directory."`

2. **`testNoStudentsFolderExists`:**
    - **Objective:** Verify that the `students` folder does not exist in the root directory.
    - **Details:**
        - **Input:** The `students` directory.
        - **Expected Result:** The `students` folder does not exist.
    - **Failure Message:** `"The 'students' folder should not exist in the root directory."`

3. **`testIgnoreSubmissionFileExists`:**
    - **Objective:** Verify that the `ignored-submissions.txt` file exists in the `src/student-results` directory.
    - **Details:**
        - **Input:** The `ignored-submissions.txt` file
        - **Expected Result:** The `ignored-submissions.txt` file exists.
    - **Failure Message:** `"The 'ignore-submission.txt' file should be present in 'src/student-results'."`

4. **`testSkippedSubmissionsFileExists`:**
    - **Objective:** Verify that the `skipped-submissions.txt` file exists in the 'src/student-results' directory.
    - **Details:**
        - **Input:** The `skipped-submissions.txt` file.
        - **Expected Result:** The `skipped-submissions.txt` file exists.
    - **Failure Message:** `"The 'skipped-submissions.txt' file should be present in 'src/student-results'."`

5. **`testStudentResultsFolderExists`:**
    - **Objective:** Verify that the `student-results` directory exists in the specified path.
    - **Details:**
        - **Input:** The `student-results` directory.
        - **Expected Result:** The `student-results` directory exists.
    - **Failure Message:** `"The student-results directory should exist."`

6. **`testStudentPdfFilesExist`:**
    - **Objective:** Verify that at least one (1) PDF file exists in the `student-results` directory.
    - **Details:**
        - **Input:** The `student-results` directory.
        - **Expected Result:** At least one (1) PDF exists.
    - **Failure Message:** `"At least one PDF file should be created in the student-results directory."`

7. **`testIsPdfFile`:**
    - **Objective:** Verify that all files in the `student-results` directory are PDF files (i.e., have a `.pdf` extension).
    - **Details:**
        - **Input:** The files in the `student-results` directory.
        - **Expected Result:** All files have a `.pdf` extension.
    - **Failure Message:** `"The generated file should have a .pdf extension."`

8. **`testStudentPdfFilesAreNotEmpty`:**
    - **Objective:** Verify that the generated PDF files in the 'student-results' directory are not empty.
    - **Details:**
        - **Input:** The files in the `student-results` directory.
        - **Expected Result:** The files are not empty.
    - **Failure Message:** `"The generated PDF file should not be empty."`

## Submission Tests

### ChatBotGenerator

package testclasses;

import java.lang.reflect.Method;
import java.lang.reflect.Modifier;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertTrue;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import proxy.ChatBotGeneratorProxy;
import proxy.service.ChatBotGeneratorService;

/**

- Test suite for {@link ChatBotGeneratorProxy} which implements
- {@link ChatBotGeneratorService}.
- <p>
- This test suite contains 10 tests, comprising 7 functionality tests and 3
- structural tests. It is designed to verify the correct behavior and structure
- of the {@code ChatBotGenerator} class within the proxy environment.
- <ul>
- <li><a href=https://github.com/JaleneA>jalenearmstrong</a> is responsible for
- functionality tests and a modified structural test for proxy
- environment.</li>
- <li><a href=https://github.com/ronaldowalker/>ronaldowalker</a> is
- responsible for structural tests.</li>
- </ul>
-
- @author jalenearmstrong
- @author ronaldowalker
- @see ChatBotGeneratorProxy
- @see ChatBotGeneratorService
 */
public class ChatBotGeneratorTest {

    // -- CLASS VARIABLES --
    private static ChatBotGeneratorService chatBotGenerator;

    // -- BUSINESS LOGIC METHODS --
    /**
  - Setup method to initialize the {@link ChatBotGeneratorProxy} before each
  - test.
     */
    @BeforeEach
    public void setUp() {
        chatBotGenerator = new ChatBotGeneratorProxy();
    }

    // -- STRUCTURAL TESTS --
    /**
  - Tests if the method 'generateChatBotLLM' exists in the
  - {@link ChatBotGeneratorProxy} class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testGenerateChatBotLLMMethodExists() {
        try {
            Method method = chatBotGenerator.getClass().getDeclaredMethod("generateChatBotLLM", int.class);
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'generateChatBotLLM' with int parameter not found in ChatBotGenerator Class.");
        }
    }

    /**
  - Tests if the 'generateChatBotLLM' method is public in the
  - {@link ChatBotGeneratorProxy} class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testGenerateChatBotLLMIsPublic() {
        try {
            Method method = chatBotGenerator.getClass().getDeclaredMethod("generateChatBotLLM", int.class);
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'generateChatBotLLM' method should be public in the ChatBotGenerator class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Field 'generateChatBotLLM' should exist in the ChatBotGenerator class", e);
        }
    }

    /**
  - Tests if the 'generateChatBotLLM' method returns a String in the
  - {@link ChatBotGeneratorProxy} class.
  -
  - @throws AssertionError if the method does not return a String.
     */
    @Test
    public void testGenerateChatBotLLMReturnString() {
        try {
            Method method = chatBotGenerator.getClass().getDeclaredMethod("generateChatBotLLM", int.class);
            assertEquals(String.class, method.getReturnType(),
                    "The 'generateChatBotLLM' method should return a String");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'generateChatBotLLM' should exist in the ChatBotGenerator class", e);
        }
    }

    // -- FUNCTIONALITY TESTS --
    /**
  - Tests the default behavior of 'generateChatBotLLM' with LLM code 0, which
  - should return "ChatGPT-3.5".
     */
    @Test
    public void testGenerateChatBotLLMDefault() {
        String expected = "ChatGPT-3.5";
        String actual = chatBotGenerator.generateChatBotLLM(0);
        assertEquals(expected, actual, "Expected default bot name for LLM code 0.");
    }

    /**
  - Tests the behavior of 'generateChatBotLLM' with LLM code 1, which should
  - return "LLaMa".
     */
    @Test
    public void testGenerateChatBotLLMLLaMa() {
        String expected = "LLaMa";
        String actual = chatBotGenerator.generateChatBotLLM(1);
        assertEquals(expected, actual, "Expected 'LLaMa' for LLM code 1.");
    }

    /**
  - Tests the behavior of 'generateChatBotLLM' with LLM code 2, which should
  - return "Mistral7B".
     */
    @Test
    public void testGenerateChatBotLLMMistral7B() {
        String expected = "Mistral7B";
        String actual = chatBotGenerator.generateChatBotLLM(2);
        assertEquals(expected, actual, "Expected 'Mistral7B' for LLM code 2.");
    }

    /**
  - Tests the behavior of 'generateChatBotLLM' with LLM code 3, which should
  - return "Bard".
     */
    @Test
    public void testGenerateChatBotLLMBard() {
        String expected = "Bard";
        String actual = chatBotGenerator.generateChatBotLLM(3);
        assertEquals(expected, actual, "Expected 'Bard' for LLM code 3.");
    }

    /**
  - Tests the behavior of 'generateChatBotLLM' with LLM code 4, which should
  - return "Claude".
     */
    @Test
    public void testGenerateChatBotLLMClaude() {
        String expected = "Claude";
        String actual = chatBotGenerator.generateChatBotLLM(4);
        assertEquals(expected, actual, "Expected 'Claude' for LLM code 4.");
    }

    /**
  - Tests the behavior of 'generateChatBotLLM' with LLM code 5, which should
  - return "Solar".
     */
    @Test
    public void testGenerateChatBotLLMSolar() {
        String expected = "Solar";
        String actual = chatBotGenerator.generateChatBotLLM(5);
        assertEquals(expected, actual, "Expected 'Solar' for LLM code 5.");
    }

    /**
  - Tests the behavior of 'generateChatBotLLM' with an invalid LLM code,
  - which should return the default value "ChatGPT-3.5".
     */
    @Test
    public void testGenerateChatBotLLMInvalidCode() {
        String expected = "ChatGPT-3.5";
        String actual = chatBotGenerator.generateChatBotLLM(-1);
        assertEquals(expected, actual, "Expected default bot name for an invalid LLM code.");
    }
}

### ChatBotPlatform

package testclasses;

import java.lang.reflect.Constructor;
import java.lang.reflect.Method;
import java.lang.reflect.Modifier;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertTrue;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import proxy.ChatBotPlatformProxy;
import proxy.service.ChatBotPlatformService;

/**

- Test suite for {@link ChatBotPlatformProxy} which implements
- {@link ChatBotPlatformService}.
- <p>
- This test suite contains 14 tests, consisting of 3 functionality tests and 11
- structural tests. It is designed to verify the correct behavior and structure
- of the {@code ChatBotPlatform} class within the proxy environment.
- <ul>
- <li><a href=https://github.com/JaleneA>jalenearmstrong</a> is responsible for
- functionality tests and a modified structural test for proxy
- environment.</li>
- <li><a href=https://github.com/ronaldowalker/>ronaldowalker</a> is
- responsible for structural tests.</li>
- </ul>
-
- @author jalenearmstrong
- @author ronaldowalker
- @see ChatBotPlatformProxy
- @see ChatBotPlatformService
 */
public class ChatBotPlatformTest {

    // -- INSTANCE VARIABLES --
    private ChatBotPlatformService chatBotPlatform;

    // -- BUSINESS LOGIC METHODS --
    /**
  - Setup method to initialize the {@link ChatBotPlatformProxy} before each
  - test.
     */
    @BeforeEach
    public void setUp() {
        chatBotPlatform = new ChatBotPlatformProxy();
    }

    // -- STRUCTURAL TESTS --
    /**
  - Tests if the constructor 'ChatBotPlatform()' exists in the
  - {@code ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testChatBotPlatformConstructorExists() {
        try {
            Constructor<?> constructor = chatBotPlatform.getClass().getDeclaredConstructor();
            assertNotNull(constructor);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Constructor 'ChatBotPlatform()' does not exist in the ChatBotPlatform class");
        }
    }

    /**
  - Tests if the constructor 'ChatBotPlatform()' is public in the
  - {@link ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testChatBotPlatformConstructorIsPublic() {
        try {
            Constructor<?> constructor = chatBotPlatform.getClass().getDeclaredConstructor();
            assertTrue(Modifier.isPublic(constructor.getModifiers()),
                    "The 'ChatBotPlatform' constructor should be public in the ChatBotPlatform class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Constructor 'ChatBotPlatform()' does not exist in the ChatBotPlatform class", e);
        }
    }

    /**
  - Tests if the 'addChatBot' method exists in the
  - {@link ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method does not exist
     */
    @Test
    public void testAddChatBotMethodExists() {
        try {
            Method method = chatBotPlatform.getClass().getDeclaredMethod("addChatBot", int.class);
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'addChatBot' not found in ChatBotPlatform Class.");
        }
    }

    /**
  - Tests if the 'addChatBot' method is public in the
  - {@link ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testAddChatBotIsPublic() {
        try {
            Method method = chatBotPlatform.getClass().getDeclaredMethod("addChatBot", int.class);
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'addChatBot' method should be public in the ChatBotPlatform class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'addChatBot' should exist in the ChatBotPlatform class", e);
        }
    }

    /**
  - Tests if the 'addChatBot' method returns a boolean in the
  - {@link ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method does not return a boolean.
     */
    @Test
    public void testAddChatBotReturnBoolean() {
        try {
            Method method = chatBotPlatform.getClass().getDeclaredMethod("addChatBot", int.class);
            assertEquals(boolean.class, method.getReturnType(),
                    "The 'addChatBot' method should return a boolean");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'addChatBot' should exist in the ChatBotPlatform class", e);
        }
    }

    /**
  - Tests if the 'getChatBotList' method exists in the
  - {@link ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testGetChatBotListMethodExists() {
        try {
            Method method = chatBotPlatform.getClass().getDeclaredMethod("getChatBotList");
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getChatBotList' not found in ChatBotPlatform Class.");
        }
    }

    /**
  - Tests if the 'getChatBotList' method is public in the
  - {@link ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testGetChatBotListIsPublic() {
        try {
            Method method = chatBotPlatform.getClass().getDeclaredMethod("getChatBotList");
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'getChatBotList' method should be public in the ChatBotPlatform class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getChatBotList' should exist in the ChatBotPlatform class", e);
        }
    }

    /**
  - Tests if the 'getChatBotList' method returns a String in the
  - {@link ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method does not return a String.
     */
    @Test
    public void testGetChatBotListReturnString() {
        try {
            Method method = chatBotPlatform.getClass().getDeclaredMethod("getChatBotList");
            assertEquals(String.class, method.getReturnType(),
                    "The 'getChatBotList' method should return a string");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getChatBotList' should exist in the ChatBotPlatform class", e);
        }
    }

    /**
  - Tests if the 'interactWithBot' method exists in the
  - {@link ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testInteractWithBotMethodExists() {
        try {
            Method method = chatBotPlatform.getClass().getDeclaredMethod("interactWithBot", int.class, String.class);
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'interactWithBot' not found in ChatBotPlatform Class.");
        }
    }

    /**
  - Tests if the 'interactWithBot' method is public in the
  - {@link ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testInteractWithBotIsPublic() {
        try {
            Method method = chatBotPlatform.getClass().getDeclaredMethod("interactWithBot", int.class, String.class);
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'interactWithBot' method should be public in the ChatBotPlatform class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'interactWithBot' should exist in the ChatBotPlatform class", e);
        }
    }

    /**
  - Tests if the 'interactWithBot' method returns a String in the
  - {@link ChatBotPlatformProxy} class.
  -
  - @throws AssertionError if the method does not return a String.
     */
    @Test
    public void testInteractWithBotReturnString() {
        try {
            Method method = chatBotPlatform.getClass().getDeclaredMethod("interactWithBot", int.class, String.class);
            assertEquals(String.class, method.getReturnType(),
                    "The 'interactWithBot' method should return a string");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'interactWithBot' should exist in the ChatBotPlatform class", e);
        }
    }

    // -- FUNCTIONALITY TESTS --
    /**
  - Tests the behavior of 'getChatBotList' method after adding chatbots with
  - codes 1 and 2.
     */
    @Test
    public void testGetChatBotList() {
        chatBotPlatform.addChatBot(1);
        chatBotPlatform.addChatBot(2);

        String chatBotList = chatBotPlatform.getChatBotList();

        assertNotNull(chatBotList, "ChatBot list should not be null.");
        assertTrue(chatBotList.contains("Your ChatBots"), "ChatBot list should contain 'Your ChatBots' header.");
    }

    /**
  - Tests the interaction with a valid bot after it has been added to the
  - platform.
     */
    @Test
    public void testInteractWithValidBot() {
        chatBotPlatform.addChatBot(1);
        String response = chatBotPlatform.interactWithBot(0, "Hello");
        assertNotNull(response, "Response should not be null");
    }

    /**
  - Tests the interaction with an invalid bot, expecting an error message.
     */
    @Test
    public void testInteractWithInvalidBot() {
        String response = chatBotPlatform.interactWithBot(0, "Hello");
        assertEquals("Incorrect Bot Number (0) Selected. Try Again.", response, "Should indicate invalid bot number.");
    }
}

### ChatBotSimulation

package testclasses;

import java.lang.reflect.Method;
import java.lang.reflect.Modifier;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertTrue;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import proxy.ChatBotSimulationProxy;
import proxy.service.ChatBotSimulationService;

/**

- Test suite for {@link ChatBotSimulationProxy} which implements
- {@link ChatBotSimulationService}.
- <p>
- This test suite contains 4 structural tests to validate the correct structure
- and behavior of the {@code ChatBotSimulation} class within the proxy
- environment.
- <ul>
- <li><a href=https://github.com/JaleneA>jalenearmstrong</a> is responsible for
- the modified structural test for proxy environment.</li>
- <li><a href=https://github.com/ronaldowalker/>ronaldowalker</a> is
- responsible for structural tests.</li>
- </ul>
-
- @author jalenearmstrong
- @author ronaldowalker
- @see ChatBotSimulationProxy
- @see ChatBotSimulationService
 */
public class ChatBotSimulationTest {

    // -- CLASS VARIABLES --
    private static ChatBotSimulationService chatBotSimulation;

    // -- BUSINESS LOGIC METHODS --
    /**
  - Setup method to initialize the {@link ChatBotSimulationProxy} and call
  - the main method before each test.
     */
    @BeforeEach
    public void setUp() {
        chatBotSimulation = new ChatBotSimulationProxy();
        chatBotSimulation.main();
    }

    // -- STRUCTURAL TESTS --
    /**
  - Tests if the 'main' method exists in the {@code ChatBotSimulation} class.
  -
  - @throws AssertionError is the method does not exist.
     */
    @Test
    public void testMainMethodExists() {
        try {
            Class<?> chatBotSimulationClass = ((ChatBotSimulationProxy) chatBotSimulation).getChatBotSimulationClass();
            Method method = chatBotSimulationClass.getDeclaredMethod("main", String[].class);
            assertNotNull(method, "The 'main' method should exist in ChatBotSimulation class.");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'main' not found in ChatBotSimulation Class.", e);
        }
    }

    /**
  - Tests if the 'main' method is public in the {@code ChatBotSimulation}
  - class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testMainIsPublic() {
        try {
            Class<?> chatBotSimulationClass = ((ChatBotSimulationProxy) chatBotSimulation).getChatBotSimulationClass();
            Method method = chatBotSimulationClass.getDeclaredMethod("main", String[].class);
            assertTrue(Modifier.isPublic(method.getModifiers()), "The 'main' method should be public in ChatBotSimulation.");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'main' not found in ChatBotSimulation Class.", e);
        }
    }

    /**
  - Tests if the 'main' method is static in the {@code ChatBotSimulation}
  - class.
  -
  - @throws AssertionError if the method is not static.
     */
    @Test
    public void testMainIsStatic() {
        try {
            Class<?> chatBotSimulationClass = ((ChatBotSimulationProxy) chatBotSimulation).getChatBotSimulationClass();
            Method method = chatBotSimulationClass.getDeclaredMethod("main", String[].class);
            assertTrue(Modifier.isStatic(method.getModifiers()), "The 'main' method should be static in ChatBotSimulation.");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'main' not found in ChatBotSimulation Class.", e);
        }
    }

    /**
  - Tests if the 'main' method returns void in the {@code ChatBotSimulation}
  - class.
  -
  - @throws AssertionError if the method does not return void.
     */
    @Test
    public void testMainReturnsVoid() {
        try {
            Class<?> chatBotSimulationClass = ((ChatBotSimulationProxy) chatBotSimulation).getChatBotSimulationClass();
            Method method = chatBotSimulationClass.getDeclaredMethod("main", String[].class);
            assertEquals(void.class, method.getReturnType(), "The 'main' method should return void in ChatBotSimulation.");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'main' not found in ChatBotSimulation Class.", e);
        }
    }
}

### ChatBot

package testclasses;

import java.lang.reflect.Constructor;
import java.lang.reflect.Field;
import java.lang.reflect.Method;
import java.lang.reflect.Modifier;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertTrue;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import proxy.ChatBotGeneratorProxy;
import proxy.ChatBotProxy;
import proxy.service.ChatBotService;

/**

- Test suite for {@link ChatBotProxy} which implements {@link ChatBotService}.
- <p>
- This test suite contains 41 tests, comprising 8 functionality tests and 33
- structural tests. It is designed to verify the correct behavior and structure
- of the {@code ChatBot} class within the proxy environment.
- <ul>
- <li><a href=https://github.com/JaleneA>jalenearmstrong</a> is responsible for
- functionality tests and a modified structural test for proxy
- environment.</li>
- <li><a href=https://github.com/ronaldowalker/>ronaldowalker</a> is
- responsible for structural tests.</li>
- </ul>
-
- @author jalenearmstrong
- @author ronaldowalker
- @see ChatBotProxy
- @see ChatBotService
 */
public class ChatBotTest {

    // -- INSTANCE VARIABLES --
    /**
  - The default ChatBot instance used for testing.
     */
    private ChatBotService chatBotDefault;
    /**
  - The custom ChatBot instance used for testing.
     */
    private ChatBotService chatBotCustom;

    // -- BUSINESS LOGIC METHODS --
    /**
  - Setup method to initialize the {@link ChatBotGeneratorProxy} instances
  - for both the default and custom ChatBot instances before each test.
     */
    @BeforeEach
    public void setUp() {
        chatBotCustom = new ChatBotProxy(1);
        chatBotDefault = new ChatBotProxy(0);
    }

    // -- STRUCTURAL TESTS --
    /**
  - Verifies that the 'numResponsesGenerated' field exists in the ChatBot
  - class.
  -
  - @throws AssertionError if the field does not exist.
     */
    @Test
    public void testAttributeNumResponsesGeneratedExists() {
        try {
            Field field = chatBotDefault.getClass().getDeclaredField("numResponsesGenerated");
            assertNotNull(field);
        } catch (NoSuchFieldException e) {
            throw new AssertionError("Attribute 'numResponsesGenerated' does not exist in the ChatBot class");
        }
    }

    /**
  - Verifies that the 'numResponsesGenerated' field is of type int.
  -
  - @throws AssertionError if the field's type is not int.
     */
    @Test
    public void testNumResponsesGeneratedIsInt() {
        try {
            Field field = chatBotDefault.getClass().getDeclaredField("numResponsesGenerated");
            assertEquals(int.class, field.getType(),
                    "The 'numResponsesGenerated' attribute should be of type int");
        } catch (NoSuchFieldException e) {
            throw new AssertionError("Attribute 'numResponsesGenerated' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'numResponsesGenerated' field is private in the ChatBot
  - class.
  -
  - @throws AssertionError if the field is not private.
     */
    @Test
    public void testNumResponsesGeneratedIsPrivate() {
        try {
            Field field = chatBotDefault.getClass().getDeclaredField("numResponsesGenerated");
            assertTrue(Modifier.isPrivate(field.getModifiers()),
                    "The 'numResponsesGenerated' field should be private in the ChatBot class");
        } catch (NoSuchFieldException e) {
            throw new AssertionError("Field 'numResponsesGenerated' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'messageNumber' field exists in the ChatBot class.
  -
  - @throws AssertionError if the field does not exist.
     */
    @Test
    public void testAttributemessageNumberExists() {
        try {
            Field field = chatBotDefault.getClass().getDeclaredField("messageNumber");
            assertNotNull(field);
        } catch (NoSuchFieldException e) {
            throw new AssertionError("Attribute 'messageNumber' does not exist in the ChatBot class");
        }
    }

    /**
  - Verifies that the 'messageNumber' field is of type int.
  -
  - @throws AssertionError if the field's type is not int.
     */
    @Test
    public void testmessageNumberIsInt() {
        try {
            Field field = chatBotDefault.getClass().getDeclaredField("messageNumber");
            assertEquals(int.class, field.getType(),
                    "The 'messageNumber' attribute should be of type int");
        } catch (NoSuchFieldException e) {
            throw new AssertionError("Attribute 'messageNumber' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the default constructor of the ChatBot class exists.
  -
  - @throws AssertionError if the constructor does not exist.
     */
    @Test
    public void testDefaultChatBotConstructorExists() {
        try {
            Constructor<?> defaultConstructor = chatBotDefault.getClass().getDeclaredConstructor();
            assertNotNull(defaultConstructor);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("default constructor 'ChatBot()' does not exist in the ChatBot class");
        }
    }

    /**
  - Verifies that the default constructor of the ChatBot class is public.
  -
  - @throws AssertionError if the constructor is not public.
     */
    @Test
    public void testDefaultChatBotConstructorIsPublic() {
        try {
            Constructor<?> defaultConstructor = chatBotDefault.getClass().getDeclaredConstructor();
            assertTrue(Modifier.isPublic(defaultConstructor.getModifiers()),
                    "The 'ChatBot' constructor should be public in the ChatBot class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("default constructor 'ChatBot()' does not exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the overloaded constructor of the ChatBot class exists.
  -
  - @throws AssertionError if the constructor does not exist.
     */
    @Test
    public void testOverloadhatBotConstructorExists() {
        try {
            Constructor<?> defaultConstructor = chatBotDefault.getClass().getDeclaredConstructor(int.class);
            assertNotNull(defaultConstructor);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("overload constructor 'ChatBot(int)' does not exist in the ChatBot class");
        }
    }

    /**
  - Verifies that the overloaded constructor of the ChatBot class is public.
  -
  - @throws AssertionError if the constructor is not public.
     */
    @Test
    public void testOverloadhatBotConstructorIsPublic() {

        try {
            Constructor<?> defaultConstructor = chatBotDefault.getClass().getDeclaredConstructor();
            assertTrue(Modifier.isPublic(defaultConstructor.getModifiers()),
                    "The 'ChatBot' overload constructor should be public in the ChatBot class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("overload constructor 'ChatBot()' does not exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'getChatBotName' method exists in the ChatBot class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testGetChatBotNameMethodExists() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getChatBotName");
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getChatBotName' not found in ChatBot Class.");
        }
    }

    /**
  - Verifies that the 'getChatBotName' method is public in the ChatBot class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testGetChatBotNameIsPublic() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getChatBotName");
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'getChatBotName' method should be public in the ChatBot class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getChatBotName' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'getChatBotName' method returns a String in the ChatBot
  - class.
  -
  - @throws AssertionError if the return type is not String.
     */
    @Test
    public void testGetChatBotNameReturnString() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getChatBotName");
            assertEquals(String.class, method.getReturnType(),
                    "The 'getChatBotName' method should return a String");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getChatBotName' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'getNumResponsesGenerated' method exists in the ChatBot
  - class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testGetNumResponsesGeneratedMethodExists() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getNumResponsesGenerated");
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getNumResponsesGenerated' not found in ChatBot Class.");
        }
    }

    /**
  - Verifies that the 'getNumResponsesGenerated' method is public in the
  - ChatBot class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testGetNumResponsesGeneratedIsPublic() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getNumResponsesGenerated");
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'getNumResponsesGenerated' method should be public in the ChatBot class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getNumResponsesGenerated' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'getNumResponsesGenerated' method returns an int in the
  - ChatBot class.
  -
  - @throws AssertionError if the return type is not int.
     */
    @Test
    public void testGetNumResponsesGeneratedReturnInt() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getNumResponsesGenerated");
            assertEquals(int.class, method.getReturnType(),
                    "The 'getNumResponsesGenerated' method should return an int");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getNumResponsesGenerated' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'getTotalNumResponsesGenerated' method exists in the
  - ChatBot class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testGetTotalNumResponsesGeneratedMethodExists() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getTotalNumResponsesGenerated");
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getTotalNumResponsesGenerated' not found in ChatBot Class.");
        }
    }

    /**
  - Verifies that the 'getTotalNumResponsesGenerated' method returns an int
  - in the ChatBot class.
  -
  - @throws AssertionError if the return type is not int.
     */
    @Test
    public void testGetTotalNumResponsesGeneratedReturnInt() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getTotalNumResponsesGenerated");
            assertEquals(int.class, method.getReturnType(),
                    "The 'getTotalNumResponsesGenerated' method should return an int");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getTotalNumResponsesGenerated' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'getTotalNumResponsesGenerated' method is public in the
  - ChatBot class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testGetTotalNumResponsesGeneratedIsPublic() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getTotalNumResponsesGenerated");
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'getTotalNumResponsesGenerated' method should be public in the ChatBot class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getTotalNumResponsesGenerated' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'getTotalNumMessagesRemaining' method exists in the
  - ChatBot class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testGetTotalNumMessagesRemainingMethodExists() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getTotalNumMessagesRemaining");
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getTotalNumMessagesRemaining' not found in ChatBot Class.");
        }
    }

    /**
  - Verifies that the 'getTotalNumMessagesRemaining' method returns an int in
  - the ChatBot class.
  -
  - @throws AssertionError if the return type is not int.
     */
    @Test
    public void testGetTotalNumMessagesRemainingReturnInt() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getTotalNumMessagesRemaining");
            assertEquals(int.class, method.getReturnType(),
                    "The 'getTotalNumMessagesRemaining' method should return an Int");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getTotalNumMessagesRemaining' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'getTotalNumMessagesRemaining' method is public in the
  - ChatBot class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testGetTotalNumMessagesRemainingIsPublic() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("getTotalNumMessagesRemaining");
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'getTotalNumMessagesRemaining' method should be public in the ChatBot class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'getTotalNumMessagesRemaining' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'limitReached' method exists in the ChatBot class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testLimitReachedMethodExists() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("limitReached");
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'limitReached' not found in ChatBot Class.");
        }
    }

    /**
  - Verifies that the 'limitReached' method returns a boolean in the ChatBot
  - class.
  -
  - @throws AssertionError if the return type is not boolean.
     */
    @Test
    public void testLimitReachedReturnBoolean() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("limitReached");
            assertEquals(boolean.class, method.getReturnType(),
                    "The 'limitReached' method should return a boolean");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'limitReached' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'limitReached' method is public in the ChatBot class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testLimitReachedIsPublic() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("limitReached");
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'limitReached' method should be public in the ChatBot class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'limitReached' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'generateResponse' method exists in the ChatBot class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testGenerateResponseMethodExists() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("generateResponse");
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'generateResponse' not found in ChatBot Class.");
        }
    }

    /**
  - Verifies that the 'generateResponse' method returns a String in the
  - ChatBot class.
  -
  - @throws AssertionError if the return type is not String.
     */
    @Test
    public void testGenerateResponseReturnString() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("generateResponse");
            assertEquals(String.class, method.getReturnType(),
                    "The 'generateResponse' method should return a boolean");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'generateResponse' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'generateResponse' method is public in the ChatBot
  - class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testGenerateResponseIsPublic() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("generateResponse");
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'generateResponse' method should be public in the ChatBot class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'generateResponse' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'prompt' method exists in the ChatBot class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testPromptMethodExists() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("prompt", String.class);
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'prompt' not found in ChatBot Class.");
        }
    }

    /**
  - Verifies that the 'prompt' method returns a String in the ChatBot class.
  -
  - @throws AssertionError if the return type is not String.
     */
    @Test
    public void testPromptReturnString() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("prompt", String.class);
            assertEquals(String.class, method.getReturnType(),
                    "The 'prompt' method should return a boolean");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'prompt' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'prompt' method is public in the ChatBot class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testPromptIsPublic() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("prompt", String.class);
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'prompt' method should be public in the ChatBot class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'prompt' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'toString' method exists in the ChatBot class.
  -
  - @throws AssertionError if the method does not exist.
     */
    @Test
    public void testToStringMethodExists() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("toString");
            assertNotNull(method);
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'toString' not found in ChatBot Class.");
        }
    }

    /**
  - Verifies that the 'toString' method returns a String in the ChatBot
  - class.
  -
  - @throws AssertionError if the return type is not String.
     */
    @Test
    public void testToStringReturnString() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("toString");
            assertEquals(String.class, method.getReturnType(),
                    "The 'toString' method should return a boolean");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'toString' should exist in the ChatBot class", e);
        }
    }

    /**
  - Verifies that the 'toString' method is public in the ChatBot class.
  -
  - @throws AssertionError if the method is not public.
     */
    @Test
    public void testToStringIsPublic() {
        try {
            Method method = chatBotDefault.getClass().getDeclaredMethod("toString");
            assertTrue(Modifier.isPublic(method.getModifiers()),
                    "The 'toString' method should be public in the ChatBot class");
        } catch (NoSuchMethodException e) {
            throw new AssertionError("Method 'toString' should exist in the ChatBot class", e);
        }
    }

    // -- FUNCTIONALITY TESTS --
    /**
  - Verifies that the default constructor initializes the ChatBot name
  - properly.
     */
    @Test
    public void testConstructorDefault() {
        assertNotNull(chatBotDefault.getChatBotName(), "ChatBot name should be initialized.");
        assertFalse(chatBotDefault.getChatBotName().isEmpty(), "ChatBot name should not be empty.");
    }

    /**
  - Verifies that the custom constructor initializes the ChatBot name
  - properly with a custom LLM code.
     */
    @Test
    public void testConstructorCustom() {
        assertNotNull(chatBotCustom.getChatBotName(), "ChatBot name should be initialized with custom LLM code.");
        assertFalse(chatBotCustom.getChatBotName().isEmpty(), "ChatBot name should not be empty.");
    }

    /**
  - Verifies that the 'getChatBotName' method returns the expected ChatBot
  - name.
     */
    @Test
    public void testGetChatBotName() {
        assertTrue(chatBotDefault.getChatBotName().matches("ChatGPT-3.5"), "ChatBot name should be ChatGPT-3.5.");
    }

    /**
  - Verifies that the 'getNumResponsesGenerated' method returns 0 initially
  - for the default ChatBot.
     */
    @Test
    public void testGetNumResponsesGeneratedInitiallyZero() {
        assertEquals(0, chatBotDefault.getNumResponsesGenerated(), "Number of responses generated should be zero initially.");
    }

    /**
  - Verifies that the static message limit is set to 10 for the default
  - ChatBot.
     */
    @Test
    public void testStaticMessageLimit() {
        assertEquals(10, chatBotDefault.getMessageLimit(), "Total message limit should be 10.");
    }

    /**
  - Verifies that the 'limitReached' method correctly identifies when the
  - message limit has been reached.
     */
    @Test
    public void testLimitReached() {
        for (int i = 0; i < 10; i++) {
            chatBotDefault.prompt("Test message");
        }
        assertTrue(chatBotDefault.limitReached(), "Limit should be reached after 10 messages.");
    }

    /**
  - Verifies that the ChatBot returns the correct message when the limit is
  - reached.
     */
    @Test
    public void testPromptLimitReachedMessage() {
        for (int i = 0; i < 10; i++) {
            chatBotDefault.prompt("Test message");
        }
        String response = chatBotDefault.prompt("One more message");
        assertEquals("Daily Limit Reached. Wait 24 hours to resume chatbot usage.", response, "After reaching limit, chatbot should return limit reached message.");
    }

    /**
  - Verifies that the 'toString' method returns the correct string
  - representation of the ChatBot.
     */
    @Test
    public void testToString() {
        String expectedName = chatBotCustom.getChatBotName();
        int expectedNumResponses = chatBotCustom.getNumResponsesGenerated();
        String expectedOutput = "ChatBot Name: " + expectedName + "     "
                + "Number Messages Used: " + expectedNumResponses + "\n";
        String output = chatBotCustom.toString();
        assertEquals(expectedOutput, output, "toString output should match the expected format.");
    }
}
