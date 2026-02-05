# Formycuutie-
Velentine gift
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Valentine Gift 💖</title>

  <style>
    :root {
      --pink: #ff5e8e;
      --bg: #fff0f5;
    }

    * {
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: var(--bg);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .card {
      position: relative;
      background: white;
      border-radius: 24px;
      padding: 30px;
      width: 90%;
      max-width: 420px;
      text-align: center;
      box-shadow: 0 20px 40px rgba(0,0,0,0.15);
      overflow: hidden;
    }

    h1 {
      color: var(--pink);
      margin-bottom: 10px;
    }

    p {
      font-size: 1.05rem;
      margin-bottom: 15px;
      color: #444;
    }

    .btn {
      background: var(--pink);
      border: none;
      color: white;
      padding: 12px 22px;
      border-radius: 30px;
      font-size: 1rem;
      cursor: pointer;
      transition: transform 0.2s;
    }

    .btn:hover {
      transform: scale(1.05);
    }

    #noBtn {
      position: absolute;
      background: #ff9dbb;
    }

    /* Fade-in animation */
    .fade-in {
      animation: fadeIn 1.5s ease forwards;
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(15px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
  </style>
</head>

<body>

  <div class="card" id="card">
    <h1>Happy Valentine’s Day 💕</h1>

    <p><strong>From:</strong> Ishu 💌</p>
    <p><strong>To:</strong> CHUTTKI 💖</p>

    <p>You make my world brighter every single day.</p>

    <button class="btn" id="yesBtn">Be My Valentine? 💖</button>
    <button class="btn" id="noBtn">No 😳</button>
  </div>

  <!-- Background music -->
  <audio id="bgMusic" loop>
    <source src="https://cdn.pixabay.com/download/audio/2022/02/23/audio_6c8c2cdbf6.mp3" type="audio/mpeg">
  </audio>

  <script>
    const noBtn = document.getElementById('noBtn');
    const yesBtn = document.getElementById('yesBtn');
    const card = document.getElementById('card');
    const music = document.getElementById('bgMusic');

    let noCount = 0;

    function moveNoBtn() {
      noCount++;

      const btnRect = noBtn.getBoundingClientRect();
      const padding = 20;

      const maxX = card.clientWidth - btnRect.width - padding;
      const maxY = card.clientHeight - btnRect.height - padding;

      const x = Math.random() * maxX;
      const y = Math.random() * maxY;

      // After 5 tries → slower & calmer
      if (noCount > 5) {
        noBtn.style.transition = "all 0.8s ease";
      } else {
        noBtn.style.transition = "all 0.2s ease";
      }

      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    // Sneaky interactions
    noBtn.addEventListener('mouseover', moveNoBtn);
    noBtn.addEventListener('mousedown', moveNoBtn);
    noBtn.addEventListener('touchstart', moveNoBtn);

    yesBtn.addEventListener('click', () => {
      music.play().catch(() => {});

      document.body.innerHTML = `
        <div style="
          min-height:100vh;
          display:flex;
          align-items:center;
          justify-content:center;
          background:#fff0f5;
          padding:20px;
          text-align:center;
        ">
          <div class="fade-in" style="
            background:white;
            border-radius:24px;
            padding:35px;
            max-width:520px;
            box-shadow:0 20px 40px rgba(0,0,0,0.15);
          ">
            <h1 style="color:#ff5e8e;">💖 Thank You 💖</h1>

            <p style="font-size:1.05rem; color:#444; line-height:1.6; margin-top:15px;">
              Thank you for always being there for me…<br><br>
              You are the only person whom I can tell my stories without thinking twice…<br><br>
              You are the only person I love chit chatting with you…<br><br>
              You are incredible, but I don't like when you cry… okay you are not a cry baby,
              you are more brave than I am…<br><br>
              Thank you once again 💗
            </p>

            <p style="
              margin-top:25px;
              font-size:1rem;
              color:#ff5e8e;
              font-style:italic;
            ">
              “Hope you would not cry again” gungun 😺<br>
              Aaiiiii lauubbbbb yyooouuuuu… 🫠
            </p>

            <p style="margin-top:20px; color:#ff5e8e;">— Ishu</p>
          </div>
        </div>
      `;
    });
  </script>

</body>
</html>
