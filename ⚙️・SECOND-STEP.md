# 1. First Problem

The task consists of writing and testing a method that, given an object of type date, returns whether it belongs to a leap year. If negative numbers or letters are passed, an exception indicating this situation must be thrown. Consider the possibility of performing these checks at the constructor level but use methods that ensure encapsulation.

Furthermore, complete what is necessary to include the following aspects:
* The user interface will be command-line based. Develop a component with classes and specific methods to read integers, doubles, strings, and dates from the keyboard, and to print strings and numbers to the screen.
* Use exceptions at those points in the program where it is necessary to control the program flow.
* Do not couple domain classes with the user interface (e.g., do not generate screen output in domain logic classes).

---

### 1) Write at least the pseudocode corresponding to the identified method or methods.

```java
package ISO2.Exel.Domain;

public class CustomDate {
    private int day;
    private int month;
    private int year;

    public CustomDate(int day, int month, int year) {
        setYear(year);
        setMonth(month);
        setDay(day);
    }

    private void setDay(int day) {
        if (day < 1 || day > 31) {
            throw new IllegalArgumentException("Day must be between 1 and 31");
        }
        // Simplified check, ideally should check against month/year
        this.day = day;
    }

    private void setMonth(int month) {
        if (month < 1 || month > 12) {
            throw new IllegalArgumentException("Month must be between 1 and 12");
        }
        this.month = month;
    }

    private void setYear(int year) {
        if (year < 0) {
            throw new IllegalArgumentException("Year cannot be negative");
        }
        this.year = year;
    }

    public boolean isLeapYear() {
        return (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
    }

    public int getDay() {
        return day;
    }

    public int getMonth() {
        return month;
    }

    public int getYear() {
        return year;
    }

    @Override
    public String toString() {
        return String.format("%02d/%02d/%04d", day, month, year);
    }
}
````

-----

### 2\) Identify the test units.

The test units identified for this problem correspond to the methods that encapsulate the business logic and data validation requirements specified in the problem statement:

1.  `CustomDate(int day, int month, int year)`
2.  `isLeapYear()`

-----

### 3\) Identify the variables that must be considered to test the relevant methods included in the test units.

To test the important method and the constructor validation, the following variables are considered:

  * `private int day;`
  * `private int month;`
  * `private int year;`

-----

### 4\) Identify the test values for each of the above variables.

These constitute the corresponding test cases using the three techniques discussed in theory (equivalence classes, boundary value analysis, and error guessing).

| VARIABLE | PARTITIONS (Equivalence Classes) | LIMIT (Boundary Values) | GUESS (Error Guessing) |
| :--- | :--- | :--- | :--- |
| **Day** | $(-\infty, 1) \cup [1, 31] \cup (31, +\infty)$ | 0, 1, 2<br>30, 31, 32 | MinInt, MaxInt, 1.23, "Hello", null |
| **Month** | $(-\infty, 1) \cup [1, 12] \cup (12, +\infty)$ | 0, 1, 2<br>11, 12, 13 | MinInt, MaxInt, 1.23, "Hello", null |
| **Year** | $(-\infty, 0) \cup [0, +\infty)$ | -1, 0, 1 | MinInt, MaxInt, 1.23, "Hello", null |

-----

### 5\) Calculate the maximum possible number of test cases (Combinatorial).

**Variable Analysis:**

  * **Day:** Limits (6 values) + Guesses (5 values) = **11 values**.
  * **Month:** Limits (6 values) + Guesses (5 values) = **11 values**.
  * **Year:** Limits (3 values) + Guesses (5 values) = **8 values**.

**Calculations:**

  * **Each-Use (1-wise):** We select the maximum number of values from the variable with the highest cardinality (Day and Month have 11).
      * **Result:** 11 test cases.
  * **Pair-wise (2-wise):** We calculate the product of the two variables with the highest number of values. Day (11) \* Month (11).
      * **Result:** 121 test cases.
  * **N-wise (All combinations):** We multiply the total number of values for all variables. 11 (Day) \* 11 (Month) \* 8 (Year).
      * **Result:** 968 test cases.

-----

### 6\) Define a set of test cases to fulfill each use (each value at least once).

| Case ID | Day Value | Month Value | Year Value | Expected Result |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 0 | -1 | Exception |
| 2 | 1 | 1 | 0 | Valid |
| 3 | 2 | 2 | 1 | Valid |
| 4 | 30 | 11 | MinInt | Exception |
| 5 | 31 | 12 | MaxInt | Valid |
| 6 | 32 | 13 | 1.23 | Exception |
| 7 | MinInt | MinInt | "Hello" | Exception |
| 8 | MaxInt | MaxInt | null | Exception |
| 9 | 1.23 | 1.23 | 0 | Exception |
| 10 | "Hello" | "Hello" | 1 | Exception |
| 11 | null | null | -1 | Exception |

-----

### 7\) Define test sets to achieve pairwise coverage.

*Note: Results verified using the PICT algorithm.*

| Day | Month | Year |
| :--- | :--- | :--- |
| null | 1.23 | MaxInt |
| 2 | 0 | -1 |
| 0 | MinInt | -1 |
| 1.23 | 2 | 1.23 |
| MaxInt | MinInt | null |
| 30 | 12 | MaxInt |
| null | MinInt | 0 |
| null | MaxInt | -1 |
| 0 | null | "Hello" |
| 2 | 2 | "Hello" |
| MaxInt | 0 | MaxInt |
| 0 | 11 | MaxInt |
| 1 | MaxInt | 1.23 |
| 31 | MaxInt | null |
| 1 | 11 | -1 |
| 32 | 12 | -1 |
| 0 | MaxInt | 0 |
| 30 | null | 1.23 |
| 32 | MinInt | 1.23 |
| MaxInt | "Hello" | 1.23 |
| 32 | null | 0 |
| 1 | 2 | MaxInt |
| "Hello" | 13 | MinInt |
| 30 | MaxInt | 1 |
| "Hello" | MaxInt | MaxInt |
| 31 | MinInt | MinInt |
| 30 | 13 | "Hello" |
| "Hello" | 2 | null |
| 2 | null | 1 |
| 32 | 1 | "Hello" |
| 31 | 1.23 | 1.23 |
| 1 | null | null |
| 1.23 | 0 | 1 |
| MinInt | 11 | 1.23 |
| 32 | "Hello" | null |
| 1 | 1 | 1 |
| 1 | 1.23 | 0 |
| 1 | 0 | "Hello" |
| 32 | 2 | MinInt |
| MaxInt | null | MinInt |
| 30 | 11 | null |
| MaxInt | 13 | 1 |
| 32 | 0 | 1.23 |
| 32 | 11 | 1 |
| 32 | MaxInt | MaxInt |
| 2 | 1.23 | null |
| 1.23 | MinInt | MaxInt |
| null | 2 | 1 |
| 0 | 1 | null |
| 1.23 | null | -1 |
| MinInt | 1 | MaxInt |
| 31 | 0 | 0 |
| "Hello" | 11 | "Hello" |
| 30 | "Hello" | MinInt |
| null | 1 | MinInt |
| "Hello" | 1.23 | -1 |
| 31 | 12 | 1 |
| 1.23 | 11 | MinInt |
| null | 13 | null |
| 31 | null | MaxInt |
| 32 | 1.23 | MinInt |
| 30 | 2 | 0 |
| "Hello" | MinInt | 1 |
| 2 | 11 | 0 |
| 31 | "Hello" | "Hello" |
| MinInt | 0 | null |
| MinInt | MinInt | "Hello" |
| 0 | 1.23 | 1 |
| 2 | 13 | 1.23 |
| MinInt | MaxInt | MinInt |
| 0 | "Hello" | MinInt |
| MinInt | "Hello" | -1 |
| 31 | 1 | -1 |
| 1 | 13 | MinInt |
| "Hello" | 1 | 1.23 |
| 31 | 11 | MinInt |
| 30 | 1.23 | "Hello" |
| "Hello" | 12 | 0 |
| 0 | 13 | 1.23 |
| 1.23 | 13 | 0 |
| 30 | MinInt | -1 |
| 1.23 | 1 | null |
| 2 | "Hello" | MaxInt |
| MinInt | null | 0 |
| MaxInt | 2 | -1 |
| MinInt | 12 | 1.23 |
| "Hello" | "Hello" | 1 |
| 32 | 13 | -1 |
| MaxInt | 11 | "Hello" |
| 31 | 13 | MaxInt |
| 30 | 1 | 0 |
| "Hello" | 0 | MinInt |
| 30 | 0 | MaxInt |
| 1.23 | MaxInt | "Hello" |
| MaxInt | MaxInt | 0 |
| 1 | "Hello" | 0 |
| 2 | 12 | MinInt |
| 1 | 12 | null |
| 31 | 2 | "Hello" |
| null | 0 | 1.23 |
| 2 | MinInt | MaxInt |
| MaxInt | 1.23 | "Hello" |
| 2 | 1 | 1 |
| MaxInt | 1 | 1.23 |
| MinInt | 2 | 1 |
| "Hello" | null | "Hello" |
| 1.23 | 12 | "Hello" |
| null | "Hello" | "Hello" |
| null | null | MaxInt |
| null | 12 | -1 |
| MinInt | 13 | MinInt |
| 1.23 | 1.23 | 1 |
| MaxInt | 12 | 1 |
| 2 | MaxInt | -1 |
| 1.23 | "Hello" | MinInt |
| 1 | MinInt | 1.23 |
| 0 | 0 | null |
| MinInt | 1.23 | MinInt |
| 0 | 2 | null |
| null | 11 | 0 |
| 0 | 12 | -1 |

-----

### 8\) For code sections involving decisions, propose a set of test cases to achieve decision coverage.

**1. First decision:** `if (day < 1 || day > 31)`

  * A: `day < 1`
  * B: `day > 31`

| A | B | Result (A or B) | Value Day |
| :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 32 |

**2. Second decision:** `if (month < 1 || month > 12)`

  * A: `month < 1`
  * B: `month > 12`

| A | B | Result (A or B) | Value Month |
| :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 13 |

**3. Third decision:** `if (year < 0)`

  * A: `year < 0`

| A | Result | Value Year |
| :--- | :--- | :--- |
| 0 | 0 | 0 |
| 1 | 1 | -1 |

**4. Fourth decision (Leap Year):** `return ((year % 4 == 0 && year % 100 != 0) || year % 400 == 0)`

  * A: `year % 4 == 0`
  * B: `year % 100 != 0`
  * C: `year % 400 == 0`

| A | B | C | Result | Value Year |
| :--- | :--- | :--- | :--- | :--- |
| True | False | True | True | 0 |
| False | True | False | False | 1 |

-----

### 9\) For code sections involving decisions, propose a set of test cases to achieve MC/DC coverage.

**First decision:** `if (day < 1 || day > 31)`

| A (day \< 1) | B (day \> 31) | Result | Dominant | Test Value (Day) |
| :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | A, B | 1 |
| 1 | 0 | 1 | A | 0 |
| 0 | 1 | 1 | B | 32 |

**Second decision:** `if (month < 1 || month > 12)`

| A (month \< 1) | B (month \> 12) | Result | Dominant | Test Value (Month) |
| :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | A, B | 1 |
| 1 | 0 | 1 | A | 0 |
| 0 | 1 | 1 | B | 13 |

**Third decision:** `if (year < 0)`

| A (year \< 0) | Result | Dominant | Test Value (Year) |
| :--- | :--- | :--- | :--- |
| 0 | 0 | A | 0 |
| 1 | 1 | A | -1 |

**Fourth decision:** `if ((year % 4 == 0 && year % 100 != 0) || year % 400 == 0)`

  * A: `year % 4 == 0`
  * B: `year % 100 != 0`
  * C: `year % 400 == 0`

| A | B | C | Result | Dominant | Test Value (Year) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| True | False | True | True | C | 0 |
| False | True | False | False | A | 1 |

-----

### 10\) Comment on the results regarding the number of test cases obtained.

**N-wise**
This combination covers all possible interactions between the values of all variables (968 cases). It is ideal for finding defects in critical systems, as it ensures that absolutely every combination of data types is tested. However, it is impractical due to the high number of tests, many of which are redundant for checking the core logic of the leap year.

**Each-use**
Each value of each variable is used at least once (11 cases). It is a basic strategy that guarantees minimum coverage, ensuring that every limit and every "guess" value (like null or text) is validated individually. It is useful as an initial approach for sanity testing, but insufficient to detect defects that depend on the interaction between two or more specific parameters.

**Pairwise**
It is the most efficient and effective approach for this scenario. It guarantees that all combinations of pairs are tested (121 cases), which covers the majority of defects found in real applications, particularly those related to how different data types interact. The coverage is significantly better than "each-use" with a much lower cost than "n-wise".