# 2400031867-SkillInSemExam
<!DOCTYPE html>
<html>
<head>
    <title>Application Form</title>
    <script>
        function validateForm() {
            // Get form values
            var name = document.forms["appForm"]["name"].value;
            var email = document.forms["appForm"]["email"].value;
            var age = document.forms["appForm"]["age"].value;

            // Name validation
            if (name == "") {
                alert("Name must be filled out");
                return false;
            }

            // Email validation
            var emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (!emailPattern.test(email)) {
                alert("Please enter a valid email address");
                return false;
            }

            // Age validation
            if (age == "" || isNaN(age) || age < 18 || age > 100) {
                alert("Please enter a valid age between 18 and 100");
                return false;
            }

            alert("Form submitted successfully!");
            return true;
        }
    </script>
</head>
<body>
    <h2>Application Form</h2>
    <form name="appForm" onsubmit="return validateForm()">
        <label for="name">Name:</label><br>
        <input type="text" id="name" name="name"><br><br>

        <label for="email">Email:</label><br>
        <input type="text" id="email" name="email"><br><br>

        <label for="age">Age:</label><br>
        <input type="text" id="age" name="age"><br><br>

        <input type="submit" value="Submit">
    </form>
</body>
</html>
