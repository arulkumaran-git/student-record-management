# Student Record Management System

A simple, beginner-friendly **Student Record Management System** built with:

- **Backend:** Python Flask
- **Database:** SQLite (using Python's built-in `sqlite3` module — no ORM)
- **Frontend:** HTML, CSS, JavaScript (Jinja2 templates)

## Features

- 🏠 Home Dashboard with quick statistics
- 📋 View all students in a table
- ➕ Add new student
- ✏️ Edit existing student
- 🗑️ Delete student (with confirmation)
- 🔍 Search student by ID or Name
- ✅ Flash success / error messages
- 📱 Responsive, clean UI
- 🧭 Simple navigation bar

## Project Structure

```
Student_Record_Management/
│── app.py                  # Main Flask application
│── database.db             # SQLite database (auto-created on first run)
│── requirements.txt        # Python dependencies
│── README.md                # This file
│── templates/
│   ├── base.html            # Base layout (navbar, flash messages, footer)
│   ├── index.html           # Home dashboard
│   ├── students.html        # View / search students
│   ├── add_student.html     # Add student form
│   └── edit_student.html    # Edit student form
└── static/
    ├── css/
    │   └── style.css        # Stylesheet
    └── js/
        └── script.js        # Client-side JS (validation, confirmations)
```

## Student Fields

| Field         | Type   | Notes                         |
|---------------|--------|--------------------------------|
| Student ID    | Text   | Unique                         |
| Full Name     | Text   |                                 |
| Department    | Text   |                                 |
| Year          | Text   | 1st / 2nd / 3rd / 4th Year     |
| Email         | Text   | Must contain "@" and "."       |
| Phone Number  | Text   | Digits only, 7–15 digits       |

## Setup & Run Instructions

1. **Extract** the ZIP file and navigate into the project folder:

   ```bash
   cd Student_Record_Management
   ```

2. **(Recommended) Create a virtual environment:**

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application:**

   ```bash
   python app.py
   ```

5. Open your browser and visit:

   ```
   http://127.0.0.1:5000/
   ```

The SQLite database (`database.db`) and the `students` table are created automatically the first time you run the app, along with **5 sample student records**. If a `database.db` file is already bundled in this project, the app will simply reuse it (it only inserts sample data if the table is empty).

## Notes

- No external database server is required — everything runs on SQLite.
- No ORM (like SQLAlchemy) is used; all queries use Python's built-in `sqlite3` module directly.
- All forms include both **server-side** (Flask) and **client-side** (JavaScript) validation.
- Flash messages automatically fade out after a few seconds, and can also be dismissed manually.

## License

Free to use for learning and educational purposes.
