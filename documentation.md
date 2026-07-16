# Program Transfer Planner – Documentation

## Overview

This project is a simple web application that helps a student plan a transfer from one academic program to another. It displays all courses from the current program, allows the user to select a target program, and generates an equivalency table showing which passed courses match courses in the new program.

The entire application is implemented in a **single HTML file** using only **HTML, CSS, and JavaScript**, as required.

---

## Course List

My Argus courses included in the application:

- Calculus  
- Georgian Course  
- Introduction to AI  
- Computer Organization  
- Mathematical Foundations of Computing  

Additional 5 courses (always marked as passed):

- Operating Systems  
- Database Systems  
- Computer Networks  
- Software Engineering  
- Embedded Systems  

---

## UI Structure

### 1. Courses Table
Automatically generated on page load.  
Columns:
- **Course**
- **Passed**

### 2. Program Name
Displayed clearly: **Computer Engineering**

### 3. Target Program Dropdown
Options:
- Civil Engineering  
- Electrical and Electronics Engineering  
- Computer Science  

### 4. Transfer Button
Generates the equivalency table.

### 5. Equivalency Table
Columns:
- Your Passed Course  
- Equivalent Course in Target Program  

If no equivalent exists → **N/A**

---

## Equivalency Algorithm

### Step-by-Step Logic

1. **Load all courses**  
   Each course has:
   ```javascript
   { name: "Course Name", passed: true/false }
