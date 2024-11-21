# Testing and Evaluation

## Project Tests

### SystemEvaluation.java

The [SystemEvaluation](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/test/java/SystemEvaluation.java) class contains eight (8) tests to validate the structure, existence, and integrity of files and directories related to student submissions and results. These tests ensure that the project complies with its expected file organization and content requirements.

Tests were written by [@jalenearmstrong](https://github.com/JaleneA)

1. **`testNoSubmissionsFolderExists()`:**
    - **Objective:** Verify that the `submissions` folder does not exist in the root directory.
    - **Details:**
        - **Input:** The `submissions` folder.
        - **Expected Result:** The `submissions` folder does not exist.
    - **Failure Message:** `"The 'submissions' folder should not exist in the root directory."`

2. **`testNoStudentsFolderExists()`:**
    - **Objective:** Verify that the `students` folder does not exist in the root directory.
    - **Details:**
        - **Input:** The `students` folder.
        - **Expected Result:** The `students` folder does not exist.
    - **Failure Message:** `"The 'students' folder should not exist in the root directory."`

3. **`testIgnoreSubmissionFileExists()`:**
    - **Objective:** Verify that the `ignored-submissions.txt` file exists in the `src/student-results` directory.
    - **Details:**
        - **Input:** The `ignored-submissions.txt` file
        - **Expected Result:** The `ignored-submissions.txt` file exists.
    - **Failure Message:** `"The 'ignore-submission.txt' file should be present in 'src/student-results'."`

4. **`testSkippedSubmissionsFileExists()`:**
    - **Objective:** Verify that the `skipped-submissions.txt` file exists in the 'src/student-results' directory.
    - **Details:**
        - **Input:** The `skipped-submissions.txt` file.
        - **Expected Result:** The `skipped-submissions.txt` file exists.
    - **Failure Message:** `"The 'skipped-submissions.txt' file should be present in 'src/student-results'."`

5. **`testStudentResultsFolderExists()`:**
    - **Objective:** Verify that the `student-results` directory exists in the specified path.
    - **Details:**
        - **Input:** The `student-results` directory.
        - **Expected Result:** The `student-results` directory exists.
    - **Failure Message:** `"The student-results directory should exist."`

6. **`testStudentPdfFilesExist()`:**
    - **Objective:** Verify that at least one (1) PDF file exists in the `student-results` directory.
    - **Details:**
        - **Input:** The `student-results` directory.
        - **Expected Result:** At least one (1) PDF exists.
    - **Failure Message:** `"At least one PDF file should be created in the student-results directory."`

7. **`testIsPdfFile()`:**
    - **Objective:** Verify that all files in the `student-results` directory are PDF files (i.e., have a `.pdf` extension).
    - **Details:**
        - **Input:** The files in the `student-results` directory.
        - **Expected Result:** All files have a `.pdf` extension.
    - **Failure Message:** `"The generated file should have a .pdf extension."`

8. **`testStudentPdfFilesAreNotEmpty()`:**
    - **Objective:** Verify that the generated PDF files in the 'student-results' directory are not empty.
    - **Details:**
        - **Input:** The files in the `student-results` directory.
        - **Expected Result:** The files are not empty.
    - **Failure Message:** `"The generated PDF file should not be empty."`

---

## Submission Tests

### ChatBotGeneratorTest.java

The [ChatBotGeneratorTest](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/testclasses/ChatBotGeneratorTest.java) class contains ten (10) tests, comprising 7 functionality tests and 3 structural tests. It is designed to verify the correct behaviour and structure of the [ChatBotGeneratorProxy](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/proxy/ChatBotGeneratorProxy.java) class which serves as a proxy for the [ChatBotGeneratorService](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/proxy/service/ChatBotGeneratorService.java).

- [@jalenearmstrong](https://github.com/JaleneA) is responsible for functionality tests and a modified structural test for proxy environment.
- [@ronaldowalker](https://github.com/ronaldowalker/) is responsible for structural tests.

1. **`testGenerateChatBotLLMMethodExists()`:**
    - **Objective:** Verify that the `generateChatBotLLM()` method exists in the `ChatBotGeneratorProxy` class.
    - **Details:**
        - **Input:** The `ChatBotGeneratorProxy` class.
        - **Expected Result:** The `generateChatBotLLM()` method with an `int` parameter exists.
    - **Failure Message:** `"Method 'generateChatBotLLM' with int parameter not found in ChatBotGenerator Class."`

2. **`testGenerateChatBotLLMIsPublic()`:**
    - **Objective:** Verify that the `generateChatBotLLM()` method is public in the `ChatBotGeneratorProxy` class.
    - **Details:**
        - **Input:** The `ChatBotGeneratorProxy` class.
        - **Expected Result:** The `generateChatBotLLM()` method is `public`.
    - **Failure Message:** `"The 'generateChatBotLLM' method should be public in the ChatBotGenerator class."`

3. **`testGenerateChatBotLLMReturnString()`:**
    - **Objective:** Verify that the `generateChatBotLLM` method returns a `String` in the `ChatBotGeneratorProxy` class.
    - **Details:**
        - **Input:** The `generateChatBotLLM()` method.
        - **Expected Result:** The method returns a `String`.
    - **Failure Message:** `"The 'generateChatBotLLM' method should return a String."`

4. **`testGenerateChatBotLLMDefault()`:**
    - **Objective:** Verify the default behaviour of the `generateChatBotLLM()` method with LLM code `0`.
    - **Details:**
        - **Input:** LLM code = `0`
        - **Expected Result:** Name = `"ChatGPT-3.5"`
    - **Failure Message:** `"Expected default bot name for LLM code 0."`

5. **`testGenerateChatBotLLMLLaMa()`:**
    - **Objective:** Verify the behaviour of the `generateChatBotLLM()` method with LLM code `1`.
    - **Details:**
        - **Input:** LLM code = `1`
        - **Expected Result:** Name = `"LLaMa"`
    - **Failure Message:** `"Expected 'LLaMa' for LLM code 1."`

6. **`testGenerateChatBotLLMMistral7B()`:**
    - **Objective:** Verify the behaviour of the `generateChatBotLLM()` method with LLM code `2`.
    - **Details:**
        - **Input:** LLM code = `2`
        - **Expected Result:** Name = `"Mistral7B"`
    - **Failure Message:** `"Expected 'Mistral7B' for LLM code 2."`

7. **`testGenerateChatBotLLMBard()`:**
    - **Objective:** Verify the behaviour of the `generateChatBotLLM()` method with LLM code `3`.
    - **Details:**
        - **Input:** LLM code = `3`
        - **Expected Result:** Name = `"Bard"`
    - **Failure Message:** `"Expected 'Bard' for LLM code 3."`

8. **`generateChatBotLLMClaude()`:**
    - **Objective:** Verify the behaviour of the `generateChatBotLLM()` method with LLM code `4`.
    - **Details:**
        - **Input:** LLM code = `4`
        - **Expected Result:** Name = `"Claude"`
    - **Failure Message:** `"Expected 'Claude' for LLM code 4."`

9. **`testGenerateChatBotLLMSolar()`:**
    - **Objective:** Verify the behaviour of the `generateChatBotLLM()` method with LLM code `5`.
    - **Details:**
        - **Input:** LLM code = `5`
        - **Expected Result:** Name = `"Solar"`
    - **Failure Message:** `"Expected 'Solar' for LLM code 5."`

10. **`testGenerateChatBotLLMInvalidCode()`:**
    - **Objective:** Verify the behaviour of the `generateChatBotLLM()` method with an invalid LLM code.
    - **Details:**
        - **Input:** LLM code = `-1`
        - **Expected Result:** Name = `"ChatGPT-3.5"`
    - **Failure Message:** `"Expected default bot name for an invalid LLM code."`

---

### ChatBotPlatformTest.java

The [ChatBotPlatformTest](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/testclasses/ChatBotPlatformTest.java) class contains fourteen (14) tests, comprising 11 functionality tests and 3 structural tests. It is designed to verify the correct behaviour and structure of the [ChatBotPlatformProxy](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/proxy/ChatBotPlatformProxy.java) class which serves as a proxy for the [ChatBotPlatformService](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/proxy/service/ChatBotPlatformService.java).

- [@jalenearmstrong](https://github.com/JaleneA) is responsible for functionality tests and a modified structural test for proxy environment.
- [@ronaldowalker](https://github.com/ronaldowalker/) is responsible for structural tests.

1. **`testChatBotPlatformConstructorExists()`:**
    - **Objective:** Verify the existence of the `ChatBotPlatformProxy()` constructor.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** A default constructor is present.
    - **Failure Message:** `"Constructor 'ChatBotPlatform()' does not exist in the ChatBotPlatform class."`

2. **`testChatBotPlatformConstructorIsPublic()`:**
    - **Objective:** Verify that the `ChatBotPlatformProxy()` constructor is `public`.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** Constructor is accessible with a `public` modifier.
    - **Failure Message:** `"The 'ChatBotPlatform' constructor should be public in the ChatBotPlatform class."`

3. **`testAddChatBotMethodExists()`:**
    - **Objective:** Verify the existence of the `addChatBot()` method with an `int` parameter.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** Method `addChatBot()` exists with an `int` parameter.
    - **Failure Message:** `"Method 'addChatBot' not found in ChatBotPlatform Class."`

4. **`testAddChatBotIsPublic()`:**
    - **Objective:** Verify that the `addChatBot()` method is `public`.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** Method is accessible with a `public` modifier.
    - **Failure Message:** `"The 'addChatBot' method should be public in the ChatBotPlatform class."`

5. **`testAddChatBotReturnBoolean()`:**
    - **Objective:** Verify that the `addChatBot()` method returns a `boolean`.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** Method returns a `boolean`.
    - **Failure Message:** `"The 'addChatBot' method should return a boolean."`

6. **`testGetChatBotListMethodExists()`:**
    - **Objective:** Verify the existence of the `getChatBotList()` method.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** Method `getChatBotList()` exists.
    - **Failure Message:** `"Method 'getChatBotList' not found in ChatBotPlatform Class."`

7. **`testGetChatBotListIsPublic()`:**
    - **Objective:** Verify that the method `getChatBotList()` is `public`.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** Method is accessible with a `public` modifier.
    - **Failure Message:** `"The 'getChatBotList' method should be public in the ChatBotPlatform class."`

8. **`testGetChatBotListReturnString()`:**
    - **Objective:** Verify that the `getChatBotList()` method returns a `String`.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** Method returns a `String`.
    - **Failure Message:** `"The 'getChatBotList' method should return a string."`

9. **`testInteractWithBotMethodExists()`:**
    - **Objective:** Verify the existence of the `interactWithBot()` method with `int` and `String` parameters.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** Method `interactWithBot()` exists with `int` and `String` parameters.
    - **Failure Message:** `"Method 'interactWithBot' not found in ChatBotPlatform Class."`

10. **`testInteractWithBotIsPublic()`:**
    - **Objective:** Verify that the `interactWithBot()` method is `public`.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** Method is accessible with a `public` modifier.
    - **Failure Message:** `"The 'interactWithBot' method should be public in the ChatBotPlatform class."`

11. **`testInteractWithBotReturnString()`**
    - **Objective:** Verify that the `interactWithBot()`method returns a `String`.
    - **Details:**
        - **Input:** The `ChatBotPlatformProxy` class.
        - **Expected Result:** Method returns a `String`.
    - **Failure Message:** `"The 'interactWithBot' method should return a string."`

12. **`testGetChatBotList()`**
    - **Objective:** Verify the behaviour of `getChatBotList()` after adding chatbots.
    - **Details:**
        - **Setup:** Add chatbots with codes `1` and `2` using `addChatBot()`.
        - **Input:** Call `getChatBotList()` after adding bots.
        - **Expected Result:** A non-`null` string containing ``"Your ChatBots"`` as a header.
    - **Failure Message:**
        - `"ChatBot list should not be null."`
        - `"ChatBot list should contain 'Your ChatBots' header."`

13. **`testInteractWithValidBot()`**
    - **Objective:** Verify interaction with a *valid* chatbot after adding it.
    - **Details:**
        - **Setup:** Add a bot using `addChatBot(1)`.
        - **Input:** Call `interactWithBot(0, "Hello")`.
        - **Expected Result:** A non-`null` response string.
    - **Failure Message:** `"Response should not be null."`

14. **`testInteractWithInvalidBot()`**
    - **Objective:** Verify interaction with an *invalid* chatbot.
    - **Details:**
        - **Setup:** Do not add any bots.
        - **Input:** Call `interactWithBot(0, "Hello")`.
        - **Expected Result:** Returns `"Incorrect Bot Number (0) Selected. Try Again."`
    - **Failure Message:** `"Should indicate invalid bot number."`

---

### ChatBotSimulation

The [ChatBotSimulationTest](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/testclasses/ChatBotSimulationTest.java) class contains four (4) structural tests. It is designed to verify the correct behaviour and structure of the [ChatBotSimulationProxy](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/proxy/ChatBotSimulationProxy.java) class which serves as a proxy for the [ChatBotSimulationService](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/proxy/service/ChatBotSimulationService.java).

- [@jalenearmstrong](https://github.com/JaleneA) is responsible for a modified structural test for the proxy environment.
- [@ronaldowalker](https://github.com/ronaldowalker/) is responsible for structural tests.

1. **`testMainMethodExists()`**
    - **Objective:** Verify the existence of the 'main()' method in the `ChatBotSimulation` class.
    - **Details:**
        - **Setup:** Retrieve the `ChatBotSimulation` class via the `ChatBotSimulationProxy`.
        - **Expected Result:** The `main()` method is present and declared in the class.
    - **Failure Message:** `"Method 'main' not found in ChatBotSimulation Class."`

2. **`testMainIsPublic()`**
    - **Objective:** Verify that the `main()` method is `public`.
    - **Details:**
        - **Setup:** Retrieve the `ChatBotSimulation` class via the `ChatBotSimulationProxy`.
        - **Expected Result:** The `main` method is accessible with a `public` modifier.
    - **Failure Message:** `"The 'main' method should be public in ChatBotSimulation."`

3. **`testMainIsStatic()`**
    - **Objective:** Verify that the `main()` method is `static`.
    - **Details:**
        - **Setup:** Retrieve the `ChatBotSimulation` class via the `ChatBotSimulationProxy`.
        - **Expected Result:** The `main` method is declared as `static`.
    - **Failure Message:** `"The 'main' method should be static in ChatBotSimulation."`

4. **`testMainReturnsVoid()`**
    - **Objective:** Verify that the `main()` method returns `void`.
    - **Details:**
        - **Setup:** Retrieve the `ChatBotSimulation` class via the `ChatBotSimulationProxy`.
        - **Expected Result:** The `main` method has a `void` return type.
    - **Failure Message:** `"The 'main' method should return void in ChatBotSimulation."`

---

### ChatBot

The [ChatBotTest](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/testclasses/ChatBotTest.java) class contains fourty-one (41) tests, comprising eight (8) functionality tests and thirty-three (33) structural tests. It is designed to verify the correct behaviour and structure of the [ChatBotProxy](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/proxy/ChatBotProxy.java) class which serves as a proxy for the [ChatBotService](https://github.com/JaleneA/Automated-Judge-System-Inator/blob/main/src/main/java/proxy/service/ChatBotService.java) class.

- [@jalenearmstrong](https://github.com/JaleneA) is responsible for the functionality tests and a modified structural test for the proxy environment.
- [@ronaldowalker](https://github.com/ronaldowalker/) is responsible for the structural tests.

1. **`testAttributeNumResponsesGeneratedExists()`**
    - **Objective:** Verify that the `numResponsesGenerated` field exists in the `ChatBot` class.
    - **Details:**
        - **Setup:** Retrieve the `ChatBot` class via the `ChatBotProxy`.
        - **Expected Result:** The field exists.
    - **Failure Messsage:** `"Attribute 'numResponsesGenerated' does not exist in the ChatBot class"`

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
