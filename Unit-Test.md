# Pytest - Unit Testing Framework

## Overview
Pytest is a popular Python testing framework known for its simplicity and flexibility. It provides a robust platform for writing and executing tests in Python code. Pytest is a user-friendly, extensible, and feature-rich testing framework that simplifies the process of writing and running tests in Python, making it a popular choice for developers in the Python ecosystem.

### Test Fixture: 
A fixture is a function marked with @pytest.fixture that provides reusable setup and teardown logic for tests, ensuring consistency and reducing code duplication.

### Test Case: 
A test case is a function containing test assertions and marked as a test using the @pytest.mark.test decorator, allowing pytest to discover and execute it.

### Test Suite: 
In Pytest, a test suite is not explicitly defined as it is in some other testing frameworks. Pytest collects and organizes test cases automatically during test discovery and execution.

### Test Runner: 
The runner in Pytest is the component responsible for executing the tests, collecting results, and producing reports. This is typically handled by the Pytest command-line tool or integrated with continuous integration systems for test execution.

Example: <br>
```# test_example.py`<br>
`def test_addition():`<br>
    `assert 1 + 2 == 3`<br>

`def test_subtraction():`<br>
    `assert 5 - 2 == 3`<br>```


## Usage:
* Install pytest using `-pip install pytest` in terminal
* Functions that are to be tested should include test assertions using Python's `assert` statement
* Test function's name should start with "test_" or end with "_test."
* Use the pytest command to run tests. 
