# Maths Documentation Project

## Project Overview

This project contains a Python Maths package with functions for addition, subtraction, multiplication, and division.

Sphinx is used to generate HTML documentation for the Maths package.

## Project Structure

- `maths/` – Contains the Python modules.
  - `add.py`
  - `subtract.py`
  - `multiply.py`
  - `divide.py`
- `docs/` – Contains the Sphinx documentation source files and generated HTML documentation.
- `requirements.txt` – Lists the required Python packages.

## Requirements

Install the required packages using:

```bash
python -m pip install -r requirements.txt
```

## Generate HTML Documentation

Navigate to the `docs` folder and run:

```bash
make html
```

On Windows PowerShell, use:

```powershell
.\make.bat html
```

The generated HTML documentation is available in `docs/_build/html/`.

Open `index.html` in a web browser to view the documentation.

## Documentation Tools

- Python
- Sphinx
- Read the Docs Sphinx theme
