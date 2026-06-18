<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rap Academy by El Sidi</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#111;
color:white;
}

header{
background:#000;
padding:20px;
text-align:center;
border-bottom:3px solid gold;
}

header h1{
color:gold;
}

nav{
margin-top:15px;
}

nav a{
color:white;
text-decoration:none;
margin:10px;
font-weight:bold;
}

.hero{
padding:60px 20px;
text-align:center;
}

.hero h2{
color:gold;
font-size:2rem;
}

.btn{
display:inline-block;
margin-top:20px;
padding:12px 25px;
background:gold;
color:black;
text-decoration:none;
border-radius:5px;
font-weight:bold;
}

section{
padding:40px 20px;
}

.card{
background:#1d1d1d;
padding:20px;
margin-top:15px;
border-radius:10px;
}

h2{
color:gold;
margin-bottom:15px;
}

textarea{
width:100%;
height:180px;
padding:10px;
border:none;
border-radius:5px;
}

input{
width:100%;
padding:10px;
margin-top:10px;
border:none;
border-radius:5px;
}

button{
padding:10px 20px;
margin-top:10px;
background:gold;
border:none;
cursor:pointer;
font-weight:bold;
}

footer{
background:#000;
text-align:center;
padding:20px;
margin-top:40px;
}
</style>
</head>
<body>

<header>
<h1>🎤 RAP ACADEMY BY EL SIDI</h1>

<nav>
<a href="#cours">Cours</a>
<a href="#studio">Studio</a>
<a href="#rimes">Rimes</a>
<a href="#defi">Défi</a>
</nav>
</header>

<section class="hero">
<h2>Apprends à rapper comme un pro</h2>
<p>Flow • Rimes • Punchlines • Écriture</p>
<a href="#cours" class="btn">Commencer</a>
</section>

<section id="cours">
<h2>📚 Cours de Rap</h2>

<div class="card">
<h3>1. Les rimes</h3>
<p>Fais rimer les fins de phrases pour rendre ton texte plus musical.</p>
</div>

<div class="card">
<h3>2. Le flow</h3>
<p>Travaille ton rythme sur différentes instrumentales.</p>
</div>

<div class="card">
<h3>3. Les punchlines</h3>
<p>Crée des phrases marquantes qui restent en tête.</p>
</div>
</section>

<section id="studio">
<h2>✍️ Studio d'écriture</h2>

<div class="card">
<textarea placeholder="Écris ton texte ici..."></textarea>
</div>
</section>

<section id="rimes">
<h2>🔥 Générateur de rimes</h2>

<div class="card">
<input type="text" id="mot" placeholder="Entre un mot">
<button onclick="genererRimes()">Trouver des rimes</button>

<p id="resultat" style="margin-top:15px;"></p>
</div>
</section>

<section id="defi">
<h2>🏆 Défi de la semaine</h2>

<div class="card">
<p>Écris 8 mesures sur ton parcours et tes rêves.</p>
</div>
</section>

<section>
<h2>📱 Réseaux sociaux</h2>

<div class="card">
<p>Instagram : @elsidi</p>
<p>TikTok : @elsidi</p>
<p>YouTube : El Sidi</p>
</div>
</section>

<footer>
<p>© 2026 Rap Academy by El Sidi</p>
</footer>

<script>
function genererRimes(){

let mot=document.getElementById("mot").value.toLowerCase();

let rimes={
"amour":"toujours, retour, parcours",
"vie":"envie, survie, harmonie",
"rue":"vue, connue, perdue",
"rêve":"élève, relève, s'achève",
"argent":"gentiment, lentement, brillamment"
};

let resultat=document.getElementById("resultat");

if(rimes[mot]){
resultat.innerHTML="Rimes : "+rimes[mot];
}else{
resultat.innerHTML="Aucune rime enregistrée pour ce mot.";
}
}
</script>

</body>
</html>
