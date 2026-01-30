<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Obtén tu mejor versión</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body, html {
  width: 100%;
  height: 100%;
  overflow-x: hidden;
  background: black;
}

/* VIDEO MATRIX */
.video-bg {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: -2;
}

/* OSCURECER UN POCO */
.overlay {
  position: fixed;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.6);
  z-index: -1;
}

/* CONTENIDO */
.container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 30px;
  text-align: center;
}

/* TEXTO Y BOTONES ESTILO IPHONE */
.card {
  background: white;
  color: black;
  padding: 14px 26px;
  border-radius: 20px;
  font-weight: bold;
  margin-bottom: 20px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.4);
}

/* IMAGEN */
.hero-img {
  width: 260px;
  margin: 25px 0;
}

/* BOTONES */
.buttons {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  justify-content: center;
}

.buttons a {
  text-decoration: none;
  background: white;
  color: black;
  padding: 14px 22px;
  border-radius: 20px;
  font-weight: bold;
  box-shadow: 0 10px 30px rgba(0,0,0,0.4);
}
</style>
</head>

<body>

<!-- VIDEO MATRIX -->
<video class="video-bg" autoplay muted loop>
  <source src="matrix.mp4" type="video/mp4">
</video>

<div class="overlay"></div>

<div class="container">

  <!-- TEXTO -->
  <div class="card">
    OBTÉN TU MEJOR VERSIÓN
  </div>

  <!-- IMAGEN -->
  <img src="sombra.png" class="hero-img">

  <!-- BOTONES -->
  <div class="buttons">
    <a href="https://hotmart.com">Comprar en Hotmart</a>
    <a href="https://whop.com">Comprar en Whop</a>
  </div>

</div>

</body>
</html>

