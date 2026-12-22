# Hospital Management System

A menu-based hospital management system in Python, built as a Data Structures course project. The data structure logic is written in the project itself, with no external libraries.

## Features

- Register, search and delete patient records
- List all patients sorted by ID
- Manage a first come, first served waiting list
- Treat the next patient and save a doctor's note
- View a patient's visit history, newest first
- Undo the last action

## Data Structures Used

| Concept | Used for |
|---|---|
| Sorted array | Patient records |
| Binary search | Finding a patient by ID |
| Circular queue | Waiting list |
| Stack | Undo and visit history |

## How to Run

Requires Python 3.6 or newer.

```bash
python hms.py
```

Six sample patients are loaded at startup.

## Limitations

- Data is not saved after the program closes
- Holds up to 100 patients
- No priority for emergency patients

## Team

- Sheikh Muhammad Saad
- Fiza Khan
- Muhammad Hafeez
