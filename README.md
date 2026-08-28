# Craft-service-
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Craft Service | Serviços Técnicos em Angola</title>

  <meta name="description" content="Craft Service - Electricidade residencial, antenas parabólicas, manutenção e reparação, pintura, espelhos e quadros. Atendimento em Panguila e arredores.">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: #f5f5f5;
      color: #222;
      line-height: 1.6;
    }

    header {
      background: #071a3d;
      color: white;
      padding: 15px 6%;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 2px 10px rgba(0,0,0,0.2);
    }

    .navbar {
      max-width: 1200px;
      margin: auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-size: 25px;
      font-weight: bold;
      color: white;
    }

    .logo span {
      color: #e31b23;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 20px;
      font-weight: bold;
    }

    nav a:hover {
      color: #e31b23;
    }

    .hero {
      min-height: 90vh;
      background:
        linear-gradient(rgba(7,26,61,0.85), rgba(7,26,61,0.85)),
        url("https://images.unsplash.com/photo-1621905252507-b35492cc74b4?auto=format&fit=crop&w=1600&q=80")
        center/cover no-repeat;

      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      color: white;
      padding: 40px 20px;
    }

    .hero-content {
      max-width: 850px;
    }

    .hero h1 {
      font-size: 48px;
      margin-bottom: 15px;
    }

    .hero h1 span {
      color: #e31b23;
    }

    .hero p {
      font-size: 20px;
      margin-bottom: 30px;
    }

    .btn {
      display: inline-block;
      background: #e31b23;
      color: white;
      padding: 14px 25px;
      border-radius: 7px;
      text-decoration: none;
      font-weight: bold;
      margin: 5px;
      transition: 0.3s;
    }

    .btn:hover {
      background: #b91219;
      transform: translateY(-2px);
    }

    .btn-whatsapp {
      background: #25d366;
    }

    .btn-whatsapp:hover {
      background: #1da851;
    }

    section {
      padding: 70px 6%;
    }

    .container {
      max-width: 1200px;
      margin: auto;
    }

    .section-title {
      text-align: center;
      margin-bottom: 40px;
    }

    .section-title h2 {
      color: #071a3d;
      font-size: 34px;
      margin-bottom: 10px;
    }

    .section-title p {
      color: #666;
    }

    .about {
      background: white;
    }

    .about-content {
      max-width: 850px;
      margin: auto;
      text-align: center;
      font-size: 18px;
    }

    .services {
      background: #f5f5f5;
    }

    .services-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 25px;
    }

    .service-card {
      background: white;
      padding: 30px 20px;
      text-align: center;
      border-radius: 12px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.08);
      transition: 0.3s;
      border-top: 4px solid #e31b23;
    }

    .service-card:hover {
      transform: translateY(-7px);
    }

    .service-icon {
      font-size: 45px;
      margin-bottom: 15px;
    }

    .service-card h3 {
      color: #071a3d;
      margin-bottom: 10px;
    }

    .gallery {
      background: white;
    }

    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .gallery-item {
      height: 230px;
      overflow: hidden;
      border-radius: 10px;
      background: #ddd;
    }

    .gallery-item img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: 0.4s;
    }

    .gallery-item img:hover {
      transform: scale(1.08);
    }

    .contact {
      background: #071a3d;
      color: white;
      text-align: center;
    }

    .contact .section-title h2 {
      color: white;
    }

    .contact-info {
      max-width: 700px;
      margin: auto;
      font-size: 18px;
    }

    .contact-info p {
      margin: 10px 0;
    }

    .social {
      margin-top: 25px;
    }

    .social a {
      display: inline-block;
      color: white;
      text-decoration: none;
      margin: 7px;
      padding: 10px 15px;
      border: 1px solid white;
      border-radius: 6px;
    }

    .social a:hover {
      background: white;
      color: #071a3d;
    }

    footer {
      background: #040f25;
      color: white;
      text-align: center;
      padding: 25px 15px;
    }

    .whatsapp-float {
      position: fixed;
      right: 20px;
      bottom: 20px;
      width: 60px;
      height: 60px;
      background: #25d366;
      color: white;
      border-radius: 50%;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 30px;
      text-decoration: none;
      box-shadow: 0 4px 15px rgba(0,0,0,0.3);
      z-index: 2000;
    }

    @media (max-width: 850px) {
      .navbar {
        flex-direction: column;
        gap: 10px;
      }

      nav a {
        margin: 0 6px;
        font-size: 14px;
      }

      .hero h1 {
        font-size: 36px;
      }

      .hero p {
        font-size: 17px;
      }

      .services-grid,
      .gallery-grid {
        grid-template-columns: 1fr;
      }

      section {
        padding: 50px 5%;
      }
    }

    @media (max-width: 450px) {
      .logo {
        font-size: 21px;
      }

      nav a {
        font-size: 12px;
      }

      .hero h1 {
        font-size: 30px;
      }

      .btn {
        display: block;
        margin: 10px auto;
        max-width: 280px;
      }
    }
  </style>
</head>

<body>

