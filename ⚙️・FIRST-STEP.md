## 1. Project Overview & Objectives
**Goal:** Implement the solution for the selected problem ensuring high code quality to facilitate future testing phases (Step 2 and Step 3).

* **Build Tool:** Maven
* **Methodology:** The implementation focuses on **testability** and **maintainability**, strictly following **SOLID principles** as suggested in the assignment guidelines.

## 2. Architectural Design
To ensure compliance with the requirement that **domain classes must not be coupled with the user interface**, we have adopted a Layered Architecture pattern.

### 2.1. Domain Layer (Business Logic)
This layer contains the core logic of the problem. It is isolated from any input/output mechanism.

* **Encapsulation:** All data fields are private. Access is controlled through methods to ensure encapsulation.
* **Validation:**
    * Data validation (e.g., checking for negative numbers or invalid dates) is performed at the constructor level or via setter methods to prevent the creation of invalid objects.
    * **Exception Handling:** Instead of returning error codes, the system throws specific exceptions (e.g., `IllegalArgumentException`) when invalid data (negative numbers or letters) is detected, allowing for better flow control.

### 2.2. User Interface Layer (CLI)
A command-line interface (CLI) was developed as required by the problem statement.

* **Component Responsibility:** A specific component was created to handle all keyboard inputs and screen outputs.
* **Input Handling:** Specific methods were implemented to read data types securely:
    * Integers (`readInteger`)
    * Doubles (`readDouble`)
    * Strings (`readString`)
    * Dates (`readDate`)
* **Decoupling:** This layer calls the Domain Layer but contains no business logic itself. It catches exceptions thrown by the domain and presents user-friendly messages to the user.

## 3. Implementation Process: "How we got here"

The code generation process followed these steps to ensure the solution is "easy to test":

1.  **Requirement Analysis:**
    * We identified the core method required (e.g., `isLeapYear`, `determineFare`, or `recommendActivity`).
    * We identified edge cases (negative numbers, limits) that must trigger exceptions according to the instructions.

2.  **Applying SOLID Principles:**
    * **Single Responsibility Principle (SRP):** The UI class handles I/O; the Domain class handles logic. For example, the `Date` class only calculates validity and leap years; it does not print to the console.
    * **Open/Closed Principle:** The code is designed to be extended without modification (e.g., adding new validation rules in the future without changing the UI).

3.  **Refactoring for Testability:**
    * Initial drafts focused on functionality. We then refactored to remove any `System.out.println` calls from inside the logic methods, replacing them with return values or Exceptions. This ensures the logic can be tested automatically in Step 2 and 3 without manual inspection.

## 4. Technical Details & Conventions
* **Language:** Java (implied by JUnit/Maven context).
* **Branching Strategy:** This implementation resides in the `develop` branch before being merged, ready for the Testing pairs to work on.
* **Tools:**
    * **Maven:** For dependency management and project structure.
    * **GitHub:** Used for version control and sharing with the team.

## 5. Next Steps (Handover)
This implementation is now ready for **Pair 2**, who will design the test cases based on this code structure.