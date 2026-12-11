# Ex04 Time Table
# Date:2/11/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>My College Time Table</title>

    <style>
        body {
            background-color: white;
            font-family: Arial;
            margin: 20px;
        }

        h1 {
            color: blue;
            text-align: center;
        }

        h2 {
            color: red;
            text-align: center;
        }

        h3 {
            text-align: center;
        }

        p {
            text-align: center;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 25px;
        }

        th, td {
            border: 2px solid black;
            padding: 12px;
            text-align: center;
        }

        th {
            background-color: yellow;
        }

        .time {
            background-color: yellow;
        }

        .free {
            background-color: cyan;
        }

        .subject {
            background-color: cyan;
        }

        .lunch {
            background-color: cyan;
        }

        .details {
            background-color: white;
        }
    </style>
</head>

<body>
    <center>

    <img src="c:\Users\acer\OneDrive\Pictures\saveetha logo - Google Search_files\sec-logo-01as.png" height="100" width="540">
    </center>

    <h3>SLOT TIME TABLE - MITULA.K (26005747)</h3>

    <table>
        <tr>
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
        </tr>

        <tr>
            <td class="time">8-10</td>
            <td class="free" colspan="3">FREE SLOT</td>
            <td class="subject">DE</td>
            <td class="subject">PP</td>
        </tr>

        <tr>
            <td class="time">10-12</td>
            <td class="subject">CDS</td>
            <td class="free">FREE SLOT</td>
            <td class="subject">FWAD</td>
            <td class="subject">FWAD</td>
            <td class="subject">DE</td>
        </tr>

        <tr>
            <td class="time">12-1</td>
            <td class="lunch" colspan="5">LUNCH</td>
        </tr>

        <tr>
            <td class="time">1-3</td>
            <td class="free" colspan="2">FREE SLOT</td>
            <td class="subject">CA</td>
            <td class="subject">CA</td>
            <td class="subject">PS</td>
        </tr>

        <tr>
            <td class="time">3-5</td>
            <td class="free" colspan="2">FREE SLOT</td>
            <td class="subject">CDS</td>
            <td class="subject">PP</td>
            <td class="subject">FWAD</td>
        </tr>
    </table>

    <h3>SUBJECT DETAILS</h3>

    <table class="details">

        <tr>
            <th>S.No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1</td>
            <td>19MA201</td>
            <td>Calculus Algebra</td>
        </tr>

        <tr>
            <td>2</td>
            <td>CS3414</td>
            <td>Fundamentals of Web Application Development</td>
        </tr>

        <tr>
            <td>3</td>
            <td>19EY708</td>
            <td>Career Development Skills</td>
        </tr>

        <tr>
            <td>4</td>
            <td>19EN105</td>
            <td>Public Speaking</td>
        </tr>

        <tr>
            <td>5</td>
            <td>19EE404</td>
            <td>Digital Electronics</td>
        </tr>

        <tr>
            <td>6</td>
            <td>19AI301</td>
            <td>Python Programming</td>
        </tr>

    </table>

</body>
</html>
```
# OUTPUT
<img width="1920" height="1080" alt="Screenshot (52)" src="https://github.com/user-attachments/assets/ec4aceac-9073-42d3-bdd4-7c788ad85b9d" />



# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
