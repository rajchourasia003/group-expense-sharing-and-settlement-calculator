# group-expense-sharing-and-settlement-calculator
group expense calculator which will help in trip /restaurant
# GESC – Group Expense Sharing and Settlement Calculator

## 1. Project Introduction

GESC is a Python-based application developed to manage shared expenses among a group of people.

When friends, classmates or family members go on trips, have meals or purchase common items, different people may pay different amounts. Calculating everyone's share manually can become confusing.

This project helps users record expenses, calculate individual balances and find out who needs to pay whom.

## 2. Objectives

- To maintain a list of group members.
- To record expenses and payment details.
- To divide expenses equally among selected members.
- To calculate individual balances.
- To find out who owes money and who should receive money.
- To suggest simple settlement transactions.
- To store records using CSV files.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Main programming language |
| CSV | Data storage |
| Pathlib | File management |
| Collections | Balance calculation |
| VS Code | Development environment |

## 4. Features

1. Add new group members.
2. View all group members.
3. Record shared expenses.
4. Select the person who paid.
5. Select members sharing an expense.
6. Calculate individual balances.
7. Generate settlement suggestions.
8. Store data permanently in CSV files.

## 5. Project Folder Structure

```text
GESC/
│
├── main.py
├── members.csv
├── expenses.csv
└── README.md
```

## 6. Installation Requirements

- Python 3.9 or above
- Visual Studio Code or any Python editor
- Basic terminal or command prompt

No external Python packages are required.

## 7. How to Run the Project

**Step 1:** Install Python on your computer.

**Step 2:** Open the GESC project folder in VS Code.

**Step 3:** Make sure the following files are present:

- main.py
- members.csv
- expenses.csv

**Step 4:** Open the VS Code terminal.

**Step 5:** Run the following command:

```bash
python main.py
```

On Windows, you can also use:

```bash
py main.py
```

**Step 6:** Select an option from the displayed menu.

## 8. CSV File Structure

### members.csv

```csv
member_id,name
1,Aarav
2,Diya
3,Kabir
4,Meera
```

### expenses.csv

```csv
expense_id,description,amount,paid_by,shared_with
1,Dinner,1200.00,Aarav,Aarav|Diya|Kabir|Meera
2,Cab ride,600.00,Diya,Aarav|Diya|Kabir
3,Groceries,800.00,Kabir,Aarav|Kabir|Meera
```

## 9. Working Principle

The application follows these steps:

1. Users add members to the group.
2. The user records an expense.
3. The program identifies the payer and participants.
4. The total expense is divided equally among selected participants.
5. The program calculates each person's net balance.
6. Debtors and creditors are matched to generate settlement suggestions.

## 10. Important Assumptions

- All expenses are divided equally among selected participants.
- The payer can also be included in the expense-sharing list.
- All amounts are entered in Indian Rupees.
- The program only calculates settlements; it does not transfer money.

## 11. Limitations

- Only equal expense splitting is supported.
- The application currently uses a command-line interface.
- Data is stored locally.
- Multiple groups and different currencies are not supported.

## 12. Future Scope

- Development of a graphical user interface.
- Addition of custom expense-sharing ratios.
- Support for multiple groups.
- Generation of PDF expense reports.
- Database integration.
- Development of a web or mobile application.

## 13. Conclusion

The Group Expense Sharing and Settlement Calculator provides a simple way to manage common expenses among people. It reduces manual calculations and helps members understand their financial responsibilities.

The project also demonstrates practical applications of Python functions, loops, conditional statements, dictionaries and file handling.

---

**Project Name:** GESC  
**Project Type:** B.Tech Mini-Project  
**Programming Language:** Python  
**Storage:** CSV Files

**Student Details:** To be filled in before submission.
