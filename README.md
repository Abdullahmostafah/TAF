# TAF — Test Automation Framework

A reusable Java test automation framework library (not a test suite): plug it into any project and write your tests on top of it.

## What's inside

- **Drivers** — browser factories for Chrome, Edge, Firefox and Safari, plus Selenium Grid support
- **Actions** — element, browser, alert and frame actions (GUIDriver)
- **Validations** — assertion and verification helpers
- **Data readers** — Excel, JSON and properties files
- **Reporting** — Allure reporting managers, screenshots and screen-recording managers
- **Config** — Selenium Grid, database and video settings in `src/main/resources/*.properties`

## Tech stack

Java 21 · Selenium 4.34 · TestNG · Cucumber 7.26 · Rest Assured · Appium Java client · Allure · Maven

## How to use it

1. Clone the repo and add it as a dependency of your test project (or copy the `src/main/java` packages).
2. Configure the browser and environment in `src/main/resources/*.properties`.
3. Write your tests using the driver factories, actions and validation helpers.
4. Run with `mvn test` and open the Allure report.
