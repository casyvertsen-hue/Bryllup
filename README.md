# Bryllup


<html lang="no">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bryllup</title>
  <style>
    body {font-family: Arial, sans-serif; margin:0; background:#f9f6f2; color:#333; text-align:center;}
    header {background:url('https://images.unsplash.com/photo-1522673607200-164d1b6ce486?q=80&w=1200') center/cover no-repeat; color:white; padding:100px 20px;}
    header h1 {font-size:48px; margin:0;}
    section {padding:40px 20px; max-width:900px; margin:auto;}
    .box {background:white; padding:20px; margin:20px 0; border-radius:10px; box-shadow:0 4px 10px rgba(0,0,0,0.05);} 
    img {max-width:100%; border-radius:10px; margin-top:10px;}
    iframe {width:100%; height:300px; border:0; border-radius:10px;}
    #countdown {font-size:24px; margin-top:10px;}
    footer {padding:20px; font-size:14px; color:#777;}
  </style>
</head>
<body>

<header>
  <h1> Åshild & Cedrick </h1>
  <p>Vi gifter oss!</p>
  <p><strong>Dato:</strong> <span id="wedding-date">2026-08-15</span></p>
  <div id="countdown"></div>
</header>

<section>

  <div class="box">
    <h2>Vårt bilde 💛</h2>
    <img src="https://images.unsplash.com/photo-1519741497674-611481863552?q=80&w=800" alt="Bryllupsbilde">
    <p>Bytt ut bildet med deres eget ved å endre URL 👆</p>
  </div>

  <div class="box">
    <h2>Praktisk informasjon</h2>
    <p><strong>Sted:</strong> [Lokasjon]</p>
    <p><strong>Tid:</strong> [Tidspunkt]</p>
    <p><strong>Kleskode:</strong> [Kleskode]</p>
  </div>

  <div class="box">
    <h2>Kart til Kirke 📍</h2>
    <iframe src="https://www.google.com/maps?q=Vestbygda+kapell&output=embed"></iframe>
    <p>Endre kartet ved å bytte ut "Oslo" i lenken</p>
  </div>

<div class="box">
    <h2>Kart til Festen 📍</h2>
    <iframe src="https://www.google.com/maps?q=Spind+grendehus+AL&output=embed"></iframe>
    <p>Endre kartet ved å bytte ut "Oslo" i lenken</p>
  </div>

  <div class="box">
    <h2>Program</h2>
    <p>[Legg inn program for dagen]</p>
  </div>

  <div class="box">
    <h2>Overnatting</h2>
    <p>[Hotell / info]</p>
  </div>

  <div class="box">
    <h2>RSVP 📝</h2>
    <p>Fyll ut skjema under:</p>
    <iframe src="https://docs.google.com/forms/d/e/EXAMPLE/viewform?embedded=true">Laster…</iframe>
    <p>Tips: Lag et Google Form og lim inn lenken her</p>
  </div>

  <div class="box">
    <h2>Kontakt</h2>
    <p>Toastmaster: [Navn + kontakt]</p>
  </div>

</section>

<footer>
  <p>Vi gleder oss til å feire med dere 💛</p>
</footer>

<script>
  const weddingDate = new Date(document.getElementById('wedding-date').innerText).getTime();
  const countdownEl = document.getElementById('countdown');

  setInterval(() => {
    const now = new Date().getTime();
    const diff = weddingDate - now;

    if (diff <= 0) {
      countdownEl.innerHTML = "🎉 Dagen er her!";
      return;
    }

    const days = Math.floor(diff / (1000 * 60 * 60 * 24));
    const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
    const minutes = Math.floor((diff / (1000 * 60)) % 60);

    countdownEl.innerHTML = `⏳ ${days} dager, ${hours} timer, ${minutes} minutter igjen`;
  }, 1000);
</script>

</body>
</html>
