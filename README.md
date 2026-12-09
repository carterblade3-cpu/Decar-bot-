<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#100d18">
<title>DECAR BOT</title>

<style>
* { box-sizing:border-box; }

body {
  margin:0;
  padding:20px;
  background:#100d18;
  color:white;
  font-family:Arial,sans-serif;
}

header {
  text-align:center;
  padding:25px;
  color:#c084fc;
  font-size:27px;
  font-weight:bold;
}

.card {
  background:#211a2c;
  padding:20px;
  border-radius:16px;
  margin:15px 0;
}

h2 { color:#c084fc; }

.number {
  font-size:32px;
  font-weight:bold;
}

button {
  width:100%;
  padding:15px;
  border:0;
  border-radius:12px;
  margin:8px 0;
  font-size:16px;
  font-weight:bold;
  color:white;
  background:linear-gradient(90deg,#9333ea,#db2777);
}

.secondary {
  background:#382747;
}

.status {
  color:#a78bfa;
  text-align:center;
  padding:12px;
}

small { color:#aaa; }
</style>
</head>

<body>

<header>DECAR BOT</header>

<div class="card">
<h2>Tableau de bord</h2>
<p>Bienvenue dans DECAR BOT</p>
<p>Statut : <span id="status">Arrêté</span></p>
</div>

<div class="card">
<h2>❤️ Likes suivis</h2>
<div class="number" id="likes">0</div>
</div>

<div class="card">
<h2>👥 Abonnements suivis</h2>
<div class="number" id="follows">0</div>
</div>

<div class="card">
<h2>Commandes</h2>

<button onclick="startBot()">▶ DÉMARRER</button>

<button class="secondary" onclick="stopBot()">
■ ARRÊTER
</button>

<button class="secondary" onclick="resetBot()">
RÉINITIALISER
</button>

</div>

<div class="status" id="message">
DECAR BOT prêt.
</div>

<p><small>
Prototype local : les compteurs sont simulés.
Aucune connexion ni interaction automatique avec Instagram.
</small></p>

<script>
let running = false;
let likes = 0;
let follows = 0;

function startBot() {
  running = true;
  document.getElementById("status").textContent =
    "Suivi actif";
  document.getElementById("message").textContent =
    "Mode démonstration démarré.";
}

function stopBot() {
  running = false;
  document.getElementById("status").textContent =
    "Arrêté";
  document.getElementById("message").textContent =
    "Suivi arrêté.";
}

function resetBot() {
  likes = 0;
  follows = 0;
  document.getElementById("likes").textContent = likes;
  document.getElementById("follows").textContent = follows;
  document.getElementById("message").textContent =
    "Compteurs réinitialisés.";
}
</script>

</body>
</html>
