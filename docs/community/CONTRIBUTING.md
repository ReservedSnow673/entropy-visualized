# Contributing to Entropy Visualized

First off, thank you for considering contributing to Entropy Visualized! It's people like you that make this project a great learning resource.

## Code of Conduct

This project and everyone participating in it is governed by our commitment to fostering an open and welcoming environment.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues. When creating a bug report, include:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples to demonstrate the steps**
- **Describe the behavior you observed and what you expected**
- **Include screenshots if applicable**
- **Include your Python version and OS**

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, include:

- **Use a clear and descriptive title**
- **Provide a detailed description of the suggested enhancement**
- **Explain why this enhancement would be useful**
- **List examples of other projects where this enhancement exists**

### Pull Requests

1. Fork the repo and create your branch from `main`
2. If you've added code that should be tested, add tests
3. Ensure your code follows the existing style
4. Update the README.md with details of changes if applicable
5. Issue the pull request!

## Development Setup

```bash
2. **Clone your fork**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/entropy-visualized.git
   cd entropy-visualized
   ```
   
   (Replace YOUR_USERNAME with your GitHub username)

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook
```

## Style Guidelines

### Python Code Style
- Follow PEP 8 guidelines
- Use meaningful variable names
- Add docstrings to functions
- Keep functions focused and small

### Notebook Style
- Clear markdown explanations before code cells
- Visualizations should be publication-quality
- Include interpretations after results
- Keep cells focused on one concept

### Commit Messages
- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters
- Reference issues and pull requests

## What We're Looking For

### High Priority
- Additional statistical tests (NIST suite)
- More RNG algorithm implementations
- Performance optimizations
- Interactive widgets
- Real-world examples

### Medium Priority
- Additional visualizations
- Code refactoring
- Documentation improvements
- Tutorial enhancements

### Low Priority
- Styling improvements
- Minor bug fixes
- Typo corrections

## Testing

Currently, the project is exploratory and educational. If you add new RNG algorithms or statistical tests:
1. Verify they produce expected results
2. Test with known inputs
3. Compare with reference implementations
4. Document expected behavior

## Questions?

Feel free to open an issue with the "question" label!

## Attribution

Contributors will be recognized in the README.md file.

Thank you for contributing!
