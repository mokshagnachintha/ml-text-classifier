# Contributing to ML Text Classifier

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to the ML Text Classifier project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)
- [Reporting Issues](#reporting-issues)
- [Suggesting Enhancements](#suggesting-enhancements)

## Code of Conduct

This project adheres to the following principles:

- **Be respectful** - Treat all contributors with respect
- **Be inclusive** - Welcome people of all backgrounds and experiences
- **Be collaborative** - Work together constructively
- **Be professional** - Maintain high standards in all interactions

Unacceptable behavior includes: harassment, discrimination, and personal attacks.

## How to Contribute

There are many ways to contribute:

1. **Report Bugs** - Help us identify and fix issues
2. **Suggest Enhancements** - Propose new features or improvements
3. **Write Documentation** - Improve guides and comments
4. **Submit Code** - Fix bugs or add features
5. **Improve Tests** - Increase code coverage and reliability
6. **Share Feedback** - Help us make the project better

## Development Setup

### Prerequisites

- Python 3.13+
- Git
- Knowledge of command line basics
- Familiarity with virtual environments

### Setting Up Your Development Environment

1. **Fork the Repository**
   ```bash
   # Click "Fork" on GitHub
   ```

2. **Clone Your Fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/ml-text-classifier.git
   cd ml-text-classifier
   ```

3. **Add Upstream Remote**
   ```bash
   git remote add upstream https://github.com/original-repo/ml-text-classifier.git
   ```

4. **Create Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```

5. **Install Development Dependencies**
   ```bash
   pip install -r requirements.txt
   pip install pytest pytest-cov black pylint flake8
   ```

6. **Verify Installation**
   ```bash
   dvc --version
   mlflow --version
   ```

### Working on a Feature

1. **Create a Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
   
   Branch naming conventions:
   - `feature/description` - New features
   - `bugfix/description` - Bug fixes  
   - `docs/description` - Documentation updates
   - `test/description` - Test additions
   - `refactor/description` - Code improvements

2. **Make Your Changes**
   - Edit files as needed
   - Keep changesets focused and atomic
   - Don't mix multiple features in one branch

3. **Test Your Changes**
   ```bash
   pytest
   dvc repro
   ```

4. **Commit Your Changes**
   (See [Commit Messages](#commit-messages) section)

## Coding Standards

### Python Style Guide

We follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) with some additions:

```python
# Use descriptive variable names
# Good:
customer_sentiment_scores = [0.8, 0.9, 0.7]

# Bad:
scores = [0.8, 0.9, 0.7]

# Add docstrings to all functions
def preprocess_text(raw_text: str) -> str:
    """
    Preprocess input text by removing special characters and lowercasing.
    
    Args:
        raw_text (str): The raw input text to preprocess
        
    Returns:
        str: The preprocessed text
        
    Raises:
        ValueError: If raw_text is empty
    """
    if not raw_text:
        raise ValueError("Input text cannot be empty")
    return raw_text.lower().strip()

# Use type hints
def calculate_accuracy(predictions: list[int], actual: list[int]) -> float:
    """Calculate accuracy score."""
    correct = sum(p == a for p, a in zip(predictions, actual))
    return correct / len(predictions)
```

### Code Quality Tools

Before committing, run:

```bash
# Format code with Black
black src/ flask_app/ --line-length 100

# Check style with Flake8
flake8 src/ flask_app/ --max-line-length 100

# Lint with Pylint
pylint src/ flask_app/
```

### Best Practices

- Keep functions focused and single-purpose
- Write defensive code with input validation
- Use meaningful variable and function names
- Add comments for complex logic
- Handle exceptions explicitly
- Use logging instead of print statements

## Commit Messages

### Format

```
<type>: <subject>

<body>

<footer>
```

### Type

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Subject Line

- Use imperative mood ("add" not "added")
- Don't capitalize first letter
- Don't end with period
- Limit to 50 characters
- Reference issues when applicable

### Body

- Explain what and why, not how
- Wrap at 72 characters
- Be specific and detailed
- Describe problem and solution

### Examples

```
feat: add batch prediction API endpoint

Add support for batch predictions to handle multiple texts efficiently.
This allows users to classify up to 100 texts in a single request,
improving throughput for bulk operations.

Fixes #42
```

```
fix: correct lemmatization for plural forms

The WordNetLemmatizer was not properly handling plural forms due to
incorrect POS tagging. Updated preprocessing to use consistent tagging.

Closes #35
```

## Pull Request Process

### Before Creating a PR

1. **Update Your Branch**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Run Tests**
   ```bash
   pytest tests/ -v --cov=src
   ```

3. **Run Quality Checks**
   ```bash
   black src/
   flake8 src/
   pylint src/
   ```

4. **Test the Application**
   ```bash
   dvc repro
   cd flask_app
   python app.py
   ```

### Creating a PR

1. **Push Your Branch**
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Create Pull Request on GitHub**
   - Clear title describing the change
   - Reference related issues
   - Describe what your change does
   - Explain why it's needed
   - List any breaking changes

### PR Description Template

```markdown
## Description
Brief description of the changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Related Issue
Fixes #(issue number)

## Testing
How to test these changes:
1. Step 1
2. Step 2

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests pass locally
- [ ] Documentation updated
- [ ] No new warnings
- [ ] Commits are clean
```

### PR Review Process

1. At least 1 review required
2. All conversations must be resolved
3. All checks must pass
4. Maintainer will merge when ready

## Reporting Issues

### Before Creating an Issue

- Check existing issues to avoid duplicates
- Look through closed issues
- Update to the latest version

### Creating an Issue

Use the issue template and include:

```markdown
## Description
Clear description of the problem

## Steps to Reproduce
1. Step 1
2. Step 2
3. Step 3

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- OS: [e.g., Windows 10, Ubuntu 20.04]
- Python Version: [e.g., 3.13]
- Project Version: [e.g., 0.1.0]

## Screenshots
If applicable, add screenshots

## Additional Context
Any other context
```

## Suggesting Enhancements

### Before Suggesting

- Check if enhancement already exists
- Ensure it aligns with project goals
- Gather community feedback first

### Creating Enhancement Request

```markdown
## Description
Clear description of the enhancement

## Use Case
Who would benefit and how

## Proposed Solution
How to implement it

## Alternatives Considered
Other approaches

## Additional Context
Links, research, etc.
```

## Testing

### Running Tests

```bash
# Run all tests
pytest

# Run specific test
pytest tests/test_preprocessing.py

# Run with coverage
pytest --cov=src tests/

# Verbose output
pytest -v
```

### Writing Tests

```python
import pytest
from src.preprocessing import preprocess_text

class TestPreprocessing:
    """Test text preprocessing functions."""
    
    def test_preprocess_text_basic(self):
        """Test basic text preprocessing."""
        result = preprocess_text("Hello WORLD!")
        assert result == "hello world"
    
    def test_preprocess_text_empty_input(self):
        """Test preprocessing empty string raises error."""
        with pytest.raises(ValueError):
            preprocess_text("")
    
    def test_preprocess_text_special_chars(self):
        """Test preprocessing removes special characters."""
        result = preprocess_text("Hello@World#123")
        assert "@" not in result
```

## Documentation Standards

- Use clear, simple language
- Include code examples
- Add docstrings to all public functions
- Update README when adding features
- Keep documentation up to date

## Questions?

- 💬 Open a discussion on GitHub
- 📧 Contact maintainers
- 📖 Check existing documentation
- 🐛 Review similar issues/PRs

## Recognition

Contributors will be recognized in:
- Project README
- GitHub contributors page
- Release notes

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to ML Text Classifier! Your efforts help make this project better for everyone. 🙏

Happy coding! 🚀
