# pralinky-navody
fotky a popisy
<!DOCTYPE html>
<html lang="cs">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vánoční pralinky</title>
  <style>
    :root {
      --bg: #140f0c;
      --card: #221914;
      --text: #f7efe8;
      --muted: #cbb9aa;
      --accent: #d4a373;
      --border: rgba(255, 255, 255, 0.1);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }

    header {
      max-width: 1080px;
      margin: 0 auto;
      padding: 3rem 1.25rem 1.5rem;
      text-align: center;
    }

    h1 {
      margin: 0 0 0.5rem;
      font-size: clamp(2rem, 4vw, 3rem);
    }

    header p {
      margin: 0;
      color: var(--muted);
    }

    main {
      max-width: 1080px;
      margin: 0 auto;
      padding: 1rem 1.25rem 4rem;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.25rem;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .card img {
      width: 100%;
      height: 190px;
      object-fit: cover;
      background: #2f231c;
      display: block;
    }

    .card-body {
      padding: 1rem 1.1rem 1.25rem;
    }

    .card h2 {
      margin: 0 0 0.4rem;
      font-size: 1.15rem;
      color: var(--accent);
    }

    .card p {
      margin: 0;
      color: var(--muted);
      font-size: 0.95rem;
    }
  </style>
</head>
<body>
  <header>
    <h1>Vánoční pralinky</h1>
    <p>Přehled příchutí a složení</p>
  </header>

  <main>
    <article class="card">
      <img src="img/karamelove-latte.jpg" alt="Karamelové latté">
      <div class="card-body">
        <h2>Karamelové latté</h2>
        <p>Jemná kávová náplň s karamelovým nádechem (upravte popis dle receptury).</p>
      </div>
    </article>

    <article class="card">
      <img src="img/maria-liker.jpg" alt="Maria likér">
      <div class="card-body">
        <h2>Maria likér</h2>
        <p>Čokoládová pralinka s likérovým středem.</p>
      </div>
    </article>

    <article class="card">
      <img src="img/jahody-se-slehackou.jpg" alt="Jahody se šlehačkou">
      <div class="card-body">
        <h2>Jahody se šlehačkou</h2>
        <p>Ovocný tón jahod zjemněný smetanovým krémem.</p>
      </div>
    </article>

    <article class="card">
      <img src="img/cookies.jpg" alt="Cookies">
      <div class="card-body">
        <h2>Cookies</h2>
        <p>Křupavé kousky sušenek v čokoládové ganache.</p>
      </div>
    </article>

    <article class="card">
      <img src="img/mango.jpg" alt="Mango">
      <div class="card-body">
        <h2>Mango</h2>
        <p>Svěží tropická náplň vyvažující sladkost čokolády.</p>
      </div>
    </article>

    <article class="card">
      <img src="img/whiskey.jpg" alt="Whiskey">
      <div class="card-body">
        <h2>Whiskey</h2>
        <p>Výraznější varianta s jemným kouřovým dozvukem.</p>
      </div>
    </article>

    <article class="card">
      <img src="img/slany-karamel.jpg" alt="Slaný karamel">
      <div class="card-body">
        <h2>Slaný karamel</h2>
        <p>Kontrast tekutého karamelu a špetky soli.</p>
      </div>
    </article>
  </main>
</body>
</html>