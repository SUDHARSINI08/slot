# Ex03 Time Table
## Date:12.12.2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
<style>
    body {
        font-family: Arial, sans-serif;
        background-color: white;
        margin: 20px;
        padding: 10px;
    }

    h1, h3 {
        text-align: center;
    }

    .logo {
        display: block;
        margin: 0 auto;
        width: 100px;
        height: auto;
    }

    .student {
        text-align: center;
        font-weight: bold;
        margin-bottom: 20px;
    }

    .table-container {
        width: 100%;
        overflow-x: auto;
    }

    table {
        width: 100%;
        min-width: 1050px;
        border-collapse: collapse;
        text-align: center;
    }

    th, td {
        border: 1px solid black;
        padding: 15px 10px;
    }

    th {
        background-color: #ffeb3b;
    }

    .day {
        background-color: #ffeb3b;
        font-weight: bold;
    }

    td {
        background-color: #d9edf7;
    }
</style>
<img src="logo.png" alt="Saveetha Engineering College" class="logo">

<h1>Saveetha Engineering College</h1>
<h3>Semester Timetable</h3>

<p class="student">
    Sudharsini (26008701)
</p>

<div class="table-container">
    <table>
        <tr>
            <th>Day / Time</th>
            <th>8:00 – 9:30 AM</th>
            <th>9:45 – 11:15 AM</th>
            <th>11:30 AM – 12:15 PM</th>
            <th>1:15 – 2:45 PM</th>
            <th>3:00 – 4:30 PM</th>
        </tr>

        <tr>
            <td class="day">Monday</td>
            <td>Calculus and Matrix</td>
            <td>Python Programming</td>
            <td></td>
            <td></td>
            <td>Fundamentals of Web Application Development</td>
        </tr>

        <tr>
            <td class="day">Tuesday</td>
            <td>Fundamentals of Cryptocurrency</td>
            <td>Engineering Design and Modelling</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>

        <tr>
            <td class="day">Wednesday</td>
            <td>Calculus and Matrix</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>

        <tr>
            <td class="day">Thursday</td>
            <td>Python Programming</td>
            <td>Japanese Language</td>
            <td></td>
            <td>Fundamentals of Web Application Development</td>
            <td>Engineering Design and Modelling</td>
        </tr>

        <tr>
            <td class="day">Friday</td>
            <td>Fundamentals of Cryptocurrency</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>

        <tr>
            <td class="day">Saturday</td>
            <td>Python Programming</td>
            <td>Basic Electrical, Electronics and Measurement Engineering</td>
            <td></td>
            <td>Fundamentals of Web Application Development</td>
            <td>Japanese Language</td>
        </tr>
    </table>
</div>


## OUTPUT
<img width="1858" height="900" alt="Screenshot 2026-12-23 205545" src="https://github.com/user-attachments/assets/f729d281-8ff6-4d29-ab09-a6d3ee3a07ed" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
