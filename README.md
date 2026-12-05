# Library-Management-System
Library Management System using C programming
## Project Overview

The Library Management System is a console-based application developed using the C programming language. It helps librarians manage book records, issue books, return books, and maintain library information efficiently.

This project uses structures, functions, arrays, and file handling to store and manage library records.

## Objectives

- To manage book information efficiently.
- To add, update, and remove book records.
- To search books by ID and name.
- To issue books to library users.
- To maintain book return records.
- To display available and issued books.
- To save and load library data using file handling.

## Features

1. **Add New Book** – Add book details such as Book ID, Title, Author, and Quantity.
2. **Remove Book** – Remove existing book records.
3. **Update Book Details** – Modify book information.
4. **Search Book** – Search books using Book ID, Book Name, or Author Name.
5. **Issue Book** – Issue books to library users.
6. **Return Book** – Update book return information.
7. **List Issued Books** – Display issued book records.
8. **Show All Books** – Display all available book details.
9. **Save Book** – Store book information in files.
10. **Exit** – Exit the application.

## Workflow Steps

1. The program starts and loads previously saved library data.
2. The main menu is displayed.
3. The user selects an operation.
4. Book records are managed using structures and arrays.
5. The user can Add, Display, Search, Update, and Remove books.
6. The system checks book availability before issuing a book.
7. The user enters the required book and user details.
8. The system records the Issue Date and Due Date.
9. When a book is returned, the system records the Return Date.
10. If the book is returned late, the system calculates the fine amount.
11. The available book quantity is updated during issue and return operations.
12. The Save option stores book and issue records into files.
13. The user can select the Exit option to close the application.
14. The program continues running until the user selects Exit.

## Technologies Used

- Programming Language: C
- Compiler: GCC
- Operating System: Linux 
- Editor: Vi Editor
- Build Tool: Makefile

## Concepts Used

- C Programming
- Structures
- Arrays
- Functions
- Modular Programming
- Header Files
- File Handling
- Data Storage and Retrieval

## Project Structure

```text
LibraryManagementSystem/
│
├── library.c
├── add.c
├── update.c
├── remove.c
├── search.c
├── issue.c
├── return.c
├── list.c
├── show.c
├── save.c
├── load.c
├── exit.c
├── Makefile
└── README.md
```

## File Handling

The project uses file handling to store and retrieve library information.

- Save book details into a file.
- Load previously saved records.
- Maintain book and issue information.

## Conclusion

The Library Management System is a simple and useful C programming project that helps manage library operations. Through this project, I gained practical knowledge of structures, arrays, functions, modular programming, and file handling in C.


GitHub: [jayapriya184](https://github.com/jayapriya184)
