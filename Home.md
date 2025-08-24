API Automation Suite Wiki
Overview

The API Automation Suite is a Python-based testing framework designed to automate API testing for web applications. It covers all major API operations such as GET, POST, PUT, and DELETE and validates responses, status codes, and data consistency. The framework leverages Pytest, Requests, and Allure Reports for robust testing and detailed reporting.

Features

Fully automated API tests for multiple endpoints.

Dynamic test data generation (e.g., unique emails for account creation).

Validation of response codes, messages, and payloads.

Integrated Allure Reports for detailed test results.

Python database validations using MySQL for backend data checks.

Project Structure

tests/ – Contains all Pytest test cases for APIs.

utilities/ – Helper modules for configuration, data management, and API resources.

reports/ – Stores generated Allure reports with timestamped folders.

run.bat – Batch file to execute tests and generate reports.

api_test_cases.xlsx – Excel sheet listing all API test cases, scenarios, and expected results.

Getting Started

Clone the repository:

git clone https://github.com/akashkattempudi/api-automation-suite.git


Create a virtual environment and install dependencies:

python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt


Run the batch file to execute tests and generate reports:

run.bat


Open the Allure report for detailed results.

Test Environment

Tested on: AutomationExercise.com API

Test data: Dynamic and static datasets stored in register_data.json.

Database: MySQL for backend validation.

Contributing

Feel free to fork the repository, add new API tests, or improve the framework. Pull requests are welcome!