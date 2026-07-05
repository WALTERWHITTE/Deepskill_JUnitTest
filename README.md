# JUnit Exercises

This repository contains hands-on exercises demonstrating the fundamentals of unit testing in Java using **JUnit 5**.

## Technologies Used

- Java 21
- Maven
- JUnit 5
- IntelliJ IDEA

## Project Structure

```
src
├── main
│   └── java
└── test
    └── java
```

## Exercises

### Exercise 1 – Setting Up JUnit

Configured Maven with JUnit dependency and created the first test class.

### Exercise 2 – Writing Basic JUnit Tests

Implemented unit tests for simple Java methods.

Example:

```java
assertEquals(5, calculator.add(2, 3));
```

### Exercise 3 – Assertions in JUnit

Used different assertion methods.

```java
assertEquals(5, 2 + 3);
assertTrue(5 > 3);
assertFalse(5 < 3);
assertNull(null);
assertNotNull(new Object());
```

### Exercise 4 – Arrange-Act-Assert Pattern

Implemented tests using:

- Arrange
- Act
- Assert

Also demonstrated:

- @BeforeEach
- @AfterEach

## Run the Project

```bash
mvn test
```

## Learning Outcomes

- Configure JUnit in Maven
- Create unit tests
- Use assertions
- Apply AAA testing pattern
- Use setup and teardown methods
