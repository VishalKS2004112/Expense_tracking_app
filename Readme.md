# Expense Tracker 

A simple and user-friendly **expense tracker** built using Python.
This app allows you to record daily expenses, categorize them, and get a summary of your spending along with remaining budget insights.

---

## Features

* Add new expenses with name, amount, and category
* Predefined categories with emoji support
* Stores data in a CSV file (`expenses.csv`)
* Displays total spending by category
* shows total spent and remaining budget
* Calculates daily budget for the rest of the month
* Handles invalid input and file errors gracefully

---

## How to Run

1. Clone the repository:

```
git clone https://github.com/your-username/expense-tracker.git
```

2. Navigate to the project folder:

```
cd expense-tracker
```

3. Run the program:

```
python expense_tracker.py
```

---

## 🧾 Example Usage

```
🎯 Running Expense Tracker!
🎯 Getting User Expense
Enter expense name: Burger
Enter expense amount: 150

Select a category:
  1. 🍔 Food
  2. 🏠 Home
  3. 💼 Work
  4. 🎉 Fun
  5. ✨ Misc

Enter a category number [1 - 5]: 1
```

---

## 📊 Output Example

```
Expenses By Category 📈:
  🍔 Food: $150.00

💵 Total Spent: $150.00
✅ Budget Remaining: $1850.00
👉 Budget Per Day: $75.00
```

---

## 
* The app uses **UTF-8 encoding**, so emojis are fully supported.
* Data is stored in a simple CSV file — no database required.
