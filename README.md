<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tienda Free Fire - Diamantes y Cuentas</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      margin: 0;
      background: #0e0e0e;
      color: white;
    }
    header {
      background: linear-gradient(90deg, #ffcc00, #ff6600);
      padding: 15px;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 2em;
    }
    .productos {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      margin: 30px;
    }
    .card {
      background: #1a1a1a;
      border-radius: 10px;
      margin: 15px;
      width: 250px;
      box-shadow: 0 0 10px #ff6600;
      transition: transform 0.2s;
    }
    .card:hover {
      transform: scale(1.05);
    }
    .card img {
      width: 100%;
      border-radius: 10px 10px 0 0;
    }
    .card h3 {
      text-align: center;
      color: #ffcc00;
    }
    .card p {
      padding: 0 15px;
      text-align: center;
    }
    .card button {
      background: #ff6600;
      color: white;
      border: none;
      padding: 10px;
      width: 100%;
      border-radius: 0 0 10px 10px;
      cursor: pointer;
      font-size: 1em;
    }
    .card button:hover {
      background: #ffcc00;
      color: black;
    }
    footer {
      text-align: center;
      padding: 20px;
      background: #111;
      font-size: 0.9em;
      color: #ccc;
    }
  </style>
</head>
<body>
  <header>
    <h1>Tienda Free Fire 🔥</h1>
    <p>Compra diamantes, cuentas y skins seguras</p>
  </header>

  <section class="productos">
    <div class="card">
      <img src="https://i.imgur.com/8b0P1rS.png" alt="Diamantes">
      <h3>1000 Diamantes</h3>
      <p>$4.99 USD</p>
      <button>Comprar</button>
    </div>
    <div class="card">
      <img src="https://i.imgur.com/ucOdMpf.png" alt="Cuenta Free Fire">
      <h3>Cuenta Élite</h3>
      <p>$9.99 USD</p>
      <button>Comprar</button>
    </div>
    <div class="card">
      <img src="https://i.imgur.com/bvzpoeF.png" alt="Skin">
      <h3>Skin Legendaria</h3>
      <p>$2.99 USD</p>
      <button>Comprar</button>
    </div>
  </section>

  <footer>
    © 2025 Tienda Free Fire. No afiliada con Garena.
  </footer>
</body>
</html>
