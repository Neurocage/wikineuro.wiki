# 🧽 Flake8 – Python Linting Guide

**Flake8** is our Python linter of choice. It checks for:

- Syntax errors
- Code style violations (PEP8)
- Logical issues
- Unused variables or imports

Using Flake8 helps us write **clean, consistent, and bug-free** code.

---

## 📦 Installation

Install Flake8 globally or in your virtual environment:

```bash
pip install flake8
```

> You can also add it to your `requirements.txt` or `pyproject.toml`.

---

## 🚀 Usage

From the root of your project:

```bash
flake8 .
```

This will lint all `.py` files in the current directory and subdirectories.

To lint a specific file:

```bash
flake8 path/to/file.py
```

---

## ⚙️ Configuration

To customize rules, create a config file in your project root. Common options are:

- `.flake8`
- `setup.cfg`
- `tox.ini`

Example `.flake8` config:

```ini
[flake8]
max-line-length = 100
ignore = E203, W503
exclude = 
    .git,
    __pycache__,
    migrations/,
    env/,
    venv/
```

### Common Options

| Option            | Description                              |
|-------------------|------------------------------------------|
| `max-line-length` | Max characters per line (default is 79)  |
| `ignore`          | List of error codes to ignore            |
| `exclude`         | Folders/files to skip                    |

---

## 🔍 Common Error Codes

| Code  | Description                          |
|-------|--------------------------------------|
| E501  | Line too long                        |
| E302  | Expected 2 blank lines, found 1      |
| F401  | Imported but unused                  |
| F821  | Undefined name                       |
| W291  | Trailing whitespace                  |

> Full list here: [Flake8 Error Codes](https://flake8.pycqa.org/en/latest/user/error-codes.html)

---

## ✅ Best Practices

- Run Flake8 **before every commit**
- Integrate with **pre-commit hooks** or your CI pipeline
- Combine with **Black** (formatter) and **isort** (import sorter)

### Recommended Workflow

1. Format with `black`:
    ```bash
    black .
    ```

2. Sort imports with `isort`:
    ```bash
    isort .
    ```

3. Lint with `flake8`:
    ```bash
    flake8 .
    ```

---

## ⚙️ Optional: Pre-commit Hook

Add this to `.pre-commit-config.yaml`:

```yaml
- repo: https://github.com/pycqa/flake8
  rev: 6.1.0  # Use latest stable version
  hooks:
    - id: flake8
```

Then install pre-commit hooks:

```bash
pip install pre-commit
pre-commit install
```

Now Flake8 runs automatically before every commit!

---

## 🤝 Contributing

Have a custom rule suggestion or issue with a false positive?  
Bring it up with the team or add it to the `.flake8` config with a short explanation.
```