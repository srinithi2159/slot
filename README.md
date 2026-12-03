# Ex03 Time Table
## Date:03/12/2026
## Ref No:26015616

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
        <title>Timetable</title>
    </head>
    <body bgcolor="lavender">
        <center>
            <h2><img src="/static/logo.png" width="780" height="100" align="center"></h2
        </center>
        <center>
            <h3>Timetable:SRINITHI C</h3>
        </center>
        <table  cellpadding="2" cellspacing="5" border="6" bgcolor="iceblue" align="center">
            <tr bgcolor="skyblue">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr>
                <th bgcolor="lightgreen">8-9.30</th>
                <th bgcolor="lightgreen">PYTN</th>
                <th bgcolor="lightgreen">PYTN</th>
                <th bgcolor="lightgreen">FREE</th>
                <th bgcolor="lightgreen">PUB SPK</th>
                <th bgcolor="lightgreen">PUB SPK</th>
                <th bgcolor="lightgreen">CA</th>
            </tr>
            <tr>
                <th bgcolor="violet">9.45-11.15</th>
                <th bgcolor="violet">MATHS</th>
                <th bgcolor="violet">EDM</th>
                <th bgcolor="violet">FREE</th>
                <th bgcolor="violet">CA</th>
                <th bgcolor="violet">FREE</th>
                <th bgcolor="violet">CDS</th>
            </tr>
            <tr>
                <th bgcolor="orange">11.30-12.15</th>
                <th colspan="6" align="center" bgcolor="orange">MENTOR MEET</th>
            </tr>
            <tr>
                <th bgcolor="violet">1.15-2.45</th>
                <th bgcolor="violet">FREE</th>
                <th bgcolor="violet">MATHS</th>
                <th bgcolor="violet">PYTN</th>
                <th bgcolor="violet">WEB</th>
                <th colspan="1" bgcolor="violet">FREE</th>
                <th bgcolor="violet">WEB</th>

            </tr>
            <tr>
                <th bgcolor="lightblue">3.00-4.30</th>
                <th bgcolor="lightblue">WEB</th>
                <th bgcolor="lightblue">FREE</th>
                <th bgcolor="lightblue">BEEE</th>
                <th bgcolor="lightblue">EDM</th>
                <th bgcolor="lightblue">FREE</th>
                <th bgcolor="lightblue">FREE</th>
            </tr>


        </table>
        <br><br>


        <table cellpadding="5"cellspacing="8" border="6" align="center">
            <tr bgcolor="lightgreen">
                <th>S. No.</th>
                <th>Subject Code</th>
                <th align="center">Subject Name</th>

            </tr>
            <tr bgcolor="lightblue">
                <th>1.</th>
                <th>19AI301</th>
                <th>PYTHON PROGRAMMING(PYTN)</th>

            </tr>
            <tr  bgcolor="lightblue">
                <th>2.</th>
                <th>19AI302</th>
                <th>ENGINEERING DESIGN AND MODELLING(EDM)</th>

            </tr>
            <tr bgcolor="lightblue">
                <th>3.</th>
                <th>19EE305</th>
                <th>BASIC ELECTRICAL,ELECTRONICS AND MEASUREMENT ENGINEERING(BEEE)</th>
                
            </tr>
            <tr  bgcolor="lightblue">
                <th>4.</th>
                <th>19MA201</th>
                <th>CALCULUS AND MATRIX ALGEBRA(MATHS)</th>

            </tr bgcolor="lightblue">
            <tr bgcolor="lightblue">
                <th>5.</th>
                <th>19CS305</th>
                <th>COMPUTER ARCHITECTURE(CA)</th>
            </tr>
             <tr  bgcolor="lightblue">
                <th>6.</th>
                <th>19AI414</th>
                <th>FUNDAMENTALS OF WEB APPLICATION DEVELOPEMENT(WEB)</th>
             </tr>
             <tr  bgcolor="lightblue">
                <th>7.</th>
                <th>SH1105</th>
                <th>PUBLIC SPEAKING(PS)</th>
             </tr>
             <tr  bgcolor="lightblue">
                  <th>8.</th>
                  <th>19EY708</th>
                  <th>CAREER DEVELOPMENT SKILLS(CDS)</th>
             </tr>
        </table>
    </body>
</html>
```

## OUTPUT
![alt text](<Screenshot 2026-12-03 111034.png>)


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
