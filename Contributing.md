We encourage everyone to contribute to our project, whether by reporting bugs, suggesting fixes, or suggesting improvements and new features. We want to make contributing to this project as easy as possible, so we recommend that you read this section before you get started.

# Contributing workflow

We use **GitHub Flow** to manage contributions. Here’s an overview of the steps to follow to contribute to our project:

1. **Fork the repository**: Create a copy of our repository on your own GitHub account.
2. **Create a branch**: From the main branch, create a new descriptive branch for your changes. For example: `fix/bug-login` or `feature/authentication`.
3. **Make your changes**: Implement the necessary changes in your branch. Make sure to follow the coding style rules defined in this project.
4. **Commit your changes**: Commit your changes with a clear commit message following the commit message formatting guidelines.
5. **Open a Pull Request (PR)**: Submit a PR to have your contribution reviewed. In the PR description, explain your changes and reference any relevant GitHub issues if applicable.
6. **Collaborate on the PR**: Respond to feedback, make adjustments if necessary, and wait for approval.
7. **Merge**: Once the PR is approved, it will be merged into the main branch.

This simple workflow helps manage contributions efficiently while ensuring code quality.



# Commit message format

In order to make the various modifications easier to read, the commit messages must be formatted. Each commit must therefore use one of the following prefixes, before a short message written in English, in the present tense. If necessary, a commit message body can be used to detail the modifications.  If a commit is related to a GitHub issue, a reference must be indicated there. Header, body and footer 

The prefixes are as follows :

- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **refactor**: Code reorganization/formatting without adding functionality
- **test**: Add/modify tests
- **chore**: Maintenance, miscellaneous tasks
- **perf**: Performance enhancement
- **ci**: CI/CD modifications



Complete example of a commit :

```
feat: implement token-based authentication

This change adds token-based authentication for the user login.
It ensures that the tokens are refreshed automatically when needed.

Closes #456
```



# Coding rules

To ensure consistency and optimal quality in the code, we have established the following coding rules:

## Backend
1. **Code style**:  
   - We use `flake8` as a linter to maintain a uniform code style.  
   - Ensure that your code passes without `flake8` errors before submitting a Pull Request.

2. **Maximum line length**:  
   - The maximum line length is **79 characters**.  
   - If a line is too long, make sure to break it correctly, for example, using parentheses to continue a statement across multiple lines.

3. **Spacing and blank lines**:
   - **Blank lines before a class declaration**: There must be **two blank lines** before each class declaration to ensure clear visual separation.
   - **Blank line before a function declaration**: There must be **one blank line** before each new function declaration.
   - **Blank line after a class or function declaration**: There must be **one blank line** after the declaration of a function or class to visually separate code blocks.
   - **Blank line at the end of the file**: Each file must end with **one blank line**. This prevents issues in certain Git versions and maintains proper coding conventions.

4. **Imports**:
   - Imports should be grouped logically:  
     - First, **standard libraries**.  
     - Then, **third-party libraries**.  
     - Finally, **internal modules** from the project.  
   - It's recommended to follow alphabetical order within each import group.

5. **Commit message format**:  
   - Each commit must follow the conventions defined in the [Commit Message Format](#commit-message-format) section.

6. **Naming variables and functions**:  
   - Use clear and explicit English names for variables, functions, and classes.  
   - Avoid abbreviations that are not common or explicit.

7. **Comments and documentation**:
   - Use **docstrings** to document public classes and functions.
   - Comment on complex sections of code, such as algorithms or specific data manipulations.

8. **Tests**:  
   - If you add a new feature or fix a bug, make sure to add or modify the corresponding tests.  
   - Tests should be clear and cover important use cases.

## Frontend
1. **Code style**:  
   - We use `eslint` and `prettier` as a linter and format tool to maintain a uniform code style.  
   - Ensure that your code passes without `eslint` errors before submitting a Pull Request.
   - You can use `yarn lint` that should automatically resolve or find formatting issues.

2. **Imports**:
   - It's recommended to follow alphabetical order within each import group and regroup them by type.

3. **Commit message format**:  
   - Each commit must follow the conventions defined in the [Commit Message Format](#commit-message-format) section.

4. **Naming variables and functions**:  
   - Use clear and explicit English names for variables, functions, and classes.  
   - Avoid abbreviations that are not common or explicit.

5. **Comments and documentation**:
   - Comment on complex sections of code, such as algorithms or specific data manipulations.

6. **Tests**:  
   - If you add a new feature or fix a bug, make sure to add or modify the corresponding tests.  
   - Tests should be clear and cover important use cases.
