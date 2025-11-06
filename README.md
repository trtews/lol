# lol
<!doctype html>
<html lang="cs">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>🎉 Překvapení přichází...</title>
  <style>
    body {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
      background: linear-gradient(135deg, #ffe7ba, #ffd6f5);
      text-align: center;
      padding: 50px;
    }
    .card {
      background: white;
      max-width: 500px;
      margin: auto;
      padding: 30px;
      border-radius: 12px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.1);
    }
    h1 { font-size: 28px; }
    #secs { font-weight: bold; color: #d63384; }
    button {
      margin-top: 15px;
      background: #f3f3f3;
      border: 1px solid #ccc;
      border-radius: 6px;
      padding: 8px 14px;
      cursor: pointer;
    }
    small {
      display: block;
      margin-top: 25px;
      color: #666;
      font-size: 13px;
    }
    iframe {
      margin-top: 20px;
      border-radius: 12px;
      max-width: 100%;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>🎉 Připrav se na překvapení!</h1>
    <p>Za <span id="secs">5</span> sekund začne něco legendárního...</p>
    <button id="cancel">Zrušit</button>
    <small>Jen sranda — žádná data se nikam neposílají 😄</small>

    <!-- Zde se video vloží po odpočtu -->
    <div id="video-container"></div>
  </div>

  <script>
    const videoUrl = "https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=1&rel=0";
    let t = 5;
    const secs = document.getElementById('secs');
    const cancelBtn = document.getElementById('cancel');
    const container = document.getElementById('video-container');

    const timer = setInterval(() => {
      t--;
      secs.textContent = t;
      if (t <= 0) {
        clearInterval(timer);
        // Vytvoří iframe a vloží video přímo na stránku
        const iframe = document.createElement('iframe');
        iframe.width = "560";
        iframe.height = "315";
        iframe.src = videoUrl;
        iframe.frameBorder = "0";
        iframe.allow = "autoplay; encrypted-media";
        iframe.allowFullscreen = true;
        container.appendChild(iframe);
      }
    }, 1000);

    cancelBtn.addEventListener('click', () => {
      clearInterval(timer);
      alert("Dobře, žádné překvapení 😉");
    });
  </script>
</body>
</html>

