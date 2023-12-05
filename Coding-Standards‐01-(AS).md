# Coding Standards for Django

> Please follow the coding standards for Django Projects - [Django Documentation](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/)


## Best Practices:
1. Avoid abbreviating variable names.
1. Write out the function arguments name.
1. Document your class and methods for future use and easiness.
1. Add meaningful comment in your code.
1. Refactor repeated lines of code into reusable functions or methods.
1. Keep your functions and class short so that it takes up as much as of the screen size.
1. Use [Flake8](https://flake8.pycqa.org/en/latest/user/index.html) to check your code quality to prevent syntax errors, typos, bad formatting etc.
1. Use explicit relative imports to avoid program bloat.


## Pre-commit checks

[pre-commit](https://pre-commit.com/)is a framework for managing pre-commit hooks. These hooks help to identify simple issues before committing code for review. By checking for these issues before code review it allows the reviewer to focus on the change itself.

We first install **pre-commit** and then the git hooks:
> $ python -m pip install pre-commit  
> $ pre-commit install
