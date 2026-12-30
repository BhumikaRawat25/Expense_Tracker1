# Expense Tracker

A simple **Expense Tracker** built with Python and Streamlit that allows users to record, view, and manage their personal expenses through an interactive web interface.

This project focuses on strengthening fundamental Python programming concepts, including **functions, loops, conditional statements, input validation, and file handling**. Instead of using a database, it stores expense records in a plain `.txt` file, making it a beginner-friendly introduction to data management in Python.

The project combines Python's core logic with Streamlit to provide a simple and user-friendly experience.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?logo=streamlit&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-Text%20File-lightgrey)
![Project](https://img.shields.io/badge/Project-Beginner%20Friendly-success)

---

## Features

- **Add Expenses:** Record personal expenses by entering relevant details.
- **View Expenses:** Display previously recorded expense entries.
- **Manage Expenses:** Access and manage expense records through the interface.
- **File-Based Storage:** Save expense data in a plain `.txt` file without requiring a database.
- **Interactive Web Interface:** Use Streamlit to interact with the expense tracker through a browser.
- **Input Validation:** Use Python conditional statements to handle basic input checks.
- **Simple and Lightweight:** Built using fundamental Python concepts and minimal dependencies.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming logic and expense management |
| Streamlit | Interactive web-based frontend |
| Text File (`.txt`) | Persistent storage of expense records |
| Git & GitHub | Version control and project hosting |

---

## Project Structure

The project follows a simple structure that separates the backend logic, frontend interface, and stored expense data.

```bash
Expense-Tracker/
│
├── app.py              # Streamlit frontend application
├── expense_tracker.py  # Core Python backend logic
├── expenses.txt        # File used to store expense records
├── requirements.txt    # Project dependencies
└── README.md           # Project documentation
```

**File descriptions:**

- `app.py`: Contains the Streamlit interface through which users interact with the expense tracker.
- `expense_tracker.py`: Contains the core expense management logic implemented using Python fundamentals.
- `expenses.txt`: Stores expense records in plain text format.
- `requirements.txt`: Lists the Python packages required to run the project.
- `README.md`: Provides project documentation and setup instructions.

*Note: The filenames above represent the suggested project structure. Adjust them if your actual repository uses different filenames.*

---

## Prerequisites

Before running the project, make sure you have the following installed:

1. **Python 3.8 or above**
2. **pip** (Python package manager)
3. **Git** (optional, for cloning the repository)
4. A code editor such as VS Code or PyCharm

You can check your Python installation using:

```bash
python --version
```

Check pip using:

```bash
pip --version
```

---

## Installation

Follow these steps to set up the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Expense-Tracker.git
```

Replace `your-username` with your GitHub username.

### 2. Navigate to the project directory

```bash
cd Expense-Tracker
```

### 3. Create a virtual environment (recommended)

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 5. Install dependencies

Create a `requirements.txt` file containing:

```txt
streamlit
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## How to Run

Once the installation is complete, launch the Streamlit application using the following command:

```bash
streamlit run app.py
```

Alternatively, you can use:

```bash
python -m streamlit run app.py
```

After running the command:

1. Streamlit will start a local development server.
2. Open the local URL displayed in your terminal (usually `http://localhost:8501`).
3. The Expense Tracker interface will appear in your browser.
4. You can now interact with the application.

To stop the application, press `Ctrl + C` in the terminal.

---

## Usage

The Expense Tracker provides a simple web interface for managing personal expense records.

### Basic Walkthrough

**1. Open the application**

Run the Streamlit application and access it through your browser.

**2. Add an expense**

Use the expense entry section to provide the required information, such as:

- Expense name or description
- Expense amount
- Other available expense details

Submit the entry to save the expense.

**3. View recorded expenses**

Navigate to the expense display section to view previously saved records.

**4. Manage expenses**

Use the available interface options to manage expense records according to the functionality implemented in the application.

**5. Check saved data**

Expense records are stored in `expenses.txt`, allowing previously saved entries to be loaded again when the application is restarted.

*The exact input fields and management options depend on the implementation of the application.*

---

## How Data Is Stored

This project uses **file handling in Python** to store expense records instead of relying on a database.

All expense information is saved in a plain text file named:

```bash
expenses.txt
```

### How It Works

1. When a user adds an expense, the frontend collects the input.
2. The input is passed to the backend logic.
3. Python file-handling operations write the expense information into `expenses.txt`.
4. When expenses need to be displayed, the backend reads the stored records from the file.
5. The retrieved information is returned to the Streamlit interface for display.

### Example of Stored Data

The following is an illustrative example of how expense records might appear in the text file:

```txt
Food,250
Transport,100
Shopping,500
```

The actual format depends on how records are written by the backend.

### Why Use a Text File?

Using a plain text file provides several advantages for a beginner-level project:

- Easy to understand and implement.
- No database configuration required.
- Demonstrates Python file-handling operations.
- Allows data to persist between application runs.
- Makes it easier to understand how information is stored and retrieved.

**Limitation:** Text files are not ideal for large applications or complex data management. They also require careful handling of file access and data formatting.

---

## Python Concepts Demonstrated

One of the main objectives of this project is to demonstrate how fundamental Python programming concepts can be used to build a practical application.

### 1. Functions

Functions are used to divide the program into smaller, reusable blocks of code.

For example, the backend can organize its logic into functions responsible for:

- Adding a new expense.
- Reading existing expense records.
- Displaying expense information.
- Validating user input.
- Managing expense data.

This makes the code easier to understand, maintain, and debug.

### 2. Loops

Loops are used to process multiple expense records efficiently.

For example:

- Iterating through stored expense records.
- Displaying multiple expenses.
- Reading lines from the text file.
- Processing records one by one.

A `for` loop can be used to process each expense entry:

```python
for expense in expenses:
    print(expense)
```

### 3. Conditional Statements

Conditional statements (`if`, `elif`, and `else`) help the application make decisions.

They can be used for:

- Checking whether an expense amount is valid.
- Handling empty or incorrect inputs.
- Determining which operation the user wants to perform.
- Handling different application or menu choices.
- Displaying appropriate messages based on user actions.

Example:

```python
if amount > 0:
    print("Valid expense amount")
else:
    print("Please enter a valid amount")
```

### 4. File Handling

Python file handling is used to save and retrieve expense records.

Common file operations include:

- Opening a file using `open()`.
- Writing data using `write()`.
- Reading data using `read()` or `readlines()`.
- Closing files or using the `with` statement for automatic file closure.

Example:

```python
with open("expenses.txt", "a") as file:
    file.write("Food,250\n")
```

### 5. Variables and Data Types

Variables store information such as expense descriptions and amounts.

The project uses basic Python data types, including:

- Strings for expense descriptions.
- Integers or floats for expense amounts.
- Lists for handling multiple records.
- Boolean values where necessary for validation and decision-making.

### 6. Input Validation

Input validation helps prevent invalid information from being stored.

For example, conditional statements can check whether an expense amount is positive and whether required fields contain valid information.

### 7. Frontend and Backend Integration

The project demonstrates how a Python backend can work together with a web interface.

- The **backend** handles the core expense management logic and file operations.
- The **frontend** uses Streamlit to collect user input and display information.
- The frontend calls backend functions to perform operations on expense records.

This separation helps keep the application organized and makes individual parts easier to maintain.

---

## Future Improvements

Although this project focuses on Python fundamentals, several improvements could be introduced in the future:

- **Expense Categories:** Organize expenses into categories such as food, travel, shopping, and bills.
- **Expense Summary:** Calculate and display total expenses.
- **Date Filtering:** Allow users to view expenses based on specific dates or periods.
- **Search Functionality:** Search for specific expense records.
- **Edit and Delete Options:** Provide more flexibility when managing existing records.
- **Data Visualization:** Add charts and graphs using Streamlit's visualization features.
- **Improved Data Storage:** Introduce SQLite or another database for more structured storage.
- **Error Handling:** Implement exception handling to manage file-related errors and invalid inputs.
- **Export Functionality:** Allow users to download expense records in CSV format.
- **Improved User Interface:** Enhance the Streamlit layout and overall user experience.

These improvements could help evolve the project from a basic Python application into a more complete personal finance management tool.

---

## License

This project is currently available under the **[CHOOSE YOUR LICENSE]** license.

You can replace this section with your preferred license, such as:

- MIT License
- Apache License 2.0
- GNU General Public License v3.0

If you choose the MIT License, create a `LICENSE` file in the repository and include the official MIT License text.

---

**Author:** [Your Name]

**GitHub:** [Your GitHub Profile](https://github.com/your-username)

*Built as a hands-on project to practice Python fundamentals, file handling, and Streamlit application development.*
