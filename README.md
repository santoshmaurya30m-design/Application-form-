<!DOCTYPE html>
<html>
<head>
    <title>Application Form</title>
    <style>
        body {
            font-family: Arial, sans-serif;
        }
        h1 {
            text-align: center;
            color: darkgreen;
        }
        form {
            margin: 20px;
        }
    </style>
</head>
<body>
    <h1>Application Form</h1>
    <form>
        <label for="name">Name: </label>
        <input type="text" id="name" name="name"><br><br>

        <label for="standard">Standard: </label>
        <select id="standard" name="standard">
            <option value="11">11th</option>
            <option value="12">12th</option>
        </select><br><br>

        <input type="submit" value="Submit">
    </form>
</body>
</html>
