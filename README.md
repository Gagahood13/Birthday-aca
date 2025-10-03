<!DOCTYPE html><html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ulang Tahun Aca - 4 Oktober</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: linear-gradient(135deg, #ffdde1, #ee9ca7);
      text-align: center;
      color: #333;
    }
    header {
      padding: 50px 20px;
    }
    header img {
      width: 200px;
      height: 200px;
      object-fit: cover;
      border-radius: 50%;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
      margin-bottom: 20px;
    }
    h1 {
      font-size: 2.5em;
      color: #d6336c;
    }
    .countdown {
      font-size: 1.5em;
      margin-top: 20px;
      color: #444;
    }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
      padding: 20px;
    }
    .gallery img {
      width: 100%;
      border-radius: 15px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.2);
    }
    .guestbook {
      margin: 40px 20px;
      padding: 20px;
      background: white;
      border-radius: 15px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
    }
    textarea {
      width: 80%;
      height: 80px;
      padding: 10px;
      border-radius: 10px;
      border: 1px solid #ccc;
      resize: none;
    }
    button {
      margin-top: 10px;
      padding: 10px 20px;
      border: none;
      border-radius: 10px;
      background: #d6336c;
      color: white;
      cursor: pointer;
      font-size: 1em;
    }
    button:hover {
      background: #c2185b;
    }
    .messages {
      margin-top: 20px;
      text-align: left;
    }
    .message {
      background: #f8f8f8;
      padding: 10px;
      border-radius: 8px;
      margin-bottom: 10px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
  </style>
</head>
<body>
  <header>
    <img src="foto-aca.jpg" alt="Foto Aca" />
    <h1>Selamat Ulang Tahun, Aca! 🎉</h1>
    <p>4 Oktober adalah hari spesialmu 🌸</p>
    <div class="countdown" id="countdown"></div>
  </header>  <section class="gallery">
    <img src="https://source.unsplash.com/400x300/?birthday" alt="Birthday">
    <img src="https://source.unsplash.com/400x300/?cake" alt="Cake">
    <img src="https://source.unsplash.com/400x300/?celebration" alt="Celebration">
    <img src="foto-aca.jpg" alt="Aca" />
  </section>  <section class="guestbook">
    <h2>Ucapan untuk Aca 💌</h2>
    <textarea id="wishInput" placeholder="Tulis ucapanmu di sini..."></textarea><br>
    <button onclick="addMessage()">Kirim</button>
    <div class="messages" id="messages"></div>
  </section>  <!-- Musik latar otomatis --><audio id="bgMusic" src="Selamat Ulang Tahun [Jamrud].mp3" autoplay loop></audio>

  <script>
    // Countdown ke 4 Oktober
    const targetDate = new Date(new Date().getFullYear(), 9, 4).getTime();
    const countdownEl = document.getElementById("countdown");

    setInterval(() => {
      const now = new Date().getTime();
      const distance = targetDate - now;

      if (distance < 0) {
        countdownEl.innerHTML = "Hari ini ulang tahun Aca! 🎂🎉";
        return;
      }

      const days = Math.floor(distance / (1000 * 60 * 60 * 24));
      const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
      const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
      const seconds = Math.floor((distance % (1000 * 60)) / 1000);

      countdownEl.innerHTML = `${days}h ${hours}j ${minutes}m ${seconds}d`;
    }, 1000);

    // Guestbook
    function addMessage() {
      const input = document.getElementById("wishInput");
      const messages = document.getElementById("messages");
      if (input.value.trim() !== "") {
        const div = document.createElement("div");
        div.className = "message";
        div.textContent = input.value;
        messages.appendChild(div);
        input.value = "";
      }
    }
  </script></body>
</html>