<header>
  <div class="navbar">
    <div class="logo">CRAFT <span>SERVICE</span></div>

    <nav>
      <a href="#inicio">Início</a>
      <a href="#servicos">Serviços</a>
      <a href="#galeria">Galeria</a>
      <a href="#contacto">Contacto</a>
    </nav>
  </div>
</header>

<section class="hero" id="inicio">
  <div class="hero-content">

    <h1>CRAFT <span>SERVICE</span></h1>

    <p>
      Soluções profissionais para a sua casa,
      comércio e instalações elétricas.
    </p>

    <a class="btn btn-whatsapp"
       href="https://wa.me/244927700660"
       target="_blank">
      Falar pelo WhatsApp
    </a>

    <a class="btn" href="#servicos">
      Ver nossos serviços
    </a>

  </div>
</section>

<section class="about">
  <div class="container">

    <div class="section-title">
      <h2>Sobre a Craft Service</h2>
      <p>Profissionalismo, qualidade e confiança.</p>
    </div>

    <div class="about-content">
      <p>
        A <strong>Craft Service</strong> é uma empresa dedicada à prestação
        de serviços técnicos e manutenção, oferecendo soluções práticas,
        seguras e profissionais para residências, empresas e estabelecimentos.
      </p>

      <br>

      <p>
        Trabalhamos com responsabilidade e atenção aos detalhes,
        procurando sempre entregar um serviço de qualidade aos nossos clientes.
      </p>
    </div>

  </div>
</section>

<section class="services" id="servicos">

  <div class="container">

    <div class="section-title">
      <h2>Nossos Serviços</h2>
      <p>Conheça alguns dos serviços realizados pela Craft Service.</p>
    </div>

    <div class="services-grid">

      <div class="service-card">
        <div class="service-icon">⚡</div>
        <h3>Electricidade Residencial</h3>
        <p>
          Instalação, manutenção e reparação de instalações elétricas
          residenciais.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">📡</div>
        <h3>Antenas Parabólicas</h3>
        <p>
          Montagem, instalação, orientação e manutenção de antenas
          parabólicas.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">🔧</div>
        <h3>Manutenção e Reparação</h3>
        <p>
          Diagnóstico e reparação de equipamentos e pequenos aparelhos
          elétricos.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">🎨</div>
        <h3>Pintura</h3>
        <p>
          Serviços de pintura para melhorar e renovar os ambientes
          residenciais e comerciais.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">🪞</div>
        <h3>Montagem de Espelhos</h3>
        <p>
          Montagem e instalação de espelhos com acabamento profissional.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">🖼️</div>
        <h3>Quadros na Parede</h3>
        <p>
          Instalação e organização de quadros decorativos e outros
          elementos na parede.
        </p>
      </div>

    </div>

  </div>

</section>

<section class="gallery" id="galeria">

  <div class="container">

    <div class="section-title">
      <h2>Galeria de Trabalhos</h2>
      <p>Veja alguns exemplos de trabalhos e serviços.</p>
    </div>

    <div class="gallery-grid">

      <div class="gallery-item">
        <img
          src="https://images.unsplash.com/photo-1621905251189-08b45d6a269e?auto=format&fit=crop&w=800&q=80"
          alt="Serviço de electricidade">
      </div>

      <div class="gallery-item">
        <img
          src="https://images.unsplash.com/photo-1558008258-3256797b43f3?auto=format&fit=crop&w=800&q=80"
          alt="Instalação técnica">
      </div>

      <div class="gallery-item">
        <img
          src="https://images.unsplash.com/photo-1562259949-e8e7689d7828?auto=format&fit=crop&w=800&q=80"
          alt="Serviço de pintura">
      </div>

    </div>

  </div>

</section>

<section class="contact" id="contacto">

  <div class="container">

    <div class="section-title">
      <h2>Entre em Contacto</h2>
      <p>Solicite o seu orçamento.</p>
    </div>

    <div class="contact-info">

      <p>📱 <strong>WhatsApp / Telefone:</strong> 927 700 660</p>

      <p>📍 <strong>Localização:</strong> Panguila, Angola</p>

      <p>
        Estamos disponíveis para atender pedidos de orçamento,
        manutenção e instalação.
      </p>

      <br>

      <a class="btn btn-whatsapp"
         href="https://wa.me/244927700660"
         target="_blank">
        Solicitar orçamento pelo WhatsApp
      </a>

      <div class="social">

        <a href="https://www.youtube.com/@FernandoBungo-g5b"
           target="_blank">
          YouTube
        </a>

        <a href="https://www.tiktok.com/@fernandob846"
           target="_blank">
          TikTok
        </a>

      </div>

    </div>

  </div>

</section>

<footer>

  <p>
    © 2026 Craft Service. Todos os direitos reservados.
  </p>

  <p>
    Serviços técnicos com qualidade e confiança.
  </p>

</footer>

<a
  class="whatsapp-float"
  href="https://wa.me/244927700660"
  target="_blank"
  aria-label="Falar com a Craft Service pelo WhatsApp">
  ☎
</a>

</body>
</html>
