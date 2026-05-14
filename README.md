<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Resume</title>

<style>
    body{
        font-family: Arial, sans-serif;
        background-color: #f2f2f2;
        margin: 0;
        padding: 20px;
    }

    .resume{
        width: 800px;
        background: white;
        margin: auto;
        padding: 30px;
        border-radius: 10px;
        box-shadow: 0 0 10px gray;
    }

    h1{
        color: darkblue;
        text-align: center;
    }

    h2{
        color: darkred;
        border-bottom: 2px solid gray;
        padding-bottom: 5px;
    }

    p, ul{
        font-size: 16px;
    }

    .info{
        text-align: center;
    }

    button{
        background-color: darkblue;
        color: white;
        border: none;
        padding: 10px 20px;
        border-radius: 5px;
        cursor: pointer;
        margin-top: 20px;
    }

    button:hover{
        background-color: navy;
    }
</style>
</head>

<body>

<div class="resume">

    <h1>RESUME</h1>

    <div class="info">
        <p><b>Name:</b> Sornalakshmi</p>
        <p><b>Email:</b> sornalakshmi@gmail.com</p>
        <p><b>Phone:</b> 9876543210</p>
        <p><b>Location:</b> Tuticorin</p>
    </div>

    <h2>Career Objective</h2>
    <p>
        To work in a challenging environment where I can improve my skills 
        and gain knowledge for career growth.
    </p>

    <h2>Educational Qualification</h2>
    <ul>
        <li>B.Sc Computer Science</li>
        <li>Higher Secondary Education</li>
        <li>SSLC</li>
    </ul>

    <h2>Skills</h2>
    <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
    </ul>

    <h2>Projects</h2>
    <p>Student Management System using HTML, CSS and JavaScript.</p>

    <h2>Personal Details</h2>
    <ul>
        <li>Date of Birth : 01-01-2005</li>
        <li>Languages Known : Tamil, English</li>
        <li>Hobbies : Reading, Drawing</li>
    </ul>

    <button onclick="showMessage()">Click Here</button>

</div>

<script>
    function showMessage() {
        alert("Resume Submitted Successfully!");
    }
</script>

</body>
</html>
