# Python DevSecOps CI/CD Template

A production-ready DevSecOps template for Python projects with comprehensive security scanning, code quality checks, and automated CI pipeline.

## Features

- Pre-commit hooks for local development
- Code linting & formatting with Ruff
- Type checking with mypy
- Security scanning with Bandit & Semgrep
- Secret detection with Gitleaks
- Automated testing with Pytest
- GitHub Actions CI workflows
- Dependency management with Dependabot
- Automatic PR labeling

## Quick Start

### Prerequisites

- Python 3.11+
- Git

### Setup

```bash
# Clone this template
git clone <your-repo-url>
cd python-devsecops-template

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install development dependencies
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install
```

## Template Structure

```
.
├── .github/
│   ├── workflows/
│   │   ├── precommit.yml      # Main CI pipeline
│   │   ├── semgrep.yml        # Security scanning
│   │   └── setup-labels.yml   # Label creation
│   └── dependabot.yml         # Dependency updates
├── .pre-commit-config.yaml    # Pre-commit hooks config
├── pyproject.toml             # Python project config (Bandit, mypy, pytest)
├── ruff.toml                  # Ruff linter/formatter config
├── requirements-dev.txt       # Development dependencies
├── CODEOWNERS                 # Branch Protection
└── .gitignore                 # Git ignore patterns

```

## Core Configuration Files

### 1. `.pre-commit-config.yaml`
Pre-commit hooks that run locally before each commit:
- **Trailing whitespace & EOF fixes**
- **YAML/XML validation**
- **Ruff** - Linting & formatting (replaces Pylint + Black + isort)
- **mypy** - Type checking
- **Bandit** - Security vulnerability scanning
- **Gitleaks** - Secret detection
- **Pytest** - Automated tests

### 2. `requirements-dev.txt`
Pinned development dependencies:
```
pre-commit==4.0.1
ruff==0.8.4
bandit==1.8.0
pytest==8.3.4
pytest-cov==6.0.0
mypy==1.13.0
coverage==7.6.9
```

### 3. `ruff.toml`
Ruff configuration:
- Line length: 100 characters
- Target: Python 3.11+
- Enabled rules: pycodestyle, Pyflakes, isort, pep8-naming, etc.
- Auto-fixes enabled

### 4. `pyproject.toml`
Project-wide configuration:
- **Bandit**: MEDIUM+ severity, excludes tests
- **mypy**: Strict type checking, ignore missing imports
- **Pytest**: Test discovery and coverage settings

### 5. `.github/workflows/precommit.yml`
Main CI pipeline that runs on every push/PR:
- Installs dependencies
- Runs all pre-commit hooks
- Executes Bandit security scan
- Uploads security reports as artifacts
- Auto-labels PRs based on results

### 6. `.github/workflows/semgrep.yml`
Advanced security scanning:
- Runs on push to main/dev/uat branches
- Uses Semgrep with auto-config
- Labels PRs with security findings
- Adds comments on failures

### 7. `.github/dependabot.yml`
Automated dependency updates:
- Weekly checks for pip dependencies
- Weekly checks for GitHub Actions
- Auto-assigns reviewers
- Adds `dependencies` label

## Usage

### Local Development

```bash
# Run all pre-commit hooks manually
pre-commit run --all-files

# Run specific checks
ruff check . --fix -v           # Linting with auto-fix (verbose)
ruff format . -v                # Formatting (verbose)
mypy .                          # Type checking
bandit -c pyproject.toml -r .   # Security scan
pytest                          # Run tests
```

### CI Pipeline

The pipeline automatically runs on:
- Every `git push`
- Every Pull Request (opened, synchronized, reopened)

**Workflow Labels:**
- `pre-commit` - Pre-commit CI workflow ran
- `semgrep` - Semgrep security scan ran
- `ci-passed` / `ci-failed` - CI status
- `security-passed` / `security-findings` - Security status
- `ready-for-review` - All checks passed

### Adding Your Project

1. **Add your Python code** to the repository
2. **Create `requirements.txt`** for production dependencies
3. **Add tests** in `tests/` directory
4. **Update `.gitignore`** for your project-specific files
5. **Commit and push** - the pipeline will automatically run!

## Security Features

### Bandit Configuration
- Scans for common security issues
- Fails CI on MEDIUM+ severity
- Configured in `pyproject.toml`
- Excludes test files and virtual environments

### Gitleaks
- Prevents committing secrets (API keys, passwords, tokens)
- Runs locally and in CI
- Blocks commits with detected secrets

### Semgrep
- Advanced security pattern detection
- Runs on main branches and PRs
- Auto-configured with community rules
- Fails on any security findings

## Customization

### Adjust Ruff Rules
Edit `ruff.toml`:
```toml
[lint]
select = ["E", "F", "I", "N", "W"]  # Add/remove rule codes
ignore = ["E501"]                    # Ignore specific rules
```

### Adjust Bandit Severity
Edit `pyproject.toml`:
```toml
[tool.bandit]
skips = ["B101", "B601"]  # Skip specific checks
```

## Troubleshooting

### Pre-commit Hook Failures
```bash
# Clear cache and reinstall
pre-commit clean
pre-commit install
```

### CI Pipeline Failures
- Check GitHub Actions logs for detailed error messages
- Bandit reports are uploaded as artifacts (downloadable from Actions tab)
- Ensure all dependencies are in `requirements-dev.txt`
