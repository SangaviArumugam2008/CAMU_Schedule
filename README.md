# Ex08 CAMU Schedule using Bootstrap
## Date:06.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
<head>
<title>My Time Table</title>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>

<body>


<h2 align="center">SLOT TIME TABLE - SANGAVI A(26017697)</h2>

<table class="table table-bordered" >

<tr class="bg-primary" >
<th>Day/Time</th>
<th>Monday</th>
<th>Tuesday</th>
<th>Wednesday</th>
<th>Thursday</th>
<th>Friday</th>
<th>Saturday</th>
</tr>

<tr class="bg-warning">
<th >8-9.30</th>
<td>Comp Arch</td>
<td>Com Eng</td>
<td>-</td>
<td>-</td>
<td>Comp Arch</td>
<td>Python</td>
</tr>

<tr class="bg-success">
<th >9.45-11.15</th>
<td>Calculus</td>
<td>Com Eng</td>
<td>-</td>
<td>Python</td>
<td>-</td>
<td>FWAD</td>
</tr>

<tr class="bg-primary">
<th >11.15-1.15</th>
<td colspan="6" align="center">
L U N C H
</td>
</tr>

<tr class="bg-success" >
<th  >1.15-2.45</th>
<td>-</td>
<td>Calculus</td>
<td>-</td>
<td>Career Dev</td>
<td>FWAD</td>
<td>FWAD</td>
</tr>

<tr class="bg-warning">
<th >3-4.30</th>
<td>Digi Elec</td>
<td>-</td>
<td>Python</td>
<td>-</td>
<td>Digi Elec</td>
<td>-</td>
</tr>

</table>

</body>
</html>



```
## OUTPUT:
![alt text](<Screenshot (52).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
