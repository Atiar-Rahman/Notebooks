You can create a simple Python CRUD application using a JSON file to manage student records.

It will support:

- C – Create a new student.
- R – Read all students or find a student by ID.
- U – Update student information and marks.
- D – Delete a student.
- Automatically save changes to `students.json`.

## 1. Project structure

text

```text
student_management/
│
├── main.py
└── students.json
```

## 2. JSON file (students.json)

Initially, create an empty JSON array:

json

```json
[]
```

## 3. Python CRUD code (main.py)

python

```python

import json
import os

FILE_NAME = "students.json"


# Read JSON file
def load_students():
    if not os.path.exists(FILE_NAME):
        return []

    with open(FILE_NAME, "r") as file:
        try:
            return json.load(file)
        except json.JSONDecodeError:
            return []


# Save JSON file
def save_students(students):
    with open(FILE_NAME, "w") as file:
        json.dump(students, file, indent=4)


# CREATE student
def create_student():
    students = load_students()

    student_id = int(input("Enter student ID: "))

    if any(s["id"] == student_id for s in students):
        print("Student ID already exists!")
        return

    name = input("Enter name: ")
    age = int(input("Enter age: "))
    student_class = int(input("Enter class: "))
    roll = int(input("Enter roll: "))
    address = input("Enter address: ")

    marks = []

    subjects = [
        "Bangla",
        "English",
        "Mathematics",
        "Physics",
        "Chemistry",
        "Biology"
    ]

    for index, subject in enumerate(subjects, start=1):
        mark = float(input(f"Enter {subject} marks: "))

        marks.append({
            "id": student_id * 100 + index,
            "subject": subject,
            "marks": mark
        })

    student = {
        "id": student_id,
        "name": name,
        "age": age,
        "class": student_class,
        "roll": roll,
        "address": address,
        "marks": marks
    }

    students.append(student)

    save_students(students)

    print("Student created successfully!")


# READ all students
def read_students():
    students = load_students()

    if not students:
        print("No students found!")
        return

    for student in students:
        print("\n---------------------------")
        print("ID:", student["id"])
        print("Name:", student["name"])
        print("Age:", student["age"])
        print("Class:", student["class"])
        print("Roll:", student["roll"])
        print("Address:", student["address"])

        print("Marks:")

        for mark in student["marks"]:
            print(
                mark["subject"],
                ":",
                mark["marks"]
            )


# READ student by ID
def find_student():
    students = load_students()

    student_id = int(input("Enter student ID: "))

    student = next(
        (s for s in students if s["id"] == student_id),
        None
    )

    if student:
        print(json.dumps(student, indent=4))
    else:
        print("Student not found!")


# UPDATE student
def update_student():
    students = load_students()

    student_id = int(input("Enter student ID to update: "))

    student = next(
        (s for s in students if s["id"] == student_id),
        None
    )

    if not student:
        print("Student not found!")
        return

    print("1. Update name")
    print("2. Update age")
    print("3. Update class")
    print("4. Update address")
    print("5. Update subject marks")

    choice = input("Choose option: ")

    if choice == "1":
        student["name"] = input("Enter new name: ")

    elif choice == "2":
        student["age"] = int(input("Enter new age: "))

    elif choice == "3":
        student["class"] = int(input("Enter new class: "))

    elif choice == "4":
        student["address"] = input("Enter new address: ")

    elif choice == "5":
        subject = input("Enter subject name: ")

        mark = next(
            (
                m for m in student["marks"]
                if m["subject"].lower() == subject.lower()
            ),
            None
        )

        if mark:
            mark["marks"] = float(input("Enter new marks: "))
        else:
            print("Subject not found!")
            return

    else:
        print("Invalid option!")
        return

    save_students(students)

    print("Student updated successfully!")


# DELETE student
def delete_student():
    students = load_students()

    student_id = int(input("Enter student ID to delete: "))

    new_students = [
        s for s in students
        if s["id"] != student_id
    ]

    if len(new_students) == len(students):
        print("Student not found!")
        return

    save_students(new_students)

    print("Student deleted successfully!")


# MAIN MENU
def main():

    while True:

        print("\n========== STUDENT MANAGEMENT ==========")

        print("1. Create Student")
        print("2. Read All Students")
        print("3. Find Student")
        print("4. Update Student")
        print("5. Delete Student")
        print("6. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            create_student()

        elif choice == "2":
            read_students()

        elif choice == "3":
            find_student()

        elif choice == "4":
            update_student()

        elif choice == "5":
            delete_student()

        elif choice == "6":
            print("Goodbye!")
            break

        else:
            print("Invalid choice! Try again.")


if __name__ == "__main__":
    main()
```

## 4. Run the project

Open your terminal inside the project folder.

bash

```bash
python main.py
```

## 5. Output example

STUDENT MANAGEMENT

Terminal output

text

```text
========== STUDENT MANAGEMENT ==========

1. Create Student
2. Read All Students
3. Find Student
4. Update Student
5. Delete Student
6. Exit

Enter your choice: 1

Enter student ID: 100
Enter name: Md. Atiar
Enter age: 20
Enter class: 11
Enter roll: 1
Enter address: Dhaka Khilkhet

Enter Bangla marks: 90
Enter English marks: 85
Enter Mathematics marks: 95
Enter Physics marks: 88
Enter Chemistry marks: 82
Enter Biology marks: 91

Student created successfully!
```

## 6. How CRUD works

CREATEAdd student → Save to JSON

READLoad JSON → Display student

UPDATEFind student → Modify → Save JSON

DELETEFind student → Remove → Save JSON

Important Python concepts to learn from this project:

1. `json.load()` – Read JSON data from a file.
2. `json.dump()` – Write JSON data into a file.
3. `open()` – Open files.
4. `next()` – Find a particular student.
5. `append()` – Add a new student.
6. List comprehension – Filter and delete records.
7. Functions – Organize your CRUD operations.

Next step: You can extend this project into a REST API using Python Flask or FastAPI, with the same JSON file as storage.