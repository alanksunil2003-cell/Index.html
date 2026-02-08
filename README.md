<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Will You Be My Girlfriend? 💘</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Comic Sans MS', cursive;
      overflow: hidden;
    }

    .card {
      background: white;
      padding: 30px 40px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 20px 40px rgba(0,0,0,0.2);
      max-width: 320px;
    }

    h1 {
      color: #ff4d6d;
      font-size: 26px;
    }

    p {
      color: #555;
      margin-bottom: 25px;
    }

    button {
      padding: 12px 22px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      transition: 0.3s;
    }

    #yesBtn {
      background: #ff4d6d;
      color: white;
      margin-right: 10px;
    }

    #yesBtn:hover {
      transform: scale(1.1);
    }

    #noBtn {
      background: #ddd;
      position: absolute;
    }

    .hearts {
      position: fixed;
      font-size: 24px;
      animation: float 3s linear infinite;
    }

    @keyframes float {
      0% { transform: translateY(0); opacity: 1; }
      100% { transform: translateY(-100vh); opacity: 0; }
    }
  </style>
</head>
<body>

  <div class="card" id="card">
    <h1>Hey Love 💕</h1>
    <p>I have something important to ask you…</p>
    <h1>Will you be my girlfriend? 🥺👉👈</h1>

    <button id="yesBtn" onclick="sayYes()">YES 💖</button>
    <button id="noBtn">NO 😜</button>
  </div>

  <script>
    const noBtn = document.getElementById("noBtn");

    noBtn.addEventListener("mouseover", moveButton);
    noBtn.addEventListener("click", moveButton);

    function moveButton() {
      const x = Math.random() * (window.innerWidth - 100);
      const y = Math.random() * (window.innerHeight - 50);
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";

      const texts = [
        "Try again 😏",
        "Nope 😂",
        "You sure? 😜",
        "Missed me 😘",
        "Haha no 😆"
      ];
      noBtn.innerText = texts[Math.floor(Math.random() * texts.length)];
    }

    function sayYes() {
      document.body.innerHTML = `
        <div class="card">
          <h1>YAYYYY 💖💖💖</h1>
          <p>You just made me the happiest person ever 😍</p>
          <h1>I love you 💕</h1>
          <p>Happy Valentine’s Day 🌹</p>
        </div>
      `;

      for (let i = 0; i < 30; i++) {
        createHeart();
      }
    }

    function createHeart() {
      const heart = document.createElement("div");
      heart.className = "hearts";
      heart.innerText = "💖";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.bottom = "0px";
      heart.style.animationDuration = (Math.random() * 2 + 2) + "s";
      document.body.appendChild(heart);

      setTimeout(() => heart.remove(), 3000);
    }
  </script>

</body>
</html>
