Ex 03 - CRUD Web Application Development Using Django

AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

DESIGN STEPS

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f6f9;
            margin: 0;
            padding: 0;
        }
        header {
            background-color: #243b55;
            color: white;
            padding: 20px;
            text-align: center;
        }
        .container {
            width: 85%;
            margin: 30px auto;
            background: white;
            padding: 25px;
            border-radius: 8px;
        }
        h2 {
            color: #243b55;
        }
        a {
            text-decoration: none;
        }
        .btn {
            display: inline-block;
            padding: 9px 15px;
            color: white;
            border-radius: 4px;
            margin: 3px;
        }
        .add {
            background-color: #198754;
        }
        .edit {
            background-color: #0d6efd;
        }
        .delete {
            background-color: #dc3545;
        }
        .back {
            background-color: #6c757d;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        th, td {
            padding: 12px;
            border: 1px solid #ddd;
            text-align: center;
        }
        th {
            background-color: #243b55;
            color: white;
        }
        tr:nth-child(even) {
            background-color: #f2f2f2;
        }
        /* Input field alignment */
        input {
            width: 100%;
            padding: 10px;
            margin: 8px 0 15px;
            border: 1px solid #ccc;
            border-radius: 4px;
            box-sizing: border-box;
            display: block;
        }
        button {
            border: none;
            cursor: pointer;
            font-size: 15px;
        }
        label {
            font-weight: bold;
            display: block;
            margin-bottom: 5px;
        }
    </style>
</head>
<body>
    <header>
        <h1>Student Management System</h1>
        <p>Manage Student Records Using Django</p>
    </header>
    <div class="container">
        {% block content %}
        {% endblock %}
    </div>
</body>
</html>
```
OUTPUT
<img width="1760" height="581" alt="Screenshot 2026-12-24 104439" src="https://github.com/user-attachments/assets/635b56a9-fb45-4af3-80b1-4cca1259b506" />
<img width="1698" height="628" alt="Screenshot 2026-12-24 104425" src="https://github.com/user-attachments/assets/7104f017-1547-4571-8d39-287b40f18279" />
RESULT
A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

