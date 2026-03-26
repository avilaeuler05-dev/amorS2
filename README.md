<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para nervosinha do Euler ❤️</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  height: 100vh;
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  background: black;
  overflow: hidden;
  color: white;
}

/* fundo animado */
.background {
  position: absolute;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle at center, #ff4d6d, #000);
  animation: pulse 5s infinite alternate;
  z-index: -1;
}

@keyframes pulse {
  0% {filter: brightness(0.8);}
  100% {filter: brightness(1.2);}
}

/* container */
.container {
  text-align: center;
  padding: 20px;
  max-width: 90%;
}

/* texto */
h1 {
  font-size: 2em;
  margin-bottom: 15px;
}

p {
  font-size: 1.2em;
  margin-bottom: 20px;
}

/* botões */
.buttons {
  position: relative;
  height: 150px;
}

button {
  padding: 12px 25px;
  font-size: 1em;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  position: absolute;
  transition: 0.3s;
}

/* botão sim */
#sim {
  background: #fff;
  color: #ff4d6d;
  left: 20%;
}

/* botão não */
#nao {
  background: #ff4d6d;
  color: white;
  right: 20%;
}

/* mensagem final */
#final {
  display: none;
  margin-top: 20px;
  font-size: 1.4em;
}
</style>
</head>

<body>

<div class="background"></div>

<div class="container">
  <h1>Maria Olivia ❤️</h1>

  <p>
    Desde que você entrou na minha vida, tudo ficou mais bonito...  
    E eu não consigo mais esconder o que eu sinto por você.        
    Eu te falei que eu te amo mais e vou te amar para o resto da vida!!!
  </p>

  <p>Você aceita passar o resto da vida comigo? 💖</p>

  <div class="buttons">
    <button id="sim" onclick="aceitou()">SIM 💖</button>
    <button id="nao" onmouseover="fugir()">NÃO 😅</button>
  </div>

  <div id="final">
    💖 Eu imaginei que você não era doida S2 (eu falei que eu te amo mais) 💖
  </div>
</div>

<audio id="musica" loop>
  <source src="https://www.myinstants.com/media/sounds/guns-n-roses-this-i-love.mp3" type="audio/mpeg">
</audio>

<script>
function aceitou() {
  document.getElementById("final").style.display = "block";
  document.getElementById("musica").play();
}

/* botão não foge */
function fugir() {
  let btn = document.getElementById("nao");
  let x = Math.random() * (window.innerWidth - 100);
  let y = Math.random() * (window.innerHeight - 50);

  btn.style.left = x + "px";
  btn.style.top = y + "px";
}
</script>

</body>
</html>
