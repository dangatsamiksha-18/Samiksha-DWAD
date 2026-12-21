
<html>
  <head>
    Registration Form<br>
    <link rel="stylesheet"href="style.css"></head>
      <body style=backgroun-color:"pink">
        <H1> REGISTER YOURSELF HERE </H1>
</BODY>
</HTML>


<?php
if(isset($_POST['submit'])){
  $name=$_POST['name']; $roll=$_POST['roll']; $email=$_POST['email']; $dept=$_POST['dept']; $gender=$_POST['gender'];
  if(empty($name)||empty($roll)||empty($email)){ echo "All mandatory fields are required!"; }
  else{
    echo "<table border='1'><tr><th>Name</th><th>Roll No</th><th>Email</th><th>Department</th><th>Gender</th></tr>";
    echo "<tr><td>$name</td><td>$roll</td><td>$email</td><td>$dept</td><td>$gender</td></tr></table>";
  }
}
?>
<form method="post">
Name: <input type="text" name="name" required><br>
Roll No: <input type="text" name="roll" required><br>
Email: <input type="email" name="email" required><br>
Department: <input type="text" name="dept"><br>
Gender: <input type="radio" name="gender" value="Female">Female
<input type="radio" name="gender" value="Male">Male<br>
<input type="submit" name="submit" value="Register">
</form>
<html>
  <head>
    Registration Form<br>
    <link rel="stylesheet"href="style.css"></head>
      <body style=backgroun-color:"pink">
        <H1> REGISTER YOURSELF HERE </H1>
</BODY>
</HTML>


<?php
if(isset($_POST['submit'])){
  $name=$_POST['name']; $roll=$_POST['roll']; $email=$_POST['email']; $dept=$_POST['dept']; $gender=$_POST['gender'];
  if(empty($name)||empty($roll)||empty($email)){ echo "All mandatory fields are required!"; }
  else{
    echo "<table border='1'><tr><th>Name</th><th>Roll No</th><th>Email</th><th>Department</th><th>Gender</th></tr>";
    echo "<tr><td>$name</td><td>$roll</td><td>$email</td><td>$dept</td><td>$gender</td></tr></table>";
  }
}
?>
<form method="post">
Name: <input type="text" name="name" required><br>
Roll No: <input type="text" name="roll" required><br>
Email: <input type="email" name="email" required><br>
Department: <input type="text" name="dept"><br>
Gender: <input type="radio" name="gender" value="Female">Female
<input type="radio" name="gender" value="Male">Male<br>
<input type="submit" name="submit" value="Register">
</form>
<html>
  <head>
    Registration Form<br>
    <link rel="stylesheet"href="style.css"></head>
      <body style=backgroun-color:"pink">
        <H1> REGISTER YOURSELF HERE </H1>
</BODY>
</HTML>


<?php
if(isset($_POST['submit'])){
  $name=$_POST['name']; $roll=$_POST['roll']; $email=$_POST['email']; $dept=$_POST['dept']; $gender=$_POST['gender'];
  if(empty($name)||empty($roll)||empty($email)){ echo "All mandatory fields are required!"; }
  else{
    echo "<table border='1'><tr><th>Name</th><th>Roll No</th><th>Email</th><th>Department</th><th>Gender</th></tr>";
    echo "<tr><td>$name</td><td>$roll</td><td>$email</td><td>$dept</td><td>$gender</td></tr></table>";
  }
}
?>
<form method="post">
Name: <input type="text" name="name" required><br>
Roll No: <input type="text" name="roll" required><br>
Email: <input type="email" name="email" required><br>
Department: <input type="text" name="dept"><br>
Gender: <input type="radio" name="gender" value="Female">Female
<input type="radio" name="gender" value="Male">Male<br>
<input type="submit" name="submit" value="Register">
</form>
