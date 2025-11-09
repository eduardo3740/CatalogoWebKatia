<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Katia Unicornio · Catálogo</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <header>
    <img src="katia_logo.png" alt="Katia Unicornio Logo" class="logo">
    <h1>Katia Unicornio</h1>
    <p class="slogan">Detalles que encantan ✨</p>
  </header>

  <nav class="menu">
    <button onclick="filtrar('todos')">Todos</button>
    <button onclick="filtrar('aretes')">Aretes</button>
    <button onclick="filtrar('brazaletes')">Brazaletes</button>
    <button onclick="filtrar('anillos')">Anillos</button>
    <button onclick="filtrar('cadenas')">Cadenas</button>
    <button onclick="filtrar('collares')">Collares</button>
    <button onclick="filtrar('pasadores')">Pasadores</button>
    <button onclick="filtrar('esclavas')">Esclavas</button>
    <button onclick="filtrar('pulseras')">Pulseras</button>
    <button onclick="filtrar('sets')">Sets</button>
    <button onclick="filtrar('chokers')">Chokers</button>
    <button onclick="filtrar('dijes')">Dijes</button>
  </nav>

  <main id="catalogo"></main>

  <footer>
    <p>© 2025 Katia Unicornio · Joyería con estilo</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
