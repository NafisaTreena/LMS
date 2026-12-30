# Library Management System (LMS)

A console-based Library Management System written in C++. It supports basic book and member management, borrowing and returning books, sorting and searching, and finding the shortest path between members in a sample library graph.

## Features

- **Login Screen**: Welcome screen and credential check (`LoginSystem`).
- **Book Management** (`BookList`):
  - Add books (stored in a singly linked list and appended to `books.txt`).
  - Display books from `books.txt`.
  - Sort books by title using Quicksort and search by title using Binary Search.
- **Member Management** (`MemberList`):
  - Add members (stored in a singly linked list and appended to `members.txt`).
  - Display members from `members.txt` along with their borrowed book count for the current session.
  - Borrow and return books (tracked per member in memory).
  - Search members by ID.
- **Member Graph** (`LibraryGraph`):
  - Find the shortest path between two members using Dijkstra's algorithm on a pre-populated sample graph (`1-2`, `1-3`, `2-4`, `3-4`, `4-5`).

## Project Structure

```text
.
├── Library Management System.cpp   # Main C++ source file
├── books.txt                       # Sample book records (id,title,author)
├── members.txt                     # Sample member records (id,name)
├── Library Management System.exe   # Prebuilt Windows executable
└── Library Management System.o     # Prebuilt object file
```

## Requirements

- **Operating System**: Windows (the code includes `<conio.h>` and `<windows.h>` and uses `system("cls")`, `getch()`, and `Sleep()`).
- **Compiler**: Any C++11-compatible Windows compiler (e.g., MinGW-w64 `g++`, Dev-C++, or Code::Blocks).

> **Note:** This program does not compile natively on Linux or macOS without replacing the Windows-specific headers and functions (`<conio.h>`, `<windows.h>`, `system("cls")`, `getch()`, `Sleep()`).

## Build and Run (Windows)

### Using MinGW / `g++`

Open Command Prompt or PowerShell in the project directory:

```bash
g++ -std=c++11 "Library Management System.cpp" -o "Library Management System.exe"
".\Library Management System.exe"
```

### Using Code::Blocks or Dev-C++

1. Open `Library Management System.cpp`.
2. Ensure your compiler flags support **C++11** or newer.
3. Build and run the project from the same folder containing `books.txt` and `members.txt`.

## Usage

On launch, press any key on the welcome screen, then sign in using one of the demo accounts defined in `LoginSystem::authenticateUser()`:

- Usernames: `treena`, `takia`, `arjina`
- Password: `123456` (fixed 6-character masked input)

After logging in, the main menu provides the following options:

1. Add Book
2. Add Member
3. Display Books
4. Display Members
5. Borrow Book
6. Return Book
7. Search Book by Title
8. Search Member by ID
9. Find Shortest Path Between Members
10. Exit

## Data File Format

Both data files are comma-separated plain text files stored in the working directory:

- `books.txt`: `id,title,author`
  ```text
  13,OOP,FARZANA
  12,DSA,SUMAN
  ```
- `members.txt`: `id,name`
  ```text
  14,TAKIA
  1,TREENA
  4,ARJINA
  ```

### Current Persistence Behavior

- `Display Books` and `Display Members` read directly from `books.txt` and `members.txt`.
- On startup, existing entries from `books.txt` and `members.txt` are **not** loaded into the in-memory linked lists, so borrowing, returning, and searching only apply to books and members added during the current session.

## Contributing

Contributions are welcome! A few helpful areas to start with:

- Improve input and file-data validation (e.g., handling malformed lines or non-numeric menu input).
- Load `books.txt` and `members.txt` into memory on startup and persist borrowed state.
- Keep generated `.exe` and `.o` files out of pull requests — contribute source changes only (a `.gitignore` is included for this).
