# To-Do List Manager

A Python-based task management application available in both a Command-Line Interface (CLI) and a Streamlit web interface. It allows users to create, view, update, search, and delete tasks with persistent local storage in a JSON file.

## Features
- **Add Tasks:** Trims extra spaces and prevents empty or duplicate task names (case-insensitive).
- **View Tasks:** Displays all saved tasks along with their index number and current status (`Pending` or `Completed`).
- **Update Status:** Easily toggle tasks between `Pending` and `Completed`.
- **Delete Tasks:** Remove tasks by number with a built-in confirmation prompt.
- **Search Tasks:** Find tasks using case-insensitive partial name matching.
- **Persistent Storage:** Automatically saves all task changes to `tasks.json` and migrates legacy string-based entries into structured dictionaries.

## Project Structure
```text
python-project/
├── main.py                  # Terminal / CLI version of the To-Do List Manager
├── app.py                   # Streamlit web application version
├── tasks.json               # Local JSON database storing task records
├── requirements.txt         # External dependencies (Streamlit)
├── HLD_m0ZGu5.md            # High-Level Design (HLD) documentation
└── LLD_Line_by_Line_jpQ89p.md # Low-Level Design (LLD) line-by-line code guide
# python-project