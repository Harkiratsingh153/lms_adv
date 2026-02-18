# Mini Learning Management System (LMS) – Console Edition

A simple, beginner-friendly **console-based** Learning Management System written in pure Python using object-oriented programming.

Now with **proper registration + login flow**:

- Students must **register** first (create username & password)
- No automatic account creation during login
- Teachers use pre-defined credentials

Great mini-project for learning:
- Classes & objects
- Lists & dictionaries
- Input validation
- Role-based access control
- Menu-driven console applications

## Features

### 🧑‍🏫 Teacher Role
- Add new courses (title + number of lessons)
- List all available courses + enrollment stats
- View list of students enrolled in any course
- Check detailed progress of any student

### 👩‍🎓 Student Role
- Browse all available courses
- Enroll in a course
- Update number of completed lessons
- View personal course progress (lessons done / total + %)

### Authentication
- Teachers: use pre-defined accounts
- Students: must **register** first → then **login**
- Username uniqueness check
- Case-insensitive username matching

## Default Teacher Accounts

| Username   | Password   |
|------------|------------|
| teacher1   | 1234       |
| admin      | admin      |

Students: Create your own account via option **3. Register as New Student**

## How to Run

### Requirements
- Python 3.6 or higher
- No external libraries needed

### Quick Start (Terminal)

1. Save the code as **`lms.py`**
2. Open terminal / cmd / PowerShell
3. Navigate to the folder:

   ```bash
   cd path/to/your/folder
