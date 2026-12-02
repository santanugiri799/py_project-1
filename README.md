# Interactive Personal Data Collector 🐍

A beginner-friendly Python command-line application that collects basic
personal information, displays each value with its Python data type and
runtime identity, and estimates the user's birth year from their age.

## 📸 Project Output

The screenshot below shows an example run of the program in the macOS
terminal.

![Interactive Personal Data Collector output](output.png)

## ✨ Features

-   Collects the user's name.
-   Accepts age as an integer.
-   Accepts height in meters as a floating-point number.
-   Collects a favourite number as an integer.
-   Displays each entered value along with its Python data type using
    `type()`.
-   Displays each object's runtime identity using `id()`.
-   Estimates the user's birth year using the fixed year `2026`.

## 🛠️ Technologies Used

-   **Language:** Python
-   **Concepts:** Variables, user input, type conversion, data types,
    `type()`, `id()`, f-strings, and arithmetic operations.

## 📁 Project Structure

``` text
personal-data-collector/
├── main.py
├── output.png
└── README.md
```

## ⚙️ Requirements

-   Python 3.6 or later (the program uses f-strings).
-   A terminal or command prompt.

No third-party Python packages are required.

## ▶️ How to Run

1.  Install Python 3 if it is not already installed.

2.  Download or clone this repository.

3.  Open a terminal in the project directory.

4.  Run the program:

    ``` bash
    python3 main.py
    ```

    On systems where `python` points to Python 3, you can use:

    ``` bash
    python main.py
    ```

5.  Enter your name, age, height in meters, and favourite number when
    prompted.

## 💻 Example Output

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

> **Note:** The values returned by `id()` are runtime-specific. They may
> differ between program executions and are not permanent memory
> addresses.

## 🧠 Python Concepts Demonstrated

  Concept      Purpose
  ------------ ------------------------------------------------------
  `input()`    Reads information entered by the user.
  `int()`      Converts input into a whole number.
  `float()`    Converts input into a decimal number.
  `type()`     Shows the data type of a value.
  `id()`       Returns an object's identity during the current run.
  Variables    Store the collected information.
  f-strings    Format values in the output.
  Arithmetic   Calculates an approximate birth year.

## 📝 Assumptions and Notes

-   The application is designed to run interactively in a command-line
    environment.
-   The user is expected to enter a valid name, a whole-number age, a
    height that can be converted to a decimal number, and a whole-number
    favourite number.
-   Height should be entered in meters.
-   The age is assumed to be a non-negative whole number. The current
    program does not validate invalid input.
-   The estimated birth year is calculated as `2026 - age`. It does not
    account for whether the user's birthday has occurred yet in 2026.
-   The program displays the collected information but does not save it
    to a file, database, or remote service.

## 🚀 Future Improvements

-   Add input validation and helpful error messages.
-   Calculate the birth year using the current year automatically.
-   Save collected information to a text or JSON file.
-   Allow the user to run the data collection again without restarting
    the program.

## 🐙 GitHub Setup

To publish this project on GitHub:

1.  Create a new repository, for example, `personal-data-collector`.

2.  Open a terminal in the project folder.

3.  Run the following commands, replacing the URL with your own
    repository URL:

    ``` bash
    git init
    git add main.py README.md output.png
    git commit -m "Add interactive personal data collector"
    git branch -M main
    git remote add origin https://github.com/YOUR-USERNAME/personal-data-collector.git
    git push -u origin main
    ```

## 📄 License

No license has been specified for this project. Add a `LICENSE` file if
you want to define permissions for reuse and distribution.
