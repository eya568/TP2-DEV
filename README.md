# TP3 - Continuous Integration

## Description

This project introduces Continuous Integration (CI)
for a FastAPI application using GitHub Actions.

## Features

- Addition endpoint.
- Subtraction endpoint.
- Automated unit tests using Pytest.
- Code coverage calculation using pytest-cov.
- Code quality analysis using Pylint.

## Technologies

- Python 3.10
- FastAPI
- Pytest
- HTTPX
- pytest-cov
- Pylint
- GitHub Actions

## Run the application

Install dependencies:

pip install -r requirements.txt

Start the application:

uvicorn main:app --reload

## Run unit tests

pytest -v

## Calculate code coverage

pytest -v --cov=main --cov-report=term-missing

## Generate HTML coverage report

pytest --cov=main --cov-report=html

## Analyze code quality

pylint main.py

## Continuous Integration

GitHub Actions automatically executes:

1. Pylint code quality analysis.
2. Unit tests.
3. Code coverage calculation.

JUnit XML and coverage reports are saved
as workflow artifacts.
