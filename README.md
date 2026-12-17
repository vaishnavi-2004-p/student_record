# Student Record Management System

A menu-driven C program for managing student records using linked lists and file handling. It lets you add, view, modify, delete, sort, and save student data (Roll Number, Name, and Percentage).

## Features

- **Add Record (A/a):** Add a new student's roll number, name, and percentage.
- **Show List (S/s):** Print all student records in a formatted table.
- **Delete Record (D/d):** Remove a record by searching with either roll number or name.
- **Modify Record (M/m):** Find a student and update their roll number, name, or percentage.
- **Sort List (T/t):** Sort the records by name or percentage.
- **Save Data (V/v):** Save the current list to `studentdata.txt`.
- **Auto-Load:** Automatically loads saved records from `studentdata.txt` when the program starts.
- **Exit (E/e):** Gives you the option to save and exit, or exit without saving.

## Menu Layout

```text
    **** STUDENT RECORD MENU ****
  *--------------------------------*
  | A/a |     Add New Record       |
  +--------------------------------+
  | D/d |     Delete a Record      |
  | S/s |     Show the List        |
  | M/m |     Modify a Record      |
  | V/v |     Save                 |
  | T/t |     Sort the List        |
  | E/e |     Exit                 |
  +--------------------------------+
  Enter Your Choice:
```

## File Structure

- `main.c` - Entry point and menu loop
- `stud_add.c` - Adds new student records to the linked list
- `stud_show.c` - Displays all records
- `stud_del.c` - Deletes a record by roll number or name
- `stud_mod.c` - Modifies an existing record
- `stud_sort.c` - Sorts records by name or percentage
- `stud_load.c` - Loads saved records from `studentdata.txt`
- `stud_save.c` - Saves records to `studentdata.txt`
- `stud_exit.c` - Handles save/exit confirmation

## Compilation & Usage

Compile all the `.c` files using `gcc`:

```bash
gcc main.c stud_add.c stud_show.c stud_del.c stud_mod.c stud_sort.c stud_load.c stud_save.c stud_exit.c -o student_records
```

Run the program:

```bash
./student_records
```

## Note on GitHub Files

Before pushing to GitHub, avoid uploading temporary or compiled files (like `*.o`, `*.swp`, `.nfs*`, or the compiled executable). You can add them to a `.gitignore` file:

```text
*.o
*.swp
.nfs*
student_records
exe
```
