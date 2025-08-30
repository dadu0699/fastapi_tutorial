
# fastapi-tutorial

Technical example project using FastAPI for building modern and efficient APIs in Python.

## Requirements

- Python >= 3.13
- [uv](https://github.com/astral-sh/uv) (environment and dependency manager)

## Installation and environment setup

### Clone the repository

  ```sh
  git clone <REPOSITORY_URL>
  cd fastapi_tutorial
  ```

### Initialize the environment and dependencies

  ```sh
  uv init
  uv venv
  uv add fastapi --extra standard
  ```

## Project structure

```bash
app/
  main.py           # FastAPI application entry point
  dependencies.py   # Reusable dependency definitions
  internal/
    admin.py        # Internal or administrative logic
  routers/
    items.py        # Item-related routes
    users.py        # User-related routes
```

## Running the development server

To start the server in development mode:

```sh
uv run fastapi dev
```

By default, the API will be available at: [http://127.0.0.1:8000](http://127.0.0.1:8000)

## Useful commands

- Install additional dependencies:

  ```sh
  uv add <package>
  ```

- Upgrade dependencies:

  ```sh
  uv pip install --upgrade <package>
  ```

- Run custom scripts:

  ```sh
  uv run python app/<script>.py
  ```

## Technical notes

- Dependency management is handled via `pyproject.toml` and `uv.lock`.
- The virtual environment is automatically created with `uv venv`.
- The API source code resides in the `app/` directory following best practices for organization.
