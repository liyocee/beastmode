# Assignments for CS146S: The Modern Software Developer

This is the home of the assignments for [CS146S: The Modern Software Developer](https://themodernsoftware.dev), taught at Stanford University fall 2026.

## Repo Setup

These steps work with Python 3.12.

1. Create and activate a Conda environment (Python 3.12)
   ```bash
    python -m venv env
    souce env/bin/activate
   ```

2. Install Poetry
   ```bash
   curl -sSL https://install.python-poetry.org | python -
   ```

3. Install project dependencies with Poetry (inside the activated Conda env)
   From the repository root:
   ```bash
   poetry install --no-interaction
   ```