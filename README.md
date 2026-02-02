# index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Valentine 💖</title>
  <style>
    body {
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    }

    .container {
      text-align: center;
    }

    h1 {
      font-size: 2.5rem;
      color: #fff;
      margin-bottom: 30px;
    }

    button {
      padding: 12px 30px;
      font-size: 18px;
      border: none;
      border-radius: 25px;
      cursor: pointer;
      margin: 10px;
    }

    #yes {
      background-color: #ff4d6d;
      color: white;
    }

    #no {
      background-color: #555;
      color: white;
      position: absolute;
    }

    #message {
      display: none;
      font-size: 2rem;
      color: white;
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>Will you be my Valentine? 💘</h1>
    <button id="yes" onclick="sayYes()">Yes 💖</button>
    <button id="no" onmouseover="moveNo()">No 🙃</button>
    <div id="message">I love you ❤️<br>Thank you for choosing me 💕</div>
  </div>

  <script>
    function moveNo() {
      const noBtn = document.getElementById("no");
      const x = Math.random() * (window.innerWidth - 100);
      const y = Math.random() * (window.innerHeight - 50);
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    function sayYes() {
      document.querySelector("h1").style.display = "none";
      document.getElementById("yes").style.display = "none";
      document.getElementById("no").style.display = "none";
      document.getElementById("message").style.display = "block";
    }
  </script>

</body>
</html>
