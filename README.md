# Interactive Personal Data Collector

A beginner-friendly Python command-line project that collects basic
personal information, displays the values with their Python data types
and runtime memory addresses, and estimates the user's birth year from
their age.

## Features

-   Collects the user's name.
-   Collects age as an integer.
-   Collects height in meters as a floating-point number.
-   Collects a favourite number as an integer.
-   Displays each value, its Python data type, and its runtime memory
    address using `type()` and `id()`.
-   Calculates an approximate birth year using the fixed year `2026`.

## Requirements

-   Python 3.6 or later (the program uses f-strings).
-   A terminal or command prompt.

No third-party Python packages are required.

## Project structure

``` text
personal-data-collector/
├── main.py
└── README.md
```

## How to run

1.  Install Python 3 if it is not already installed.

2.  Download or clone this repository.

3.  Open a terminal in the project directory.

4.  Run:

    ``` bash
    python main.py
    ```

    On some systems, use:

    ``` bash
    python3 main.py
    ```

5.  Enter your name, age, height in meters, and favourite number when
    prompted.

## Example

``` text
Welcome to the Interactive Personal Data Collector!
Please enter your name: Alex
Please enter your age: 23
Please enter your height in meters: 1.75
Please enter your favourite number: 7

Thank you! Here is the information we collected:

Name: Alex (Type: <class 'str'>, Memory Address: ...)
Age: 23 (Type: <class 'int'>, Memory Address: ...)
Height: 1.75 (Type: <class 'float'>, Memory Address: ...)
Favourite Number: 7 (Type: <class 'int'>, Memory Address: ...)

Your birth year is approximately: 2003 (based on your age of 23)

Thank you for using the Personal Data Collector. Goodbye!
```

The memory-address values shown by `id()` are illustrative: their actual
values depend on the Python runtime and may differ each time the program
runs.

## Assumptions and notes

-   The program is intended to run interactively in a command-line
    environment.
-   The user enters a valid name, a whole-number age, a height that can
    be converted to a decimal number, and a whole-number favourite
    number.
-   Height is entered in meters.
-   Age is assumed to be a non-negative whole number. The current code
    does not validate this assumption or handle invalid numeric input.
-   The birth year is an estimate calculated as `2026 - age`. The
    program uses `2026` as a fixed year; it does not check the user's
    birthday or automatically update the year.
-   The displayed memory address is the value returned by Python's
    `id()` for that object during the current run. It is not a permanent
    identifier.
-   The program only displays the collected information. It does not
    save it to a file, database, or remote service.

## Concepts demonstrated

-   `input()` for reading user input.
-   Type conversion with `int()` and `float()`.
-   Python data types: `str`, `int`, and `float`.
-   `type()` for inspecting an object's type.
-   `id()` for retrieving an object's identity during program execution.
-   Variables, formatted strings (f-strings), and basic arithmetic.

## GitHub repository

To publish the project on GitHub:

1.  Create a new repository on GitHub (for example,
    `personal-data-collector`).

2.  Open a terminal in the folder containing `main.py` and `README.md`.

3.  Run the following commands, replacing the URL with your own
    repository URL:

    ``` bash
    git init
    git add main.py README.md
    git commit -m "Add interactive personal data collector"
    git branch -M main
    git remote add origin https://github.com/YOUR-USERNAME/personal-data-collector.git
    git push -u origin main
    ```

## License

No license has been specified for this project. Add a `LICENSE` file if
you intend to distribute it with explicit reuse permissions.
