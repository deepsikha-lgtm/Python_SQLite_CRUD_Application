🗃️ Python SQLite CRUD Application

A simple Python console-based CRUD (Create, Read, Update, Delete) application that uses SQLite as its database engine.

This project demonstrates how to perform basic database operations such as inserting, fetching, updating, and deleting records using the sqlite3 module — all within an easy-to-understand class-based structure.

🚀 Features

✅ Insert Record — Add a new record with details like Name, Age, Gender, Address, Contact, and Mail.

✅ Fetch Record — Retrieve and display all records from the SQLite database.

✅ Update Record — Update individual fields (e.g., name, age, gender, etc.) based on record ID.

✅ Delete Record — Remove specific records from the database.

✅ Persistent Storage — Data is stored locally using an SQLite .db file.

🧰 Requirements

Prerequisites

Python 3.x (no additional installation for SQLite needed; it’s included by default)

Optional (for better viewing of data)

You may install tabulate to format output tables (not required for this script).

🗄️ Database Setup

No manual setup is needed! 🎉

The script automatically creates the SQLite database and the table if they don’t exist.

Table structure created by the program:

```
CREATE TABLE IF NOT EXISTS datas(
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    age INTEGER NOT NULL,
    gender TEXT NOT NULL,
    address TEXT NOT NULL,
    contact TEXT NOT NULL,
    mail TEXT NOT NULL
);
```

⚙️ How to Run the Program

Save the script as sqlite_crud.py.

Run the script using:

python sqlite_crud.py


Choose from the menu options:

1) Insert Record

2) Fetch Record

3) Update Record

4) Delete Record

🧩 Code Overview

Component	Description

Database class	Encapsulates all database operations

__init__()	Creates the database connection and table

insert_record()	Adds a new record to the database

fetch_record()	Displays all records

update_record()	Updates a specific field by ID

remove_record()	Deletes a record by ID

Main loop	Provides a simple text-based user interface

📊 Example Output
```
Table Created Successfully

1)Insert Record
2)Fetch Record
3)Update Record
4)Delete Record

Please Enter Your Operation: 1

Enter Your Name: Alice
Enter Your Age: 28
Enter Your Gender: Female
Enter Your Address: California
Enter Your Contact: 9876543210
Enter Your Mail: alice@example.com

Record Added Successfully
```

Fetching Records:
```
List of Records
---------------
(1, 'Alice', 28, 'Female', 'California', '9876543210', 'alice@example.com')
```

Updating Records:
```
1.Name
2.Age
3.Gender
4.Address
5.Contact
6.Mail

Which field you want to update?: 2
Enter Your ID: 1
Enter Your Age: 30
Update Successfully
```
🧠 Concepts Covered

SQLite database connection management

SQL commands execution via Python (INSERT, SELECT, UPDATE, DELETE)

Object-oriented programming (OOP) approach

Basic exception handling

🛠️ Possible Improvements

🔹 Add input validation for numeric and string fields

🔹 Add search functionality by name or contact

🔹 Use the tabulate library for formatted table output

🔹 Build a GUI using Tkinter or a Flask web interface

👩‍💻 Author

Developed by: Deepsikha G

📧 Email: deepsiguru@gmail.com

🌐 GitHub: https://github.com/deepsikha-lgtm/