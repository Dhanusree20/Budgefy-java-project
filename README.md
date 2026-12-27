Add a VS Code-ready Java console application (Budgefy) for managing monthly budgets:
- Model `Budget` and `DataFile` with `Serializable` support for storing budget records.
- Implement `BudgetService` with CRUD operations (create, view, update limit, delete), input validation, and auto-incrementing IDs.
- Add `FileHandler` to persist and load records using `budget-data.dat`.
- Build `Main` with an interactive `Scanner`-based CLI menu.
```[cite: 1, 2, 3, 4, 5, 6]

---

### 2. About the Project (README Summary)

**Budgefy** is a lightweight, command-line Java budget tracker designed to run in VS Code without external dependencies[cite: 1, 2, 3, 4, 5].

* **Core Features**
  * Create monthly budgets with a category and positive spending limit
  * View all saved budgets formatted with ID, month, category, and amount in `Rs.`
  * Update existing budget limits by ID
  * Delete budget entries by ID
  * Automatic local persistence via Java object serialization (`budget-data.dat`)[cite: 1, 2, 3, 4, 5, 6]
* **Project Architecture**
  * `Main.java` — CLI entry point and menu loop
  * `BudgetService.java` — Business logic, ID generation, validation, and save triggers
  * `Budget.java` — Serializable budget entity
  * `DataFile.java` — Serializable container holding `ArrayList<Budget>`
  * `FileHandler.java` — Binary read/write handler for `budget-data.dat`[cite: 1, 2, 3, 4, 5, 6]

---

### 3. Where to Upload & How to Organize in GitHub

Upload these files to a **new GitHub repository** (for example, `budgefy-java-cli`), ideally inside a `src/` folder if you plan to expand it, or at the repository root if you want a quick VS Code setup:

```text
budgefy-java-cli/
├── .gitignore
├── README.md
└── src/
    ├── Budget.java
    ├── BudgetService.java
    ├── DataFile.java
    ├── FileHandler.java
    └── Main.java
