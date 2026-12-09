# Ex02 Django ORM Web Application
## Date: 

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
   
    <!DOCTYPE html>
    <html>
    <head>
        <title>Course Registration</title>

        <style>
            body {
                font-family: Arial;
                background: #eaf2f8;
                text-align: center;
            }

            h1 {
                color: #0078d7;
            }

            table {
                width: 90%;
                margin: 30px auto;
                border-collapse: collapse;
                background: white;
            }

            th, td {
                padding: 15px;
                border: 1px solid #ccc;
            }

            th {
                background: #0078d7;
                color: white;
             }

            tr:nth-child(even) {
                background: #eaf2f8;
            }
        </style>
    </head>

    <body>

    <h1>Course Registration Database</h1>

    <table>

        <tr>
            <th>Student ID</th>
            <th>Student Name</th>
            <th>Email</th>
            <th>Course Name</th>
            <th>Department</th>
            <th>Duration (Months)</th>
        </tr>

        {% for course in courses %}

        <tr>
            <td>{{ course.student_id }}</td>
            <td>{{ course.student_name }}</td>
            <td>{{ course.email }}</td>
            <td>{{ course.course_name }}</td>
            <td>{{ course.department }}</td>
            <td>{{ course.duration }}</td>
        </tr>

        {% endfor %}

    </table>

    </body>
    </html>




## OUTPUT

<img width="1227" height="617" alt="Screenshot 2026-12-09 160303" src="https://github.com/user-attachments/assets/ebcad556-1b33-4701-9a99-f9fb6ddd421f" />


## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
