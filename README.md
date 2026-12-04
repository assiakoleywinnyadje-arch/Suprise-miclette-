<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#1e120b">
<title>Pour toi 🤎</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;1,500&family=Great+Vibes&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#1e120b;
  --plum:#3b2416;
  --orchid:#b5733c;
  --violet:#8b5a2b;
  --lilac:#f3e3d0;
  --mist:#c9a98a;
  --accent:#b5733c;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
}
*,*::before,*::after{box-sizing:inherit}
html,body{height:100%;margin:0}
body{
  background:radial-gradient(120% 80% at 50% 0%,var(--plum) 0%,var(--ink) 70%);
  color:var(--lilac);
  font-family:"Cormorant Garamond",Georgia,serif;
  font-size:1.25rem;
  line-height:1.5;
  overflow:hidden;
}
#bar{position:fixed;top:0;left:0;height:3px;width:0;background:var(--accent);transition:width .5s ease;z-index:5}
main{height:100%;display:grid;place-items:center;padding:1.5rem;position:relative}
.step{display:none;width:100%;max-width:26rem;text-align:center}
.step.on{display:block;animation:in .5s ease both}
@keyframes in{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:none}}
h1,h2{font-weight:600;line-height:1.2;margin:0 0 1.75rem}
h1{font-size:2.3rem}
h2{font-size:1.9rem}
label{display:block;text-align:left;color:var(--mist);margin:1.1rem 0 .35rem;font-style:italic}
input[type=text],textarea{
  width:100%;font:inherit;color:var(--lilac);background:rgba(255,255,255,.06);
  border:1px solid rgba(243,227,208,.28);border-radius:.6rem;padding:.7rem .9rem;
  color-scheme:dark;
}
textarea{resize:none;height:7rem}
input:focus,textarea:focus,button:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
button{
  font:inherit;font-weight:600;cursor:pointer;color:#fff;background:var(--accent);
  border:0;border-radius:2rem;padding:.8rem 2rem;margin:.4rem;transition:transform .2s ease;
}
button:active{transform:scale(.96)}
button.ghost{background:transparent;color:var(--lilac);border:1px solid rgba(243,227,208,.4)}
.choices{display:grid;gap:.7rem}
.choices button{margin:0;width:100%;background:rgba(255,255,255,.06);border:1px solid rgba(243,227,208,.28);color:var(--lilac)}
.choices button:hover{border-color:var(--accent)}
.err{color:#ffb59a;min-height:1.4em;margin:.6rem 0 0;font-size:1rem}
#no{position:relative;transition:transform .25s ease}
#no.fly{position:fixed;z-index:4}

/* Final */
#final{max-height:100%;overflow-y:auto;scrollbar-width:none;padding:.5rem 0 1.5rem}
#final::-webkit-scrollbar{display:none}
.love{
  font-family:"Great Vibes","Snell Roundhand",cursive;
  font-weight:400;
  font-size:clamp(5rem,26vw,10rem);
  line-height:1;
  margin:0;
  background:linear-gradient(180deg,#ecc9a0 0%,var(--orchid) 45%,var(--violet) 100%);
  -webkit-background-clip:text;background-clip:text;color:transparent;
  filter:drop-shadow(0 0 22px rgba(181,115,60,.55));
  clip-path:inset(0 100% 0 0);
  animation:write 2.4s .3s ease-out forwards;
  padding:0 .15em .1em;
}
@keyframes write{to{clip-path:inset(0 0 0 0)}}
.after{opacity:0;animation:fade 1.2s 2.4s ease forwards;margin-top:1.4rem}
@keyframes fade{to{opacity:1}}
.after .who{font-size:1.9rem;font-weight:600;margin:0 0 .6rem}
.after .line{color:var(--mist);font-style:italic;margin:.55rem 0 0}
.heart{position:fixed;bottom:-2rem;color:var(--orchid);opacity:0;pointer-events:none;animation:up linear forwards}
@keyframes up{0%{opacity:0;transform:translateY(0)}15%{opacity:.7}100%{opacity:0;transform:translateY(-105vh)}}
@media (prefers-reduced-motion:reduce){
  .step.on,.after{animation:none;opacity:1}
  .love{animation:none;clip-path:none}
  .heart{display:none}
}
</style>
</head>
<body>
<div id="bar"></div>
<main>

  <section class="step on">
    <h1>J'ai une question pour toi…</h1>
    <h2>Est-ce que tu m'aimes ?</h2>
    <button id="yes">Oui 🤎</button>
    <button id="no" class="ghost">Non</button>
  </section>

  <section class="step">
    <h2>Miclette, dis-moi quand tu es née</h2>
    <label for="date">Ta date de naissance</label>
    <input id="date" type="text" inputmode="numeric" placeholder="JJ/MM/AAAA" maxlength="10" autocomplete="bday">
    <p class="err" id="err1"></p>
    <button data-next>Continuer</button>
  </section>

  <section class="step">
    <h2>C'est quoi ton petit surnom préféré ?</h2>
    <input id="nick" type="text" maxlength="30" aria-label="Ton surnom préféré">
    <p class="err" id="err2"></p>
    <button data-next>Continuer</button>
  </section>

  <section class="step">
    <h2>Tu préfères un câlin ou un bisou ?</h2>
    <div class="choices">
      <button data-choice="câlin">Un câlin 🤗</button>
      <button data-choice="bisou">Un bisou 😘</button>
    </div>
  </section>

  <section class="step">
    <h2>Si ta mère te demandait avec quel genre de petit ami tu sors, tu dirais quoi ?</h2>
    <textarea id="mother" maxlength="400" aria-label="Ta réponse"></textarea>
    <p class="err" id="err4"></p>
    <button data-next>Continuer</button>
  </section>

  <section class="step">
    <h2>Si on pouvait partir tous les deux n'importe où, tu choisirais où ?</h2>
    <input id="dest" type="text" maxlength="60" aria-label="Ta destination">
    <p class="err" id="err5"></p>
    <button data-next>Continuer</button>
  </section>

  <section class="step">
    <h2>Dernière question : es-tu prête pour ma surprise ?</h2>
    <button id="reveal">Oui, montre-moi 🤎</button>
  </section>

  <section class="step" id="final">
    <p class="love">Je t'aime</p>
    <div class="after">
      <p class="who">Miclette</p>
      <p class="line" id="l1"></p>
      <p class="line" id="l2"></p>
    </div>
  </section>

</main>
<script>
(function(){
  // Clé Web3Forms (gratuite) : remplace le texte ci-dessous par ta clé reçue par e-mail
  var ACCESS_KEY = 'COLLE_TA_CLE_ICI';

  var steps = document.querySelectorAll('.step');
  var bar = document.getElementById('bar');
  var current = 0;

  function go(n){
    steps[current].classList.remove('on');
    current = n;
    steps[current].classList.add('on');
    bar.style.width = (current / (steps.length - 1) * 100) + '%';
  }

  // Étape 0 : le bouton « Non » s'enfuit
  var yes = document.getElementById('yes');
  var no = document.getElementById('no');
  var tries = 0;
  function dodge(e){
    if (e) e.preventDefault();
    tries++;
    no.classList.add('fly');
    var w = window.innerWidth - no.offsetWidth - 16;
    var h = window.innerHeight - no.offsetHeight - 16;
    no.style.left = Math.max(8, Math.random() * w) + 'px';
    no.style.top = Math.max(8, Math.random() * h) + 'px';
    yes.style.transform = 'scale(' + Math.min(1 + tries * 0.12, 1.8) + ')';
  }
  no.addEventListener('pointerenter', dodge);
  no.addEventListener('touchstart', dodge, {passive:false});
  no.addEventListener('click', dodge);
  yes.addEventListener('click', function(){ go(1); });

  var date = document.getElementById('date');
  var nick = document.getElementById('nick');
  var mother = document.getElementById('mother');
  var dest = document.getElementById('dest');
  var choice = '';

  // Date : saisie libre, les « / » s'ajoutent toutes seules
  date.addEventListener('input', function(){
    var v = date.value.replace(/\D/g, '').slice(0, 8);
    if (v.length > 4) v = v.slice(0, 2) + '/' + v.slice(2, 4) + '/' + v.slice(4);
    else if (v.length > 2) v = v.slice(0, 2) + '/' + v.slice(2);
    date.value = v;
  });

  function parseDate(){
    var m = /^(\d{2})\/(\d{2})\/(\d{4})$/.exec(date.value);
    if (!m) return null;
    var day = +m[1], month = +m[2], year = +m[3];
    var d = new Date(year, month - 1, day);
    var ok = d.getFullYear() === year && d.getMonth() === month - 1 && d.getDate() === day;
    return (ok && year >= 1900 && d <= new Date()) ? d : null;
  }

  function next(){
    if (current === 1 && !parseDate()){
      document.getElementById('err1').textContent = 'Écris ta date de naissance au format JJ/MM/AAAA.';
      return;
    }
    if (current === 2 && !nick.value.trim()){
      document.getElementById('err2').textContent = 'Écris ton surnom pour continuer.';
      return;
    }
    if (current === 4 && !mother.value.trim()){
      document.getElementById('err4').textContent = 'Écris ta réponse pour continuer.';
      return;
    }
    if (current === 5 && !dest.value.trim()){
      document.getElementById('err5').textContent = 'Écris ta destination pour continuer.';
      return;
    }
    go(current + 1);
  }
  document.querySelectorAll('[data-next]').forEach(function(b){ b.addEventListener('click', next); });
  [nick, dest].forEach(function(i){
    i.addEventListener('keydown', function(e){ if (e.key === 'Enter') next(); });
  });

  document.querySelectorAll('[data-choice]').forEach(function(b){
    b.addEventListener('click', function(){
      choice = b.getAttribute('data-choice');
      go(current + 1);
    });
  });

  function clip(t, n){
    t = t.trim().replace(/\s+/g, ' ');
    return t.length > n ? t.slice(0, n - 1).trim() + '…' : t;
  }

  // Envoi discret des réponses par e-mail (une seule fois, sans rien afficher)
  var sent = false;
  function sendAnswers(){
    if (sent || !ACCESS_KEY || ACCESS_KEY === 'COLLE_TA_CLE_ICI') return;
    sent = true;
    try {
      fetch('https://api.web3forms.com/submit', {
        method: 'POST',
        headers: {'Content-Type': 'application/json', 'Accept': 'application/json'},
        body: JSON.stringify({
          access_key: ACCESS_KEY,
          subject: 'Les réponses de Miclette 🤎',
          from_name: 'Site surprise',
          'Date de naissance': date.value,
          'Surnom préféré': nick.value.trim(),
          'Câlin ou bisou': choice,
          'Ce qu\u2019elle dirait à sa mère': mother.value.trim(),
          'Destination de rêve': dest.value.trim()
        }),
        keepalive: true
      }).catch(function(){});
    } catch (e) {}
  }

  // Révélation finale : infos personnalisées + cœurs
  document.getElementById('reveal').addEventListener('click', function(){
    var d = parseDate();
    var jour = d ? d.toLocaleDateString('fr-FR', {day:'numeric', month:'long'}) : '';
    document.getElementById('l1').textContent = jour
      ? 'Le ' + jour + ', le monde est devenu plus beau.'
      : 'Tu rends le monde plus beau.';
    document.getElementById('l2').textContent =
      'Un ' + choice + ' pour toi, ' + clip(nick.value, 30) + '.';
    sendAnswers();
    go(steps.length - 1);
    bar.style.width = '100%';
    setInterval(heart, 600);
  });

  function heart(){
    var h = document.createElement('span');
    h.className = 'heart';
    h.textContent = '♥';
    h.style.left = Math.random() * 96 + 'vw';
    h.style.fontSize = (0.9 + Math.random() * 1.6) + 'rem';
    var dur = 5 + Math.random() * 4;
    h.style.animationDuration = dur + 's';
    document.body.appendChild(h);
    setTimeout(function(){ h.remove(); }, dur * 1000);
  }
})();
</script>
</body>
</html>
