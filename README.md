
# 💰 Personal Expense Manager

A command-line Personal Expense Management System developed using **Python and Pandas**.

This project allows users to record and manage their daily expenses, organize transactions by category, view their most recent expense, and generate spending summaries.

It uses CSV files for persistent data storage and Pandas for structured data manipulation and financial calculations.

## 🎯 Problem

Managing personal expenses without a proper tracking system can make it difficult to understand spending habits and monitor financial activities.

Manually recording transactions and calculating total expenses can also become time-consuming.

**Personal Expense Manager** provides a simple command-line solution that helps users:

- Record daily expenses.
- Organize transactions by category.
- Track spending amounts.
- Review recent transactions.
- Calculate total expenses.
- Understand spending distribution across categories.

The main goal is to build a lightweight expense tracking application while practicing Python programming and data manipulation.

## 🛠️ Project Workflow

### 1. Application Initialization

- Imports required Python libraries.
- Defines the CSV filename.
- Defines the expense data columns.
- Initializes the command-line menu.

### 2. Data Loading

- Checks whether `expenses.csv` exists.
- Loads existing records into a Pandas DataFrame.
- Creates an empty DataFrame if no expense file exists.

### 3. Adding Expenses

Users enter:

- Expense category.
- Expense amount.
- Additional notes.

The application automatically records the current date.

### 4. Input Validation

The `get_valid_amount()` function:

- Converts user input into a numerical value.
- Rejects invalid numerical input.
- Prevents zero or negative amounts.
- Requests valid input until a positive number is entered.

### 5. Data Storage

- Adds new expense records to the DataFrame.
- Saves the updated records into `expenses.csv`.
- Preserves previously recorded transactions.

### 6. Expense Retrieval

Users can:

- View the latest recorded expense.
- Display a summary of expenses grouped by category.
- View total spending across all recorded transactions.

### 7. Command-Line Interaction

The application provides an interactive menu for selecting available operations.

## 🏆 Results

The project successfully implements a functional command-line expense tracker.

### Implemented Features

- Add new expense records.
- Automatically record transaction dates.
- Store expense categories.
- Record expense amounts and notes.
- Validate numerical input.
- Prevent non-positive expense amounts.
- Display the latest recorded expense.
- Calculate total expenses by category.
- Calculate overall spending.
- Save and retrieve data using CSV files.
- Provide an interactive command-line menu.

### Available Menu Options

| Option | Function |
|---|---|
| 1 | Add Expense |
| 2 | Show Latest Expense |
| 3 | Show Expense Summary |
| 4 | Exit |

No machine learning metrics or predictive performance benchmarks apply to this project because it is a rule-based data management application.

## 💡 Key Takeaways

Through developing this project, I gained practical experience in:

- Applying Python programming concepts to a real-world problem.
- Working with Pandas DataFrames.
- Reading and writing CSV files.
- Organizing structured financial data.
- Implementing reusable Python functions.
- Handling user input and validating numerical values.
- Performing data aggregation and grouping.
- Using `groupby()` and `sum()` for financial calculations.
- Managing persistent application data.
- Building interactive command-line applications.
- Handling basic exceptions using `try` and `except`.
- Organizing application logic into separate functions.

## ⚠️ Limitations

- The application currently uses CSV files instead of a database.
- Expenses cannot currently be edited or deleted.
- The application does not provide a graphical user interface.
- There is no budget planning or spending limit functionality.
- Advanced financial analytics are not implemented.
- Expense categories are entered manually.
- The application does not support multiple user accounts.
- No automatic monthly or yearly reports are available.
- Currency configuration is not implemented.
- The application does not currently provide data visualization.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and financial calculations |
| CSV | Data storage |
| `datetime` | Automatic expense date generation |
| `os` | File existence checking and file management |
| Git | Version control |
| GitHub | Repository hosting |

## ⚙️ Installation & Usage

### Prerequisites

- Python 3.8 or higher.
- pip package manager.

### 1. Clone the Repository

```bash
git clone https://github.com/aghamohammadrafipardis-tech/expense-manager.git
```

### 2. Navigate to the Project Directory

```bash
cd expense-manager
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

The main dependency is:

```text
pandas>=2.0.0
```

## 📖 What I Learned

This project helped me strengthen my understanding of Python and practical data management.

Key learning outcomes:

- Using Pandas for structured data manipulation.
- Managing CSV files as a persistent storage solution.
- Creating and modifying DataFrames.
- Performing aggregation and grouping operations.
- Validating user input.
- Handling invalid numerical values.
- Working with Python's `datetime` module.
- Using file system operations with `os`.
- Organizing code into reusable functions.
- Building interactive CLI applications.
- Applying Python to a practical financial management problem.

## 🚀 Future Improvements

Several improvements can make this application more powerful and practical.

### Application Features

- Add expense editing functionality.
- Implement expense deletion.
- Add expense search and filtering.
- Support custom expense categories.
- Introduce monthly and yearly summaries.
- Add budget planning and spending limits.
- Support multiple currencies.

### Data Analysis & Visualization

- Generate category-wise expense charts.
- Visualize monthly spending trends.
- Compare spending across different periods.
- Calculate average daily and monthly expenses.
- Identify the highest spending categories.
- Export financial reports to Excel and PDF.

### Technical Improvements

- Replace CSV storage with SQLite.
- Introduce Object-Oriented Programming.
- Add unit tests.
- Improve input validation.
- Implement structured error handling.
- Separate application logic from the user interface.
- Develop a graphical user interface.

## 📁 Project Structure

```text
expense-manager/
│
├── main.py
│
├── requirements.txt
│
├── sample_expenses.csv
│
├── .gitignore
│
└── README.md
```

### File Descriptions

| File | Description |
|---|---|
| `main.py` | Main application logic and command-line interface |
| `requirements.txt` | Python project dependencies |
| `sample_expenses.csv` | Sample expense records for testing |
| `.gitignore` | Files excluded from Git tracking |
| `README.md` | Project documentation |

**Runtime File:**

`expenses.csv` is created automatically when the application saves its first expense. It is used to store user-generated transactions.

## ▶️ How to Run

After installing the required dependencies, run:

```bash
python main.py
```

### Example Workflow

**1. Add an Expense**

```text
1. Add expense

Category: Food
Amount: 25.50
Notes: Lunch
```

**2. Show Latest Expense**

```text
Date: 2026-12-19
Category: Food
Amount: 25.5
Notes: Lunch
```

**3. Show Expense Summary**

```text
Food: 25.5
Total: 25.5
```

**4. Exit**

```text
4. Exit
```

*Note: The example above illustrates the expected interaction format. The displayed date and amounts depend on actual user input.*

## 👩‍💻 Author

**Pardis Aghamohammadrafi**

---

⭐ Thank you for visiting this project!

**Learning Python, exploring data, and building practical applications step by step.**
