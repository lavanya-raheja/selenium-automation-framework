# Selenium Automation Framework (Java)

A scalable UI test automation framework built using Selenium WebDriver, Java, TestNG, and Maven.

This project focuses on reusable components, maintainable test architecture, and automation best practices using the Page Object Model (POM).

---

## Tech Stack

- Java
- Selenium WebDriver
- TestNG
- Maven

---

## Framework Features

- Page Object Model (POM)
- Reusable Base Test setup
- Modular test structure
- Scalable folder organization
- Maven dependency management
- Clean and maintainable code structure

---

## Project Structure

```plaintext
src
├── main/java
│   └── pages
│       ├── HomePage.java
│       ├── LoginPage.java
│       ├── HoversPage.java
│       └── DropdownPage.java
│
├── test/java
│   ├── base
│   │   └── BaseTests.java
│   │
│   ├── login
│   │   └── LoginTests.java
│   │
│   ├── hovers
│   │   └── HoversTests.java
│   │
│   └── dropdown
│       └── DropdownTests.java
```

---

## Current Test Coverage

### Login Module
- Valid login verification
- Secure area validation

### Dropdown Module
- Dropdown selection validation

### Hovers Module
- Mouse hover interaction testing

---

## Future Enhancements

- Explicit Wait Utilities
- Retry Analyzer
- Screenshot Capture on Failure
- Extent Reports
- WebDriverManager Integration
- Parallel Execution
- CI/CD Integration with GitHub Actions
- Cross-browser Testing Support

---

## How to Run

```bash
mvn test
```

---

## Objective

This repository is part of my transition from Manual Testing to Automation Engineering, focusing on building scalable automation frameworks and strengthening software engineering fundamentals.

---

## Author

Lavanya Raheja
