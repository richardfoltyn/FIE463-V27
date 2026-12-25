# FIE463: Numerical Methods in Macroeconomics and Finance Using Python

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Course material for spring term 2027 (V27) — Author: Richard Foltyn


## Course outline

`L` = Lecture, `W` = Workshop

### Part 1 — Numerical computing with Python

| Week | Date        | L/W | Topic | Notes & Exercises | Solutions |
|------|-------------|-----|-------|-------------------|-----------|
|  3   | Thu, Jan 21 | `L` | Introduction | [PDF](lectures/lecture00/lecture00.pdf), [Environment test](lectures/lecture00/test-environment.ipynb) | — |
|  4   | Tue, Jan 26 | `L` | Python & NumPy essentials | [Notebook](lectures/lecture01/lecture01.ipynb), [PDF](lectures/lecture01/lecture01.pdf) | — |
|      | Thu, Jan 28 | `W` | Python & NumPy essentials | [Notebook](workshops/workshop01/workshop01.ipynb), [PDF](workshops/workshop01/workshop01.pdf) | TBA |
|  5   | Tue, Feb 2  | `L` | Functions & plotting | [Notebook](lectures/lecture02/lecture02.ipynb), [PDF](lectures/lecture02/lecture02.pdf) | — |
|      | Thu, Feb 4  | `W` | Functions & plotting | [Notebook](workshops/workshop02/workshop02.ipynb), [PDF](workshops/workshop02/workshop02.pdf) | TBA |

### Part 2 — Applications to models in macroeconomics & finance

| Week | Date        | L/W | Topic | Notes & Exercises | Solutions |
|------|-------------|-----|-------|-------------------|-----------|
|  6   | Tue, Feb 9  | `L` | Numerical optimization | [Notebook](lectures/lecture03/lecture03.ipynb), [PDF](lectures/lecture03/lecture03.pdf) | — |
|      | Thu, Feb 11 | `W` | Numerical optimization | [Notebook](workshops/workshop03/workshop03.ipynb), [PDF](workshops/workshop03/workshop03.pdf) | TBA |
|  7   | Tue, Feb 16 | `L` | General equilibrium | [Notebook](lectures/lecture04/lecture04.ipynb), [PDF](lectures/lecture04/lecture04.pdf) | — |
|      | Thu, Feb 18 | `W` | General equilibrium | [Notebook](workshops/workshop04/workshop04.ipynb), [PDF](workshops/workshop04/workshop04.pdf) | TBA |
|  8   | Tue, Feb 23 | `L` | Overlapping-generations models (OLG) | [Notebook](lectures/lecture05/lecture05.ipynb), [PDF](lectures/lecture05/lecture05.pdf) | — |
|      | Thu, Feb 25 | `L` | Intro to agentic AI | TBA | TBA |
|  9   | Tue, Mar 2  | `L` | Stochastic processes & wealth dynamics | [Notebook](lectures/lecture06/lecture06.ipynb), [PDF](lectures/lecture06/lecture06.pdf) | — |
|      | Thu, Mar 4  | `W` | Stochastic processes & wealth dynamics | [Notebook](workshops/workshop06/workshop06.ipynb), [PDF](workshops/workshop06/workshop06.pdf) | TBA |

### Part 3 — Working with macroeconomic and financial data

| Week | Date        | L/W | Topic | Notes & Exercises | Solutions |
|------|-------------|-----|-------|-------------------|-----------|
|  10  | Tue, Mar 9  | `L` | pandas for macro and finance | [Notebook](lectures/lecture07/lecture07.ipynb), [PDF](lectures/lecture07/lecture07.pdf) | — |
|  11  | Tue, Mar 16 | `L` | Introduction to scikit-learn | [Notebook](lectures/lecture08/lecture08.ipynb), [PDF](lectures/lecture08/lecture08.pdf) | — |
|      | Thu, Mar 18 | `W` | Introduction to scikit-learn | [Notebook](workshops/workshop08/workshop08.ipynb), [PDF](workshops/workshop08/workshop08.pdf) | TBA |
|  13  | Tue, Mar 30 | `L` | Regression models | [Notebook](lectures/lecture09/lecture09.ipynb), [PDF](lectures/lecture09/lecture09.pdf) | — |
|      | Thu, Apr 1  | `W` | Regression models | [Notebook](workshops/workshop09/workshop09.ipynb), [PDF](workshops/workshop09/workshop09.pdf) | TBA |
|  14  | Tue, Apr 6  | `L` | Classification models | [Notebook](lectures/lecture10/lecture10.ipynb), [PDF](lectures/lecture10/lecture10.pdf) | — |
|      | Thu, Apr 8  | `W` | Classification models | TBA | TBA |


