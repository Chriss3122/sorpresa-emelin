# sorpresa-emelin<!DOCTYPE html>

<html lang="es">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Un mensajito para ti 💗</title>

<style>

body {

  background: linear-gradient(135deg,#ffe4ed,#f8c6d9);

  font-family: Georgia,serif;

  color:#843c5b;

  text-align:center;

  padding:50px 18px;

}

.card {

  background:#fffafc;

  padding:30px 20px;

  border-radius:25px;

  max-width:390px;

  margin:50px auto;

  box-shadow:0 10px 30px #b66b8033;

}

h1 {font-size:27px}

button {

  background:#bd547d;

  color:white;

  border:0;

  border-radius:30px;

  padding:15px 20px;

  font-size:16px;

  margin:15px 0;

}

#second,#message {display:none}

p {font-size:18px;line-height:1.7}

</style>

</head>

<body>

<div class="card">

  <div style="font-size:40px">💗</div>

  <h1>Un detalle para ti</h1>

  <p>He preparado algo especial...</p>

  <button onclick="first()">No abras esto si no quieres sonreír</button>

  <div id="second">

    <p>¡Sabía que tenías curiosidad! 🥰</p>

    <button onclick="openMessage()">Abrir mensajito 💌</button>

  </div>

  <div id="message">

    <p>Siempre estás en mi memoria y en mi corazón, llevo 2 años amándote en silencio y adorando el momento en que nos conocimos en aquel curso. Cuídate mucho siempre mientras yo esté lejos porque aún me faltan muchos más masajes por darte.</p>

    <div style="font-size:35px">❤️</div>

  </div>

</div>

<script>

function first(){

 document.getElementById('second').style.display='block';

}

function openMessage(){

 document.getElementById('message').style.display='block';

}

</script>

</body>

</html>