# Google Search Automation Using Java and Selenium

## Project Overview

The Google Search Automation project is developed using Java, Selenium WebDriver, TestNG, and Maven. The main purpose of this project is to automate Google search functionality and verify whether search results are displayed successfully.

The automation script launches the Google website in Chrome, enters a search keyword, performs the search, and validates the search results.

## Objectives

- Automate Google search functionality.
- Launch and control the Chrome browser using Selenium.
- Enter search keywords automatically.
- Verify that search results are displayed.
- Understand Selenium WebDriver automation.

## Technologies Used

- **Programming Language:** Java
- **Automation Tool:** Selenium WebDriver
- **Testing Framework:** TestNG
- **Build Tool:** Maven
- **Browser:** Google Chrome
- **IDE:** Visual Studio Code

## Project Structure

```text
GoogleSearchAutomation
│
├── pom.xml
├── README.md
└── src
    └── test
        └── java
            └── com
                └── automation
                    └── GoogleSearchTest.java
```

## Test Scenarios

1. Open Google homepage.
2. Enter a search keyword.
3. Click the Google Search button or press Enter.
4. Verify that search results are displayed.
5. Close the browser after execution.

## Prerequisites

- Java JDK installed.
- Maven installed.
- Google Chrome browser installed.
- Visual Studio Code installed.

## How to Run the Project

1. Clone or download the project.
2. Open the project folder in Visual Studio Code.
3. Open the terminal.
4. Download the Maven dependencies:

```bash
mvn clean install
```

5. Execute the test cases:

```bash
mvn test
```

## Expected Result

- Chrome browser launches successfully.
- Google homepage opens.
- Search keyword is entered automatically.
- Search results are displayed.
- Test execution completes successfully.

## Conclusion

This project demonstrates basic web automation
