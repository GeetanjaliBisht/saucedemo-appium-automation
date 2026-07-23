# SauceDemo Appium Automation

A scalable mobile automation framework built using **Python**, **Pytest**, and **Appium** for automating the **SauceDemo Mobile App**. The framework follows industry best practices such as the **Page Object Model (POM)**, **Driver Factory**, reusable utilities, and a modular project structure. It is designed for **Android** and structured to support **iOS** with minimal changes.

---

## Tech Stack

* Python
* Pytest
* Appium
* Appium Python Client
* Android (UiAutomator2)
* Page Object Model (POM)
* Jenkins
* Git & GitHub

---

## Framework Features

* Page Object Model (POM)
* Driver Factory Pattern
* Android support with iOS-ready architecture
* Pytest Fixtures & Hooks
* External Test Data
* Configurable Environment
* Explicit Wait Utilities
* Screenshot Capture on Test Failure
* Logging
* HTML Reports
* Jenkins Integration
* Git Version Control
* Easily extensible for Parallel Execution, Retry Mechanism, API Testing, and Allure Reporting

---

## Project Structure

```text
config/
core/
pages/
tests/
test_data/
utils/
reports/
logs/
resources/apps/

conftest.py
pytest.ini
requirements.txt
Jenkinsfile
README.md
```

---

## Test Scenarios

### Login

* Valid Login
* Invalid Login

### Products

* Verify Product List
* Verify Product Details

### Cart

* Add Product to Cart
* Remove Product from Cart

### Checkout

* Complete Checkout Flow

---

## Installation

Clone the repository:

```bash
git clone https://github.com/GBisht/saucedemo-appium-automation.git
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Execute Tests

Run all tests:

```bash
pytest
```

Run a specific test:

```bash
pytest tests/android/test_login.py
```

Generate HTML report:

```bash
pytest --html=reports/html/report.html --self-contained-html
```

---

## Future Enhancements

* iOS Automation
* Parallel Execution using pytest-xdist
* Retry Failed Tests
* API Automation Integration
* Allure Reporting
* GitHub Actions
* Docker Support
* Cross-Platform Execution

---

## Design Patterns Used

* Page Object Model (POM)
* Driver Factory
* Factory Pattern
* Configuration Manager
* Utility-Based Architecture

---

## CI/CD

The framework is designed to integrate with Jenkins for automated execution and report generation.

---

## Author

**Geetanjali Bisht**

Senior QA Automation Engineer | Python | Pytest | Appium
