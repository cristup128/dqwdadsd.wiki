<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Colecciones128</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" />
  <link rel="stylesheet" href="styles/estilos.css" />

</head>
<header>
<body>
<div class="fixed top-0 left-0 w-full h-5 bg-black text-white flex items-center justify-center text-sm font-semibold z-[9999] font-vintage">
  Colecciones128
</div>
<header class="fixed top-5 w-full h-20 bg-white border-b border-gray-200 shadow z-50">
  <div class="max-w-screen-xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-20">
<nav class="flex items-center gap-6">
  <!-- Selector de idioma con margen a la derecha -->
  <div class="relative border border-black rounded bg-black text-white flex items-center h-10 w-32 cursor-pointer overflow-hidden mr-20">
    <span class="flex items-center justify-center px-3">
      <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <circle cx="12" cy="12" r="10" />
        <line x1="2" y1="12" x2="22" y2="12" />
        <path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z" />
      </svg>
    </span>
    <select id="idioma" class="appearance-none bg-black text-white px-2 py-1 pr-6 cursor-pointer w-full border-none focus:outline-none">
      <option value="es">ES</option>
      <option value="en">EN</option>
    </select>
  </div>
<a href="index.html" class="menu-link mr-20">Inicio</a>
<a href="Colecciones.html" class="menu-link">Colecciones</a>
</nav>
<div class="absolute left-1/2 top-1 transform translate-y-1/10 z-50" style="transform: translateX(-55%) translateY(10%);">
  <img src="imagenes/logo.png" alt="Logo" class="h-24" />
</div>
<nav class="flex items-center gap-6">
  <a href="acerca.html" class="menu-link hover:underline underline-offset-4 ml-20">Acerca de</a>
  <a href="contacto.html" class="menu-link hover:underline underline-offset-4 ml-20">Contacto</a>
<form action="buscar.html" method="GET" class="flex items-center border border-black rounded overflow-hidden h-10 w-32 bg-black text-white ml-20">
  <button type="submit" class="flex items-center justify-center px-3 text-white">
    <!-- ícono lupa -->
    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <circle cx="11" cy="11" r="8" />
      <line x1="21" y1="21" x2="16.65" y2="16.65" />
    </svg>
  </button>
  <input type="text" name="q" placeholder="Buscar..." class="px-2 py-1 text-white text-sm bg-black focus:outline-none w-full border-none" />
</form>
    </nav>
  </div>
</header>
  <div class="floating-buttons">
    <button onclick="scrollToTop()" class="floating-button bg-black">
      <i class="fas fa-arrow-up"></i>
    </button>
  </div>





    <!-- Hero Section -->
<section class="hero-section relative h-[600px] overflow-hidden">
  <!-- Video de fondo -->
  <video autoplay muted loop playsinline class="absolute top-0 left-0 w-full h-full object-cover z-0">
    <source src="videos/inicio.mp4" type="video/mp4" />
    Tu navegador no soporta la reproducción de video.
  </video>

  <!-- Capa oscura con gradiente -->
  <div class="absolute top-0 left-0 w-full h-full z-10 bg-gradient-to-r from-black/70 via-black/50 to-black/20"></div>

  <!-- Contenido encima del video -->
  <div class="hero-content relative z-20 flex flex-col items-center justify-center text-center text-white h-full px-4">
    <h1 class="text-4xl md:text-5xl font-bold mb-4">Descubre proyectos e investigaciones fascinantes.</h1>
    <p class="text-lg md:text-xl mb-6">Conoce culturas, tradiciones e historia a través de esta experiencia única.</p>
<a href="colecciones.html" class="btn px-6 py-3 bg-yellow-500 hover:bg-yellow-600 text-black font-semibold rounded-full">
  Explorar ahora
</a>
  </div>
  <div class="promo-badge">Colecciones128</div>
  </div>
</section>


  <!-- Proyectos -->
<section class="max-w-7xl mx-auto px-8 py-16">
  <h2 class="text-3xl font-light mb-12">Proyectos Destacados</h2>
     
<div class="cards-container">
    <a href="paises.html" class="collection-card">
      <img src="imagenes/Boton de Paises.png" alt="Paises">
      <strong>Paises</strong>
    <p class="card-description">Explora historia, cultura, geografía y más...</p>
  </a>

    <a href="personajes.html" class="collection-card">
      <img src="imagenes/Boton de Personajes.png" alt="Personajes">
      <strong>Personajes</strong>
      <p class="card-description">Conoce figuras históricas y su legado.</p>
    </a>
  </div>

</section>


<script src="scripts/main.js"></script>
</body>
</html>
