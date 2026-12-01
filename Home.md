Library Management System – Project Wiki

1. Project Overview

This project is a Library Management System developed using Python. It provides a graphical user interface that allows users to manage books, search the collection, borrow books and process returns.

The application uses an SQLite database to store book and borrowing information.**__

2. Project Objectives

- Develop a functional Library Management System.
- Implement searching and sorting algorithms.
- Use suitable data structures to manage book records.
- Provide a graphical user interface.
- Store information persistently using SQLite.
- Test the functionality and performance of the system.

3. Technologies Used

Python (Main programming language)

Tkinter (Graphical user interface)

SQLite (Database management)

unittest (Automated testing)

Git (Version control)

GitHub (Source code hosting)

Visual Studio Code (Development environment

4. Main Features

1.Add new books.

2.Remove books where database constraints allow deletion.

3.Search for books by title and author.

4.Sort books alphabetically using Merge Sort.

5.Borrow books.

6.Return books.

7.Prevent duplicate borrowing.

8.Preserve borrowing history.

9.Store information between application sessions.

5. Algorithms

Linear Search
Used for searching books by title or author. It checks the collection sequentially.

Merge Sort
Used to sort books alphabetically by title.

6. Data Structures

- Dictionary: Stores books using ISBN as the key.
- List: Maintains the collection of book objects.
- SQLite tables: Store book and loan records persistently.

7. Testing

The project includes automated tests for searching, sorting and larger datasets.

The latest recorded automated test run passed all six tests.

The performance test was also increased to one million book objects.

8. Known Design Decisions

Books with borrowing history cannot be deleted because the database preserves the relationship between books and loan records.

Binary Search is currently tested separately rather than being available through the graphical interface.