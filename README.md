# Ex03 Time Table
## Date:1/12/2026
##  reg no:26008206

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
```

<html>
<head>
<title>Slot Timetable</title>
</head>

<body>

<center>
<img src="/static/logo.png" height="100" width="540">
</center>

<br>

<table align="center" width="95%" cellspacing="2" cellpadding="4" border="5" bgcolor="cyan">

<caption><b>COLLEGE SLOT TIME TABLE</b></caption>

<tr align="center">
<th bgcolor="yellow">Day/Time</th>
<th bgcolor="yellow">Monday</th>
<th bgcolor="yellow">Tuesday</th>
<th bgcolor="yellow">Wednesday</th>
<th bgcolor="yellow">Thursday</th>
<th bgcolor="yellow">Friday</th>
<th bgcolor="yellow">Saturday</th>
</tr>

<tr align="center">
<th bgcolor="yellow">8:00 - 10:00</th>
<td>PYTHON PROGRAMMING</td>
<td>PYTHON PROGRAMMING</td>
<td>PYTHON PROGRAMMING</td>
<td>FREE SLOT</td>
<td>MATHEMATICS FOR AI</td>
<td>MATHEMATICS FOR AI</td>
</tr>

<tr align="center">
<th bgcolor="yellow">9:45 - 11:15</th>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>COMPUTER ARCHITECTURE</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
</tr>

<tr align="center">
<th bgcolor="yellow">10:00 - 12:00</th>
<td>MATHEMATICS FOR AI</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>ENGINEERING DESIGN AND MODELLING</td>
</tr>

<tr align="center">
<th bgcolor="yellow">1:00 - 3:00</th>
<td>FREE SLOT</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>COMPUTER ARCHITECTURE</td>
</tr>

<tr align="center">
<th bgcolor="yellow">3:00 - 5:00</th>
<td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
<td>ENGINEERING DESIGN AND MODELLING</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>FREE SLOT</td>
<td>BASIC ELECTRICAL, ELECTRONICS AND MEASUREMENT ENGINEERING</td>
<td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
</tr>

</table>

</body>
</html>

```

## OUTPUT

![alt text](<Screenshot 2026-12-01 141038.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
