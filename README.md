<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>تجربة جت هب</title>
</head>
<body style="text-align: center; margin-top: 100px; font-family: sans-serif;">

    <h1 id="msg">أهلاً بك في تجربتي الأولى على GitHub!</h1>
    <button onclick="changeText()" style="padding: 15px 30px; font-size: 20px;">اضغط هنا</button>

    <script>
        function changeText() {
            document.getElementById("msg").innerText = "ممتاز! البرنامج يعمل بنجاح 🎉";
            document.body.style.backgroundColor = "#e0f7fa";
        }
    </script>

</body>
</html>
