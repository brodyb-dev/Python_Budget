# Budget Tracker

Budget Tracker is a desktop program for recording personal income and expenses. It was written in Python in 2024 with the Tkinter toolkit. Records are kept in an Excel workbook, and the program draws charts from them.

## Features

- An entry form for income and expenses, with a date and one of seven categories: Groceries, Utilities, Rent/Mortgage, Entertainment, Transportation, Other and Income.
- A table of every record. Double-clicking a cell edits it, and a button deletes the selected row.
- Running totals for income, expenses and balance.
- A chart window with a pie chart of spending by category and a line chart of net income (income minus spending) for each month.
- Export of a single month to a CSV file.

Expenses are stored as negative amounts and income as positive amounts, so the balance is the sum of the column.

## Data storage

The program reads and writes `input_data.xlsx` in the same folder as `budget_tracker.py`, using the openpyxl library. The file is created on first run. CSV exports are written to that folder as `budget_data_<month>_<year>.csv`, for example `budget_data_3_2025.csv`. Both are listed in `.gitignore` so personal data is not committed.

## Requirements

Python 3 with Tkinter, plus openpyxl, matplotlib and NumPy.

```
pip install openpyxl matplotlib numpy
```

## Running

```
git clone https://github.com/brodyb-dev/Python_Budget.git
cd Python_Budget
python budget_tracker.py
```

## Credits

The dark theme is the [Forest ttk theme](https://github.com/rdbende/Forest-ttk-theme) by rdbende, included in `Forest-ttk-theme-master/` under the MIT License.

## License

MIT. See [LICENSE](LICENSE).
