# Project Structure

## Overview
- The project is organized into several key directories and files, each serving a specific purpose. Below is a detailed breakdown of the project structure:

## Directory and File Breakdown
- .vscode/: Contains settings specific to Visual Studio Code, helping maintain consistency across different development environments.
    - settings.json: Custom settings and configurations for the project.

- .github/: Holds GitHub-specific configurations, including Continuous Integration/Continuous Deployment (CI/CD) workflows.
    - workflows/unittests.yml: Defines the CI/CD pipeline for running automated tests.

- src/: This directory contains the core source code of the project.
    - __init__.py: Marks the directory as a Python package.

- notebooks/: Jupyter notebooks for data analysis and exploration.
    - __init__.py: Marks the directory as a Python package.
    - README.md: Describes the content and purpose of the notebooks.

- tests/: Contains unit tests to ensure code quality and functionality.
    - __init__.py: Marks the directory as a Python package.

- scripts/: Houses any scripts used for data processing or automation tasks.
    - __init__.py: Marks the directory as a Python package.
    - README.md: Explains the scripts and their usage.

- .gitignore: Specifies files and directories to be ignored by Git.
- requirements.txt: Lists the Python dependencies required to run the project.
- README.md: Provides an overview of the project, setup instructions, and usage guidelines.

This structure ensures a clean separation of concerns, making it easy to navigate and maintain the project as it evolves.

