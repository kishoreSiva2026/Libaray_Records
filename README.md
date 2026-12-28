Library Management System in C
A simple C project for managing library books, issuing/returning records, calculating fines, and storing data in files.
What It Does
  1.Book Management: Add, update, delete, search, and view book details.
  2.Issue & Return: Tracks who took which book, automatically creates issue and due dates (7-day period).
  3.Late Fine Calculation: Calculates ₹5/day fine if returned past the due date.
  4.Data Saving: Saves book catalog and borrow records to binary files (books.dat and issued_books.dat).
System Options:
1.Add New Book
2.Update Book Details (by ID / Name)
3.Remove Book (by ID / Name)
4.Search Book (by ID / Name / Author)
5.View All Books
6.Issue Book
7.Return Book
8.List Issued Books
9.Save
10.Exit
Rules Built In
Due Date*: Fixed at 7 days from the date of issue.
Fine*: ₹5 for each day overdue.
Stock Count*: Decreases by 1 when issued, increases by 1 when returned.
How to Run
Open terminal in the project folder.
Compile the program: bash gcc main.c -o lms
Run the application: bash ./lms
