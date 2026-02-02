<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Valentine 💖</title>

  <style>
    body {
      height: 100vh;
      margin: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: "Segoe UI", sans-serif;
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      overflow: hidden;
    }

    .container {
      text-align: center;
      color: white;
    }

    h1 {
      font-size: 2.4rem;
      margin-bottom: 20px;
    }

    .photo {
      width: 220px;
      height: 220px;
      object-fit: cover;
      border-radius: 50%;
      border: 5px solid white;
      margin-bottom: 25px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.3);
    }

    button {
      padding: 12px 30px;
      font-size: 18px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      margin: 10px;
    }

    #yes {
      background-color: #ff4d6d;
      color: white;
    }

    #no {
      background-color: #444;
      color: white;
      position: absolute;
    }

    #message {
      display: none;
      font-size: 2rem;
      margin-top: 20px;
    }
  </style>
</head>

<body>

  <!-- Romantic Music -->
  <audio id="music" loop>
    <source src="romantic.mp3" type="audio/mpeg">
  </audio>

  <div class="container">

    <h1>Aniket (Timu), will you be my Valentine? 💘</h1>

    <button id="yes" onclick="yesClicked()">Yes 💖</button>
    <button id="no" onmouseover="moveNo()">No 🙃</button>

    <!-- Message After YES -->
    <div id="message">
      <img src="us.jpg" alt="Us Together" class="photo">
      <p>I love you ❤️</p>
      <p>Thank you for choosing me 💕</p>
    </div>
  </div>

  <script>
    function moveNo() {
      const noBtn = document.getElementById("no");
      const x = Math.random() * (window.innerWidth - 120);
      const y = Math.random() * (window.innerHeight - 60);
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    function yesClicked() {
      document.querySelector("h1").style.display = "none";
      document.getElementById("yes").style.display = "none";
      document.getElementById("no").style.display = "none";
      document.getElementById("message").style.display = "block";

      // Play romantic music
      document.getElementById("music").play();
    }
  </script>

</body>
</html>
