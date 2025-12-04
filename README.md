# 🎓 Virtual Classroom – ESPOCH English Learning Platform  
### Backend Server for Role Management, Courses, Activities & Evaluations

This project is a **backend platform** designed for the **ESPOCH English Learning Program**, providing a complete virtual classroom environment focused on:

- Role and permission management  
- English course creation and enrollment  
- Course content distribution (PDF, videos, announcements, etc.)  
- Academic activities and assignments  
- Quizzes and automated evaluation  
- Student progress tracking  

The system provides the foundation for a real, functional learning management platform tailored for English education.

---

# 🎯 System Purpose

The main objective of this system is to support the academic English program by providing:

- Secure institutional accounts  
- Role-based access (students, teachers, administrators)  
- Digital classrooms with invite codes  
- Material distribution and academic workflow  
- Full monitoring of assignments, quizzes, grades, and submissions

It centralizes and digitizes the academic English activities inside the institution.

---

# 🧠 Key Features

## 👤 **1. Institutional Roles & Permission System**

Supported roles:
- **student** – Can join courses, solve activities, submit answers  
- **professor** – Manages courses, materials, activities, grading  
- **admin** – Manages roles, users, approvals  
- **superuser** – Full access to all modules  

Additional features:
- Users can **request a role change**, reviewed by administrators  
- Full audit of status: _pending, approved, rejected_

---

## 📚 **2. Course Management**

Teachers can create English courses with:
- Name & description  
- Unique **invite code** for student enrollment  
- Assigned teacher  

Students can:
- Join courses using invite codes  
- View materials, announcements, and deadlines  

Tables involved:
- `courses`  
- `courseStudents`

---

## 📂 **3. Course Content Distribution**

Each course may contain multiple materials, such as:

- PDF documents  
- Images  
- Videos  
- Announcements  
- External links  

Content is fully typed using `contentTypes`:

Examples:
- `announcement`
- `pdf`
- `image`
- `video`
- `link`

Teachers may upload/update material anytime.

Tables involved:
- `courseContents`
- `contentTypes`

---

## 📝 **4. Academic Activities & Assignments**

Courses support academic activities such as:

- Assignments  
- Homework  
- Evaluations (tests, quizzes)  
- Tasks with due dates  
- Materials attached (PDF, instructions, etc.)

Activity types:
- `assignment`
- `homework`
- `evaluation`

Students can:
- View activities
- Submit answers or upload files
- Receive grades & feedback

Tables involved:
- `activities`
- `activityStudents`

---

## 🧪 **5. Quiz & Evaluation Engine**

Supports automatic quizzes with:

### Question Types:
- Multiple choice  
- Free text  
- Boolean (true/false)

### Storage structure:
- `questions`
- `answerOptions`
- `studentAnswers`

Features:
- Ordered questions  
- Multiple correct or incorrect answers  
- Stored student responses with timestamps  
- Optional automated grading for multiple choice & boolean types  

---

## 📊 **6. Student Progress Tracking**

Per-student data:
- Submission status  
- Grade  
- Teacher feedback  
- Answer history  
- Timestamps of each action  

All tracked in:
- `activityStudents`
- `studentAnswers`

This allows teachers and administrators to monitor academic performance.

---

# 🏗️ Database Architecture

Below is a conceptual overview of the schema:

