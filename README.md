# nopCommerce Test Automation

End-to-end test automation for the [nopCommerce demo store](https://training.nop-station.com/) using Selenium WebDriver and Cucumber BDD.

---

## What This Automation Does

### 1. User Registration (Data-Driven)
Automates the full registration flow on nopCommerce — runs **5 times** with different data combinations:

| Step | Details |
|------|---------|
| Navigate to home page | Opens `https://training.nop-station.com/` |
| Open registration form | Clicks Register, verifies the registration page loads |
| Fill registration form | Gender (Male/Female), first name, last name, date of birth, randomly generated email, company name, newsletter preference, password |
| Submit and verify | Clicks Register, asserts success message "Your registration completed", then logs out |

Each iteration uses a unique random email to avoid duplicate-account errors.

### 2. Guest Order Placement (End-to-End)
Automates a complete purchase flow as a guest user:

| Step | Details |
|------|---------|
| Browse products | Electronics > Cell phones > Nokia Lumia 1020 |
| Add to cart | Sets quantity to 2, clicks Add to Cart |
| Checkout as guest | Accepts terms, proceeds to checkout, selects guest checkout |
| Billing details | Fills name, email, country (Bangladesh), state, city (Dhaka), address, zip, phone |
| Shipping method | Selects "Next Day Air" |
| Payment | Selects Credit Card (Visa), fills card details |
| Order confirmation | Validates product name, quantity, payment method, shipping method, billing/shipping country, then confirms the order |
| Verification | Asserts "Your order has been successfully processed!" message |

---

## Tech Stack

| Tool / Library | Version | Purpose |
|----------------|---------|---------|
| **Java** | 8 | Programming language |
| **Maven** | — | Build & dependency management |
| **Selenium WebDriver** | 4.0.0-beta-4 | Browser automation |
| **Cucumber** | 6.11.0 | BDD framework (Gherkin feature files) |
| **JUnit** | 5.7.2 | Test runner (Cucumber-JUnit integration) |
| **TestNG** | 7.4.0 | Additional test framework support |
| **Cucumber Reporting** | 5.3.1 | HTML/JSON/XML report generation |
| **ChromeDriver** | (bundled `.exe`) | Chrome browser driver (Windows) |

---

## Project Structure

```
.
├── pom.xml                                        # Maven config & dependencies
├── README.md
├── nopCommerceTestAutomationScreenRecordingFinal.mp4  # Demo screen recording
└── src/test/
    ├── features/
    │   ├── 1_Registration.feature                 # Registration scenario (5 examples)
    │   └── 2_Order.feature                        # Guest order scenario
    ├── java/
    │   ├── RunnerObject/
    │   │   └── Runner.java                        # Cucumber test runner
    │   ├── framework/
    │   │   ├── Constants.java                     # URLs, XPaths, locators
    │   │   ├── ParentDriver.java                  # WebDriver setup (Chrome)
    │   │   └── ParentScenario.java                # Page object initializer
    │   ├── pages/
    │   │   ├── BasePage.java                      # Common waits, login/logout
    │   │   ├── RegistrationPage.java              # Registration form interactions
    │   │   └── OrderPage.java                     # Order flow interactions
    │   └── test/
    │       ├── RegistrationStepDef.java            # Cucumber steps for registration
    │       └── OrderStepDef.java                   # Cucumber steps for order
    └── resources/
        └── chromedriver.exe                        # Chrome driver binary (Windows)
```

---

## Design Pattern

**Page Object Model (POM)** — each page of the application has a corresponding Java class:

- `BasePage` — shared utilities (explicit waits, login, logout)
- `RegistrationPage` — all registration form actions and validations
- `OrderPage` — full order flow actions and validations

All element locators are centralized in `Constants.java`. The `ParentDriver` class handles browser initialization with OS detection (Windows/Linux). `ParentScenario` wires page objects to the driver for step definitions to use.

---

## Prerequisites

- **Java 8** (JDK) installed and `JAVA_HOME` set
- **Maven** installed and on `PATH`
- **Google Chrome** browser installed
- **ChromeDriver** matching your Chrome version
  - Windows: the bundled `chromedriver.exe` in `src/test/resources/` is used automatically
  - Linux: place `chromedriver` binary at `ChromeDriver/chromedriver` relative to the project root
  - macOS: update the driver path in `ParentDriver.java`

---

## How to Run

### From command line (Maven)

```bash
mvn clean test
```

This executes the `Runner.java` class, which discovers and runs all `.feature` files under `src/test/features/`.

### From IDE (IntelliJ IDEA)

1. Import as a Maven project
2. Right-click `Runner.java` > **Run**
3. Or right-click any `.feature` file > **Run**

---

## Test Reports

After execution, reports are generated in the `target/reports/` directory:

| Format | File |
|--------|------|
| HTML | `target/reports/cucumber-htmlreport.html` |
| JSON | `target/reports/JSONReports.json` |
| XML (JUnit) | `target/reports/XMLReports.xml` |

Open the HTML report in a browser for a visual summary of passed/failed scenarios.

---

## Screen Recording

A full demo of the test execution is included:
**`nopCommerceTestAutomationScreenRecordingFinal.mp4`**

---

## Target Application

| | |
|---|---|
| **URL** | https://training.nop-station.com/ |
| **Type** | nopCommerce training/demo store |
| **Browser** | Google Chrome (incognito, maximized) |
| **Implicit Wait** | 20 seconds |