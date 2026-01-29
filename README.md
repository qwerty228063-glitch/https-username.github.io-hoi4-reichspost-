# https-username.github.io-hoi4-reichspost- <!-- ========================= index.html ========================= -->
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <title>HOI4 REICHSPOST</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- Google Fonts (Fraktur-like + old serif) -->
  <link href="https://fonts.googleapis.com/css2?family=UnifrakturMaguntia&family=IM+Fell+English:ital@0;1&display=swap" rel="stylesheet">

  <link rel="stylesheet" href="style.css" />

  <!-- Firebase SDKs -->
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-storage-compat.js"></script>
</head>
<body>

<header class="header">
  <h1>DER PANZER VORAN!</h1>
  <div class="subhead">Официальный вестник сообщества Hearts of Iron IV</div>
</header>

<nav class="nav">
  <button data-page="login">Вход</button>
  <button data-page="redaktion">Редакция</button>
  <button data-page="lobby">Военные планы</button>
  <button data-page="gallery">Bildberichte</button>
  <button data-page="strategy">Стратегическая часть</button>
  <button data-page="leaders">Герои движения</button>
</nav>

<main id="app">

  <!-- LOGIN -->
  <section id="login" class="page">
    <h2>Авторизация</h2>
    <button id="login-discord">Войти через Discord</button>
    <button id="login-steam">Войти через Steam</button>
  </section>

  <!-- REDAKTION -->
  <section id="redaktion" class="page">
    <h2>Редакция</h2>
    <p>Добро пожаловать в центральную редакцию сообщества.</p>
  </section>

  <!-- LOBBY -->
  <section id="lobby" class="page">
    <h2>Военные планы</h2>

    <form id="createLobby">
      <input type="text" placeholder="Название кампании" required />
      <input type="datetime-local" required />
      <input type="number" min="12" max="36" placeholder="Макс. игроков" />
      <input type="text" placeholder="Пароль (опц.)" />
      <button type="submit">Neues Spiel ankündigen</button>
    </form>

    <div id="lobbyList" class="columns"></div>
  </section>

  <!-- GALLERY -->
  <section id="gallery" class="page">
    <h2>Bildberichte</h2>
    <input type="file" id="uploadMedia" accept="image/*,video/*" />
    <div id="galleryGrid" class="columns"></div>
  </section>

  <!-- STRATEGY -->
  <section id="strategy" class="page">
    <h2>Стратегическая часть</h2>
    <textarea id="strategyText" placeholder="Ваш стратегический материал"></textarea>
    <input type="file" id="strategyImage" accept="image/*" />
    <button id="postStrategy">Опубликовать</button>
    <div id="strategyPosts" class="columns"></div>
  </section>

  <!-- LEADERS -->
  <section id="leaders" class="page">
    <h2>Герои движения</h2>
    <table id="leaderboard">
      <thead>
        <tr><th>#</th><th>Игрок</th><th>Очки</th></tr>
      </thead>
      <tbody></tbody>
    </table>
  </section>

</main>

<footer>
  <div>Eigentümer und Herausgeber: DeniumC</div>
</footer>

<script src="script.js"></script>
</body>
</html>
