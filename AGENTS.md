# Agent Guidelines for FIE463-V27

- Course: FIE463, Numerical Methods in Macroeconomics and Finance Using Python (spring 2027).

## Python Environment

- Run Python code using the `FIE463` Conda environment defined in `environment.yml`.
- Install the course dependencies using `conda env create -f environment.yml`,
  including the pip dependencies listed there. Do not install additional
  packages or modify the environment without the user's instruction.
- The targeted Python version is `3.14`.

## Code Style & Formatting

- **Quote style**: Use single quotes (`'...'`) for strings.
- **Docstrings**: Use NumPy style docstrings.
- **Formatting & Linting**: Always use `ruff` from the `FIE463` conda environment (`conda run -n FIE463 ruff ...`) for code formatting and linting to ensure consistent formatting across systems and prevent version mismatches.
