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
/* ========================= style.css ========================= */
body {
  margin: 0;
  background: #f4ecd8;
  color: #000;
  font-family: 'IM Fell English', serif;
}

.header {
  text-align: center;
  border-bottom: 4px double #000;
  padding: 20px;
}

.header h1 {
  font-family: 'UnifrakturMaguntia', cursive;
  font-size: 64px;
  margin: 0;
  color: #990000;
}

.subhead {
  font-style: italic;
  font-size: 18px;
}

.nav {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  border-bottom: 2px solid #000;
}

.nav button {
  background: none;
  border: none;
  padding: 10px 15px;
  font-family: 'UnifrakturMaguntia';
  font-size: 18px;
  cursor: pointer;
}

.page {
  display: none;
  padding: 20px;
}

.page.active {
  display: block;
}

.columns {
  column-count: 3;
  column-gap: 20px;
}

@media (max-width: 800px) {
  .columns { column-count: 1; }
  .header h1 { font-size: 42px; }
}

h2 {
  font-family: 'UnifrakturMaguntia';
  border-bottom: 2px solid #000;
}

article, .card {
  break-inside: avoid;
  border: 1px solid #000;
  padding: 10px;
  margin-bottom: 15px;
  background: #fffaf0;
}

button {
  background: #990000;
  color: #fff;
  border: none;
  padding: 8px 12px;
  cursor: pointer;
}

footer {
  border-top: 2px solid #000;
  text-align: center;
  font-size: 12px;
  padding: 10px;
}
// ========================= script.js =========================

// Firebase config (ЗАМЕНИТЬ НА СВОЙ)
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "XXXX",
  appId: "XXXX"
};

firebase.initializeApp(firebaseConfig);

const auth = firebase.auth();
const db = firebase.firestore();
const storage = firebase.storage();

// Navigation
document.querySelectorAll('.nav button').forEach(btn => {
  btn.onclick = () => {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.getElementById(btn.dataset.page).classList.add('active');
  };
});

// OAuth Providers
const discordProvider = new firebase.auth.OAuthProvider('oidc.discord');
// Steam requires Custom OIDC provider configured in Firebase console
const steamProvider = new firebase.auth.OAuthProvider('oidc.steam');

document.getElementById('login-discord').onclick = () =>
  auth.signInWithPopup(discordProvider);

document.getElementById('login-steam').onclick = () =>
  auth.signInWithPopup(steamProvider);

// Lobbies
const lobbyList = document.getElementById('lobbyList');

db.collection('lobbies').onSnapshot(snap => {
  lobbyList.innerHTML = '';
  snap.forEach(doc => {
    const d = doc.data();
    const el = document.createElement('div');
    el.className = 'card';
    el.innerHTML = `<h3>KRIEGSPLAN №${doc.id}</h3><p>${d.name}</p>`;
    lobbyList.appendChild(el);
  });
});

document.getElementById('createLobby').onsubmit = e => {
  e.preventDefault();
  const f = e.target.elements;
  db.collection('lobbies').add({
    name: f[0].value,
    date: f[1].value,
    max: f[2].value,
    owner: auth.currentUser.uid
  });
  e.target.reset();
};

// Gallery upload
document.getElementById('uploadMedia').onchange = e => {
  const file = e.target.files[0];
  const ref = storage.ref('media/' + Date.now() + file.name);
  ref.put(file).then(() => {
    ref.getDownloadURL().then(url => {
      db.collection('gallery').add({
        url,
        user: auth.currentUser.uid,
        created: firebase.firestore.FieldValue.serverTimestamp()
      });
    });
  });
};

db.collection('gallery').onSnapshot(snap => {
  const grid = document.getElementById('galleryGrid');
  grid.innerHTML = '';
  snap.forEach(doc => {
    const d = doc.data();
    const el = document.createElement('div');
    el.className = 'card';
    el.innerHTML = `<img src="${d.url}" style="width:100%">`;
    grid.appendChild(el);
  });
});

// Leaderboard
db.collection('users').orderBy('score', 'desc').limit(20)
  .onSnapshot(snap => {
    const body = document.querySelector('#leaderboard tbody');
    body.innerHTML = '';
    let i = 1;
    snap.forEach(doc => {
      const d = doc.data();
      body.innerHTML += `<tr><td>${i++}</td><td>${d.name}</td><td>${d.score}</td></tr>`;
    });
  });

/*
========================= FIREBASE SECURITY RULES =========================

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}

storage.rules:
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}

=======================================================================
*/