## Assessment

|                        | Handout date    | Due date                |
|------------------------|-----------------|-------------------------|
| Mandatory assignment 1 | —               | Fri, January 29         |
| Mandatory assignment 2 | Thu, February 4 | Wed, February 10        |
| Group term paper 1     | Thu, March 4    | Wed, March 10           |
| Group term paper 2     | Thu, April 8    | Wed, April 21           |
| Group presentations    | —               | Last week of April |


## Guides

See the [guides/](guides/README.md) folder for instructions on how to
install Miniforge (Python), Visual Studio Code, and git version control.


## Forking & Cloning

### Forking

- Click on the `Fork` icon to fork this repository (create your own personal copy)
- In the future, you need to click on `Sync Fork` to get new commits made to this repository into your forked version.

### Cloning

1. Click on the green `Code` icon to clone the repository to your computer
2. Select HTTPS or SSH depending on your authentication method (SSH keys will only work if you have configured them) and copy the URL.
3. You can clone the repository directly in Visual Studio Code, or use the command line:

    _Using HTTPS (no SSH key configured):_
    ```bash
    git clone https://github.com/richardfoltyn/FIE463-V27.git
    ```
    _Using SSH keys:_
    ```bash
    git clone git@github.com:richardfoltyn/FIE463-V27.git
    ```


## Creating a Conda environment

Using the Miniforge Prompt (Windows) or Terminal (macOS), you can use
the environment definition file ([environment.yml](environment.yml)) provided in this repository to create
a conda environment called `FIE463`:
```bash
conda env create -f environment.yml
```
Note that you first need to change to the directory where `environment.yml` is located for this to work.

If you don't know how to locate the `environment.yml` file on your system,
you can also download it directly from GitHub and create the environment in one step:
```bash
curl -O https://raw.githubusercontent.com/richardfoltyn/FIE463-V27/main/environment.yml
conda env create -f environment.yml
```


## Additional resources

### Getting started with Python

- [SKL401 — Introduction to Python](https://www.nhh.no/skl401) offers self-paced
  video lessons and practice exercises from NHH.
- [Think Python](https://allendowney.github.io/ThinkPython/index.html) by Allen B.
  Downey introduces programming through examples and exercises in Jupyter notebooks.
- [Python for Everybody](https://www.py4e.com/book.php) by Charles R. Severance
  introduces Python with a focus on data analysis. The book is available online
  and as a PDF.

### Statistical learning with Python

- [An Introduction to Statistical Learning with Applications in Python](https://www.statlearning.com/)
  is a free textbook with a Python lab in each chapter. Chapters 3–6 cover
  regression, classification, cross-validation, and regularization for Part 3
  of FIE463. The authors provide
  [Jupyter notebooks, slides, and datasets](https://www.statlearning.com/resources-python).
- Stanford's [Statistical Learning with Python](https://www.edx.org/learn/python/stanford-university-statistical-learning-with-python)
  course on edX includes video lectures and Python labs. The
  [Python lab videos](https://www.youtube.com/playlist?list=PLoROMvodv4rNHU1-iPeDRH-J0cL-CrIda)
  are also available on YouTube.
- The [scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html)
  covers the models and methods used in Part 3.

### Python for economics and finance

- [QuantEcon lectures](https://quantecon.org/lectures/) cover Python programming
  for economics and finance and quantitative economics at introductory and
  advanced levels.
- [Introduction to Programming and Numerical Analysis](https://sites.google.com/view/numeconcph-introprog/home)
  at the University of Copenhagen includes Python exercises on microeconomic
  and macroeconomic models.

## License

This material is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-nc-sa/4.0/),
except for the data files contained in the `data/` folder, which
fall under the terms imposed by the original content creators.
