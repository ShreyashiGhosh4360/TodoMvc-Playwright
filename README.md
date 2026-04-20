# TodoMVC Playwright Test Suite

A comprehensive end-to-end test automation suite for the TodoMVC React application using Playwright. This project demonstrates professional test automation practices and cross-browser compatibility testing.

## Overview

This repository contains automated test cases for validating the functionality and user interactions of the TodoMVC React implementation. The test suite ensures consistent behavior across multiple browsers and provides detailed test reporting capabilities.

## Project Objectives

- Validate core todo application functionality including task creation, completion tracking, and deletion
- Ensure consistent behavior across major browsers (Chromium, Firefox, WebKit)
- Demonstrate professional test automation best practices
- Provide detailed HTML test reports for CI/CD integration

## Features

- Multi-browser testing support (Chrome, Firefox, Safari)
- Parallel test execution for improved performance
- Comprehensive HTML reporting with test results and traces
- Trace collection on test failures for debugging
- CI/CD ready with configurable retry logic

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd TodoMvc-Playwright
```

2. Install dependencies:
```bash
npm install
```

3. Install Playwright browsers (if not automatically installed):
```bash
npx playwright install
```

## Project Structure

```
.
├── README.md                      # This file
├── package.json                   # Project dependencies and metadata
├── playwright.config.js           # Playwright configuration
├── tests/                         # Test specifications directory
│   ├── example.spec.js           # Sample Playwright tests
│   └── todo_demo1.spec.js        # TodoMVC functional tests
├── e2e/                          # End-to-end test examples
│   └── example.spec.js           # Additional E2E test samples
├── playwright-report/            # Generated HTML test reports
└── test-results/                 # Test results and artifacts
```

## Running Tests

### Run all tests
```bash
npx playwright test
```

### Run tests in headed mode (visible browser)
```bash
npx playwright test --headed
```

### Run tests for a specific browser
```bash
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
```

### Run a specific test file
```bash
npx playwright test tests/todo_demo1.spec.js
```

### Debug tests
```bash
npx playwright test --debug
```

### View test report
```bash
npx playwright show-report
```

## Test Files

### todo_demo1.spec.js
Comprehensive test suite for TodoMVC React application functionality:
- Creating multiple todo items
- Marking tasks as complete and incomplete
- Filtering tasks by status (All, Active, Completed)
- Clearing completed items
- Verifying task visibility based on filter state

### example.spec.js
Sample Playwright tests demonstrating basic testing patterns:
- Page navigation
- Element selection and interaction
- Assertion validation

## Configuration

The test suite is configured via `playwright.config.js` with the following settings:

- **Test Directory**: `./tests`
- **Parallel Execution**: Fully parallel by default
- **Reporter**: HTML report generation
- **Retry Logic**: 2 retries on CI environments, 0 retries locally
- **Trace Collection**: Automatically collected on first test failure
- **Browsers**: Chromium, Firefox, and WebKit

### Browser Configurations

Each browser is configured with standard desktop viewport settings:
- Chromium (Desktop Chrome)
- Firefox (Desktop Firefox)
- WebKit (Desktop Safari)

## Test Reporting

After test execution, detailed HTML reports are generated in the `playwright-report/` directory. To view the report:

```bash
npx playwright show-report
```

The report includes:
- Test status and execution time
- Video recordings (if configured)
- Trace files for debugging failures
- Browser and platform information

## CI/CD Integration

This project is configured for continuous integration environments. When running in CI:
- Tests are executed with reduced parallelization for stability
- Failed tests are automatically retried up to 2 times
- HTML reports are generated for result analysis

Set the `CI` environment variable to enable CI-specific behavior:
```bash
CI=true npx playwright test
```

## Browser Support

The test suite validates functionality across:
- Google Chrome / Chromium
- Mozilla Firefox
- WebKit (Safari equivalent)

## Technologies Used

- **Playwright**: ^1.59.1 - Cross-browser automation library
- **Node.js**: Runtime environment
- **JavaScript**: Test implementation language

## Best Practices Demonstrated

- Descriptive test structure and naming
- Test data organization
- Cross-browser compatibility testing
- Proper assertion usage
- Parallel test execution
- Comprehensive reporting
- Error trace collection

## Future Enhancements

- Add baseline image comparison tests
- Implement performance monitoring
- Expand test coverage to mobile viewports
- Add accessibility testing
- Implement custom test utilities and fixtures

## License

ISC

## Author

Portfolio Project - Test Automation Showcase

---

For more information about Playwright, visit [playwright.dev](https://playwright.dev)
