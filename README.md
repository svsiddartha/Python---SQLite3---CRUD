# Shoe Store CRUD Operations (Python + SQLite)

A beginner-friendly command-line project that demonstrates **Create,
Read, Update, and Delete (CRUD)** operations using Python's built-in
`sqlite3` module.

## Project Overview

This project manages shoe-store inventory records in a local SQLite
database. Each shoe record stores its brand, type, gender category,
availability, price, and quantity.

The database file is `database1.db`, and the table is named `shoestore`.

## Technologies Used

-   **Python** --- application logic
-   **SQLite3** --- local database and SQL operations
-   **Tabulate** --- formats query results as a readable table

## Database Structure

The `shoestore` table contains these columns:

  -----------------------------------------------------------------------
  Column                  Data type               Description
  ----------------------- ----------------------- -----------------------
  `id`                    INTEGER PRIMARY KEY     Unique ID generated
                          AUTOINCREMENT           automatically

  `brand`                 TEXT NOT NULL           Shoe brand

  `type`                  TEXT NOT NULL           Shoe type or model
                                                  category

  `gender`                TEXT NOT NULL           Gender category

  `availble`              BOOL NOT NULL           Availability status
                                                  (stored by SQLite as an
                                                  integer)

  `price`                 REAL NOT NULL           Shoe price

  `quantity`              INTEGER                 Available stock
                                                  quantity
  -----------------------------------------------------------------------

## CRUD Operations

### 1. Create

The `CRUD_create()` function: - Accepts shoe details from the user. -
Inserts a new record using parameterized SQL (`?` placeholders). -
Commits the transaction to save the change.

### 2. Read

The `CRUD_read()` function: - Retrieves all records using
`SELECT * FROM shoestore`. - Uses `fetchall()` to collect the rows. -
Uses `tabulate` to display the results in a GitHub-style table.

### 3. Update

The `CRUD_update_quantity()` function is intended to: - Ask for a shoe
ID. - Accept a new quantity. - Update the matching record's quantity.

### 4. Delete

The `CRUD_delete()` function is intended to: - Ask for a shoe ID. -
Delete the matching record from the table.

## Setup and Execution

1.  Install Python.

2.  Install the required formatting library:

    ``` bash
    pip install tabulate
    ```

3.  Save the Python code in a file, for example, `shoestore.py`.

4.  Run the program:

    ``` bash
    python shoestore.py
    ```

5.  Call `create_table()` before performing CRUD operations so the table
    exists.

The SQLite database file is created automatically when the application
connects to `database1.db`.

## Concepts Practiced

-   Connecting Python to an SQLite database
-   Creating tables with SQL
-   Inserting records with parameterized queries
-   Fetching and displaying records
-   Updating and deleting records
-   Saving database changes with `commit()`
-   Checking affected rows with `cursor.rowcount`

## Important Fixes Before Running All Operations

The code shared for this project has a few issues to correct:

-   **Availability input:** `bool(input(...))` returns `True` for any
    non-empty input, including `"False"`. Parse accepted values such as
    `yes/no` or `1/0` explicitly.
-   **Update query:** SQLite does not support `IF EXISTS` at the end of
    an `UPDATE` statement. Use
    `UPDATE shoestore SET quantity = ? WHERE id = ?`.
-   **Delete input:** Replace `int(int("enter id : "))` with
    `int(input("enter id : "))`.
-   **Delete message:** Print `"row deleted"` after a successful
    deletion rather than `"row updated"`.

This project is a practical introduction to database connectivity and
CRUD operations with Python and SQLite.
