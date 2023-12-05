# Coding Standards for Python and Django

**Assigned Member:**  

`Asmaul Shahana (AS)`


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


## Python Style
* Use [EditorConfig](https://editorconfig.org/) or conform to the indentation style dictated in the **.editorconfig** file.
* Use 4 spaces for indentation with Python and 2 indentation spaces for HTML files.
* Use [PEP 8](https://www.python.org/dev/peps/pep-0008) Python style as a guide unless otherwise specified.
* Use [flake8](https://pypi.org/project/flake8/) to check for problems in this area. But 
  Django has line lengths rules that are different then PEP 8 recommends.
* Use four space hanging indentation rather than vertical alignment:

```python
# Bad practice:
raise AttributeError('Here is a multiline error message '
                    'shortened for clarity.')

# Best practice
raise AttributeError(
    'Here is a multiline error message '
    'shortened for clarity.'
)
```
* Use single quotes for strings, or a double quote if the string contains a single quote.
* Use underscores, not camelCase, for variable, function and method names
* Use InitialCaps for class names (or for factory functions that return classes)
* Use in tests, assertRaiseMessage() and assertWarnsMessage() instead of assertRaises() and assertWarns() to check for the exception or warning message.
* Method definition inside a class are separated by a single blank line.
* Limit of the text per line is 79 characters(code understandability).

**Don't Do**
* Don't change an existing project conventions. Never pick worse name of variables to fitting code in 79 columns.


# Imports  

PEP-8 suggests that import should be grouped into following order:


