<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>My Valentine 💖</title>

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff5f9e, #ffc371);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      font-family: Arial, sans-serif;
      color: white;
      overflow: hidden;
    }

    h1 {
      font-size: 40px;
      margin-bottom: 30px;
    }

    button {
      font-size: 20px;
      padding: 12px 30px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      margin: 10px;
    }

    #yes {
      background: #00c853;
      color: white;
    }

    #no {
      background: #d50000;
      color: white;
      position: absolute;
    }

    .fireworks {
      position: fixed;
      font-size: 50px;
      animation: pop 1s ease-out forwards;
    }

    @keyframes pop {
      0% { transform: scale(0); opacity: 1; }
      100% { transform: scale(3); opacity: 0; }
    }
  </style>
</head>

<body>

  <h1>Chilambo 💖  
  <br>Will you be my Valentine?</h1>

  <button id="yes">YES 💘</button>
  <button id="no">NO 💔</button>

  <script>
    const noBtn = document.getElementById("no");
    const yesBtn = document.getElementById("yes");

    noBtn.addEventListener("mouseover", () => {
      const x = Math.random() * (window.innerWidth - 100);
      const y = Math.random() * (window.innerHeight - 50);
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    });

    yesBtn.addEventListener("click", () => {
      for (let i = 0; i < 20; i++) {
        const fw = document.createElement("div");
        fw.className = "fireworks";
        fw.innerText = "🎆";
        fw.style.left = Math.random() * window.innerWidth + "px";
        fw.style.top = Math.random() * window.innerHeight + "px";
        document.body.appendChild(fw);
        setTimeout(() => fw.remove(), 1000);
      }
      setTimeout(() => {
        alert("💖 SHE SAID YES! 💖\nHappy Valentine’s Day!\n— Francis");
      }, 500);
    });
  </script>

</body>
</html>
