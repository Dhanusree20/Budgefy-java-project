# Budgefy - Java CLI Budget Manager

A simple, dependency-free Java console application built to run in VS Code for tracking monthly budgets with local file persistence.

## Features
- **Create Budget:** Add a new monthly budget with a category and positive spending limit.
- **View Budgets:** List all saved budget records with ID, month, category, and formatted amount (`Rs.`).
- **Update Budget Limit:** Modify the spending limit for an existing budget by ID.
- **Delete Budget:** Remove a budget record by ID.
- **Auto-Save Persistence:** Automatically saves and loads data using Java object serialization (`budget-data.dat`).

## Project Structure
```text
src/
├── Main.java           # Interactive CLI menu and user input handling
├── BudgetService.java  # Business logic, validation, ID generation, and CRUD operations
├── Budget.java         # Serializable budget model
├── DataFile.java       # Serializable wrapper storing ArrayList<Budget>
└── FileHandler.java    # Reads and writes budget-data.dat
