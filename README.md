# Hospitalregform.html
simple Hospital Registration form 
<!DOCTYPE html>
<html>
<head>
    <title>Hospital Registration Form</title>
</head>
<h1>Paitent Registration Form</h1>
<body bgcolor="lightblue"
    align="center">
    <form>
        <font color="red"face="brush Script MT">
        <label>Name:</label><br>
        <input type="text"Name="Paitent Name"><br><br>
        <label>Age:</label><br>
        <input type="Number"Name="Age"><br><br>
        <label>Gender:</label><br>
        <input type="radio"Name="Female">Female <br>
        <input type ="radio"Name="Female">Male <br><br>
        <label>Mobile Number</label><br>
        <input type="Mobile Number"Name="Mobile Number"><br><br>
        <label>E-mail</label><br>
        <input type="E-mail"Name="E-mail"><br><br>
        <label>Address</label><br>
        <input type="Address"Name="Address"><br><br>
        <label>Blood Group:</label><br>
        <select Name="Blood Group">
            <option>select</option>
            <option>o+</option>
            <option>o-</option>
            <option>A+</option>
            <option>A-</option>
            <option>B+</option>
            <option>B-</option>
            <option>AB+</option>
            <option>AB-</option>
        </select><br><br>
        <label>Department:</label><br>
            <input type="Checkbox"> Pediatrics
            <input type="Checkbox"> Orthopedics
        <select name="Department">
            <option>select</option>
            <option>Pediatrics</option>
            <option>Orthopedics</option>
            <option>Medicine</option>
            <option>Dentist</option>
        </select><br><br>
            <label>Registration Date</label><br>
            <input type="Date"Name="Date"><br><br>
        <input type="Submit"Name="Register">
    </form>
</body>
</html>