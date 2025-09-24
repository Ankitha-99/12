<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h2>js functions</h2>
    <button onclick="sayhi()">say hello</button>
    <button onclick="addNumbers()">addition</button>
    <button onclick="showtine()">time</button>
    <div id ="output"></div>
    <script>
        function sayhi()
        {
            document.getElementById("output").innerText=" hello ,how r u??";
        }
        function addNumbers()
        {
            let a= 100,b=200;
            let sum= a+b;
            document.getElementById("output").innerText="sum of"+a+"+"+b+" = "+sum;

        }
        function showtine()
        {
            let now=new Date();
             document.getElementById("output").innerText="current time"+now .toLocaleTimeString();

        }


    </script>
    
</body>
</html>
