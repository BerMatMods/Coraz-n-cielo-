
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>PARA TI MI AMOR 💖</title>

  <!-- Fuentes decoradas -->
  <link href="https://fonts.googleapis.com/css2?family=Fredoka+One&family=Patrick+Hand&family=Nerko+One&family=Covered+By+Your+Grace&display=swap" rel="stylesheet">
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      /* FONDO ORIGINAL - SIN NINGUNA CAPA OSCURA */
      background: url('https://img.freepik.com/foto-gratis/nubes-estilo-fantasia_23-2151057613.jpg') no-repeat center center fixed;
      background-size: cover;
      font-family: 'Patrick Hand', cursive;
      text-align: center;
      overflow: hidden;
      position: relative;
      color: #fff;
      cursor: pointer;
    }

    /* Menú de tres rayitas (☰) animado */
    .menu-btn {
      position: fixed;
      top: 20px;
      left: 20px;
      width: 55px;
      height: 55px;
      background: linear-gradient(45deg, #ff9a9e, #fad0c4);
      border-radius: 50%;
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 1000;
      cursor: pointer;
      box-shadow: 0 6px 20px rgba(0,0,0,0.4);
      transition: all 0.4s ease;
      animation: pulse-btn 2s infinite alternate;
    }

    .menu-btn::before {
      content: '☰';
      font-size: 26px;
      color: #fff;
      text-shadow: 0 2px 5px rgba(0,0,0,0.3);
    }

    .menu-btn:hover {
      transform: scale(1.15) rotate(10deg);
      box-shadow: 0 8px 25px rgba(0,0,0,0.5);
    }

    @keyframes pulse-btn {
      0% { box-shadow: 0 6px 20px rgba(255, 154, 158, 0.6); }
      100% { box-shadow: 0 6px 25px rgba(255, 154, 158, 0.9); }
    }

    /* Menú desplegable animado */
    .menu {
      position: fixed;
      top: 0;
      left: -320px;
      width: 300px;
      height: 100vh;
      background: rgba(30, 30, 40, 0.95);
      backdrop-filter: blur(12px);
      border-radius: 0 20px 20px 0;
      padding: 70px 25px 40px;
      z-index: 999;
      transition: left 0.6s cubic-bezier(0.68, -0.55, 0.265, 1.55);
      box-shadow: 8px 0 30px rgba(0,0,0,0.6);
      color: #fff;
      overflow-y: auto;
      border-left: 2px solid #ff6b9c;
    }

    .menu.open {
      left: 0;
    }

    .menu h3 {
      font-family: 'Fredoka One', cursive;
      color: #ffeb3b;
      margin-bottom: 20px;
      text-align: center;
      font-size: 1.8em;
      text-shadow: 0 0 10px rgba(255, 235, 59, 0.6);
    }

    .menu p {
      font-family: 'Patrick Hand', cursive;
      font-size: 1.2em;
      line-height: 1.7;
      margin-bottom: 15px;
      color: #ffe0b2;
    }

    .menu a {
      display: block;
      margin: 20px 0;
      padding: 14px 22px;
      background: linear-gradient(45deg, #25D366, #128C7E);
      color: white;
      text-decoration: none;
      border-radius: 18px;
      font-weight: bold;
      font-family: 'Fredoka One', sans-serif;
      text-align: center;
      transition: all 0.3s ease;
      box-shadow: 0 5px 15px rgba(37, 211, 102, 0.4);
    }

    .menu a:hover {
      background: linear-gradient(45deg, #128C7E, #075E54);
      transform: scale(1.08);
      box-shadow: 0 7px 20px rgba(0,0,0,0.5);
    }

    .close-btn {
      position: absolute;
      top: 25px;
      right: 25px;
      font-size: 32px;
      color: #fff;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    .close-btn:hover {
      transform: rotate(90deg) scale(1.1);
      color: #ff6b9c;
    }

    /* Overlay con mensaje - DIFUMINADO PERO SIN TAPAR FONDO */
    .overlay {
      position: absolute;
      top: 15%;
      left: 50%;
      transform: translateX(-50%);
      width: 85%;
      max-width: 650px;
      padding: 35px 45px;
      background: rgba(255, 255, 255, 0.15); /* Transparencia suave */
      backdrop-filter: blur(10px); /* Efecto de vidrio */
      border-radius: 26px;
      box-shadow: 0 12px 40px rgba(0, 0, 0, 0.3);
      border: 2px solid rgba(255, 255, 255, 0.3);
      z-index: 10;
      pointer-events: none;
      text-align: center;
    }

    .overlay h1 {
      font-family: 'Nerko One', cursive;
      font-size: 4.2em;
      color: #ff176b;
      text-shadow: 
        0 2px 6px rgba(0,0,0,0.4),
        0 0 15px rgba(255, 23, 107, 0.6);
      margin-bottom: 22px;
      letter-spacing: 2px;
      font-weight: 600;
    }

    .overlay p {
      font-family: 'Covered By Your Grace', cursive;
      font-size: 1.7em;
      color: #ff3399;
      text-shadow: 0 1px 5px rgba(0,0,0,0.5);
      line-height: 1.4;
      max-width: 600px;
      margin: 0 auto;
      font-weight: 500;
    }

    /* Contenedor del GIF - CENTRADO */
    .gif-container {
      margin: 30px auto 0;
      border-radius: 18px;
      overflow: hidden;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.5);
      border: 3px solid #000;
      background: #000;
      max-width: 500px;
      width: 100%;
    }

    .gif-container img {
      width: 100%;
      height: auto;
      display: block;
      border-radius: 15px;
    }

    /* Créditos fijos abajo - MÁS PEQUEÑOS Y ELEGANTES */
    .credits-footer {
      position: fixed;
      bottom: 15px;
      left: 50%;
      transform: translateX(-50%);
      font-family: 'Fredoka One', cursive;
      font-size: 1.4em;
      color: #ffeb3b;
      text-shadow: 
        0 0 6px #ff9800,
        0 0 12px #ff5722;
      animation: shine 1.5s infinite alternate;
      z-index: 1000;
      background: rgba(0, 0, 0, 0.5);
      padding: 8px 16px;
      border-radius: 12px;
      border: 1px solid #ffeb3b;
      box-shadow: 0 0 15px rgba(255, 235, 59, 0.3);
    }

    @keyframes shine {
      from { 
        transform: translateX(-50%) scale(1); 
        text-shadow: 0 0 6px #ff9800, 0 0 12px #ff5722;
      }
      to { 
        transform: translateX(-50%) scale(1.06); 
        text-shadow: 0 0 10px #ff9800, 0 0 18px #ff5722;
      }
    }

    /* Abejitas volando */
    .bee {
      position: absolute;
      font-size: 2em;
      pointer-events: none;
      z-index: 5;
      animation: fly linear infinite;
      opacity: 0.9;
    }

    @keyframes fly {
      0% { transform: translateX(-100px) translateY(0); }
      100% { transform: translateX(calc(100vw + 100px)) translateY(50px); }
    }

    /* Lluvia de palabras mágicas */
    .magic-word {
      position: absolute;
      font-family: 'Nerko One', cursive;
      font-size: 1.8em;
      color: #ff2994;
      opacity: 0;
      pointer-events: none;
      text-shadow: 0 0 8px rgba(255, 41, 148, 0.8);
      animation: fallWord 8s linear forwards;
    }

    @keyframes fallWord {
      0% {
        transform: translateY(-10vh) rotate(0deg);
        opacity: 0;
      }
      10% { opacity: 1; }
      90% { opacity: 1; }
      100% {
        transform: translateY(110vh) rotate(360deg);
        opacity: 0;
      }
    }

    /* Explosión de emojis (sin cambios) */
    .emoji-burst {
      position: absolute;
      pointer-events: none;
      z-index: 100;
    }

    .emoji-particle {
      position: absolute;
      font-size: 1.8em;
      user-select: none;
      opacity: 0;
      transform: translate(-50%, -50%) scale(0);
    }
  </style>
</head>
<body>

  <!-- Menú de 3 rayitas -->
  <div class="menu-btn" id="menuBtn"></div>

  <!-- Menú desplegable -->
  <div class="menu" id="menu">
    <span class="close-btn" id="closeBtn">×</span>
    <h3>✨ Menú de Magia ✨</h3>
    <p><strong>Creador:</strong> AnthZz Berrocal BerMatMods</p>
    <p>Una experiencia mágica hecha con arte, pasión y amor por la creación digital.</p>
    
    <h3>🛠️ Personalizar</h3>
    <p>¿Quieres que esta página sea para ti, tu pareja o un evento especial?</p>
    <a href="https://wa.me/51930569195" target="_blank">
      <i class="fab fa-whatsapp"></i> Contactar por WhatsApp
    </a>
  </div>

  <!-- Overlay con mensaje -->
  <div class="overlay">
    <h1>PARA TI MI AMOR</h1>
    <p id="typed-text"></p>

    <!-- GIF animado - CENTRADO -->
    <div class="gif-container">
      <img src="https://media0.giphy.com/media/v1.Y2lkPTZjMDliOTUyZ3UxbzZrcmt4MG9xbWxpM201MGtoNXUxNmhhaHVzOGh0ZGRwdG01MCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/DorxfW5xBGSG8bVxRa/giphy.gif" alt="GIF de amor flotante">
    </div>
  </div>

  <!-- Abejitas -->
  <div id="bees"></div>

  <!-- Lluvia de palabras -->
  <div id="word-rain"></div>

  <!-- Créditos fijos abajo -->
  <div class="credits-footer">
    <i class="fas fa-crown"></i> by AnthZz Berrocal BerMatMods <i class="fas fa-heart"></i> <i class="fas fa-star"></i>
  </div>

  <script>
    // Menú
    const menuBtn = document.getElementById('menuBtn');
    const menu = document.getElementById('menu');
    const closeBtn = document.getElementById('closeBtn');

    menuBtn.addEventListener('click', () => {
      menu.classList.add('open');
    });

    closeBtn.addEventListener('click', () => {
      menu.classList.remove('open');
    });

    // Efecto de escritura automática
    const fullText = "En cada latido del universo,\nresuena tu nombre.\nEres el sueño que nunca quise despertar,\nla chispa que encendió mi alma.\nEste amor no tiene tiempo,\nporque ya existía\nantes del primer instante.";
    const typedText = document.getElementById('typed-text');
    let i = 0;

    function typeWriter() {
      if (i < fullText.length) {
        typedText.innerHTML += fullText.charAt(i) === '\n' ? '<br>' : fullText.charAt(i);
        i++;
        setTimeout(typeWriter, 50);
      }
    }

    setTimeout(typeWriter, 1500);

    // Abejitas
    function createBees() {
      const container = document.getElementById('bees');
      for (let i = 0; i < 10; i++) {
        const bee = document.createElement('div');
        bee.classList.add('bee');
        bee.innerHTML = '🐝';
        bee.style.top = Math.random() * 80 + 10 + 'vh';
        bee.style.left = -100 + 'px';
        bee.style.animationDuration = (Math.random() * 15 + 15) + 's';
        bee.style.animationDelay = (Math.random() * 10) + 's';
        container.appendChild(bee);
      }
    }

    // Lluvia mágica
    function createMagicWord() {
      const rain = document.getElementById('word-rain');
      const word = document.createElement('div');
      word.classList.add('magic-word');
      word.textContent = ["Amor", "Paz", "Sueño", "Magia", "Luz", "Corazón", "Fe", "Esperanza", "Alegría", "Felicidad", "Brillo", "Encanto", "✨", "💖", "💫"][Math.floor(Math.random() * 15)];
      word.style.left = Math.random() * 100 + 'vw';
      word.style.animationDuration = (Math.random() * 6 + 6) + 's';
      rain.appendChild(word);

      setTimeout(() => word.remove(), 8000);
    }

    // Explosión de emojis (sin cambios)
    document.body.addEventListener('click', function(e) {
      const burst = document.createElement('div');
      burst.classList.add('emoji-burst');
      burst.style.left = e.clientX + 'px';
      burst.style.top = e.clientY + 'px';
      document.body.appendChild(burst);

      const count = 25;
      for (let i = 0; i < count; i++) {
        const angle = (i / count) * 2 * Math.PI;
        const distance = 0;
        const x = Math.cos(angle) * distance;
        const y = Math.sin(angle) * distance;

        const emoji = document.createElement('div');
        emoji.classList.add('emoji-particle');
        emoji.textContent = ['💖', '💗', '💓', '💞', '💕', '💘', '💝', '💟', '✨', '🌟', '💫', '🌸', '🌈', '🦄', '🦋', '🫶', '😍', '🥰', '😊', '🎉'][Math.floor(Math.random() * 20)];
        emoji.style.transform = `translate(${x}px, ${y}px)`;
        emoji.style.left = '0';
        emoji.style.top = '0';
        burst.appendChild(emoji);

        setTimeout(() => {
          emoji.style.transition = 'all 1.2s cubic-bezier(0.2, 0.8, 0.3, 1.5)';
          const finalDist = 80 + Math.random() * 100;
          const finalX = Math.cos(angle) * finalDist;
          const finalY = Math.sin(angle) * finalDist;
          emoji.style.transform = `translate(${finalX}px, ${finalY}px) rotate(${Math.random() * 360}deg)`;
          emoji.style.opacity = 1;
        }, 10);
      }

      setTimeout(() => {
        burst.remove();
      }, 1300);
    });

    // Iniciar efectos
    createBees();
    setInterval(createMagicWord, 700);
  </script>

</body>
</html>
