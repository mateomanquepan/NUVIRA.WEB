<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Nuvira · Páginas web para negocios</title>
<meta name="claude:search" content="Landing page de Nuvira, un estudio que crea páginas web para emprendedores y comerciantes. Muestra beneficios, el proceso de trabajo en cuatro pasos, planes con precios, testimonios y un formulario de contacto. Colores cálidos (naranja, mostaza, durazno) con modo claro y oscuro.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700;12..96,800&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
<style>
/* ===== 1. Colores y medidas (edita aquí para cambiar toda la paleta) ===== */
:root{
  --bg:#FFF1E0; --surface:#FFFAF2; --ink:#2E1B17; --muted:#6B4E44; --line:#F0D6BB;
  --accent:#D4451C; --on-accent:#fff; --sun:#F7B32B; --peach:#FFD9B8;
  --head:"Bricolage Grotesque","DM Sans",system-ui,sans-serif;
  --body:"DM Sans",system-ui,-apple-system,"Segoe UI",sans-serif;
  --r:18px; --max:1120px; color-scheme:light;
}
/* Modo oscuro automático (también cálido) */
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#1F1311; --surface:#2B1B17; --ink:#FBEBDD; --muted:#C9A99A; --line:#4A3029;
    --accent:#FF7A4D; --on-accent:#2A140D; --peach:#3A231C; color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#1F1311; --surface:#2B1B17; --ink:#FBEBDD; --muted:#C9A99A; --line:#4A3029;
  --accent:#FF7A4D; --on-accent:#2A140D; --peach:#3A231C; color-scheme:dark;
}

/* ===== 2. Base ===== */
*{box-sizing:border-box;margin:0}
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-behavior:smooth;scroll-padding-top:80px}
body{background:var(--bg);color:var(--ink);font:400 1.05rem/1.65 var(--body);-webkit-font-smoothing:antialiased}
h1,h2,h3{font-family:var(--head);line-height:1.08;letter-spacing:-.02em}
h1{font-size:clamp(2.5rem,7vw,4.6rem);font-weight:800}
h2{font-size:clamp(1.9rem,4.5vw,3rem);font-weight:700;margin-bottom:.6rem}
h3{font-size:1.25rem;font-weight:700;margin-bottom:.4rem}
p{max-width:62ch}
a{color:inherit}
:focus-visible{outline:3px solid var(--accent);outline-offset:3px;border-radius:6px}
.wrap{max-width:var(--max);margin:0 auto;padding:0 1.25rem}
section{padding:5rem 0}
.lead{color:var(--muted);margin-bottom:2.5rem}

/* Botones */
.btn{display:inline-block;background:var(--accent);color:var(--on-accent);font:700 1rem var(--body);
  padding:.95rem 1.6rem;border-radius:999px;border:0;text-decoration:none;cursor:pointer;
  transition:transform .2s,box-shadow .2s}
.btn:hover{transform:translateY(-2px);box-shadow:0 10px 24px -10px var(--accent)}
.btn.ghost{background:transparent;color:var(--ink);border:2px solid var(--ink)}

/* ===== 3. Navegación ===== */
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:color-mix(in srgb,var(--bg) 88%,transparent);
  backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:30;background:var(--bg)}
nav{display:flex;align-items:center;justify-content:space-between;height:64px}
.logo{font:800 1.5rem var(--head);text-decoration:none;display:flex;align-items:center;gap:.5rem}
.logo i{width:22px;height:22px;border-radius:50% 50% 50% 4px;background:linear-gradient(135deg,var(--sun),var(--accent))}
nav ul{display:flex;gap:1.6rem;list-style:none;padding:0;font-weight:500}
nav ul a{text-decoration:none;color:var(--muted)}
nav ul a:hover{color:var(--ink)}
@media(max-width:760px){nav ul{display:none}}

/* ===== 4. Hero ===== */
.hero{padding:4rem 0 5rem}
.hero .wrap{display:grid;gap:3rem;grid-template-columns:1.1fr .9fr;align-items:center}
.hero p{font-size:1.2rem;color:var(--muted);margin:1.2rem 0 2rem}
.hero .cta{display:flex;flex-wrap:wrap;gap:.8rem}
@media(max-width:860px){.hero .wrap{grid-template-columns:1fr}}

/* Ventana de navegador (lo memorable del hero): se "arma" al cargar */
.browser{background:var(--surface);border:2px solid var(--ink);border-radius:var(--r);overflow:hidden;
  box-shadow:10px 10px 0 var(--sun);transform:rotate(1.5deg)}
.bar{display:flex;gap:6px;padding:.7rem .9rem;border-bottom:2px solid var(--ink);align-items:center}
.bar b{width:10px;height:10px;border-radius:50%;background:var(--accent)}
.bar b:nth-child(2){background:var(--sun)} .bar b:nth-child(3){background:var(--peach);border:1px solid var(--ink)}
.bar span{margin-left:.6rem;font-size:.8rem;color:var(--muted)}
.screen{padding:1.2rem;display:grid;gap:.7rem}
.screen div{border-radius:8px;background:var(--peach);height:14px;transform-origin:left;animation:build .8s cubic-bezier(.2,.8,.2,1) both}
.screen .big{height:90px;background:linear-gradient(120deg,var(--sun),var(--accent));animation-delay:.2s}
.screen .w60{width:60%;animation-delay:.5s} .screen .w85{width:85%;animation-delay:.65s}
.screen .row{display:grid;grid-template-columns:repeat(3,1fr);gap:.6rem;height:54px;background:none;animation-delay:.8s}
.screen .row i{background:var(--peach);border-radius:8px}
.screen .pill{width:110px;height:32px;border-radius:999px;background:var(--accent);animation-delay:1s}
@keyframes build{from{transform:scaleX(0);opacity:0}to{transform:none;opacity:1}}

/* ===== 5. Beneficios ===== */
.grid3{display:grid;gap:1.4rem;grid-template-columns:repeat(3,1fr)}
@media(max-width:860px){.grid3{grid-template-columns:1fr}}
.benefit{padding:1.6rem;border-radius:var(--r);background:var(--surface);border:1px solid var(--line)}
.benefit svg{width:46px;height:46px;padding:11px;border-radius:14px;background:var(--peach);color:var(--accent);margin-bottom:1rem;
  fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.benefit p{color:var(--muted)}

/* ===== 6. Forma de trabajo (secuencia real: aquí sí van números) ===== */
.process{background:var(--peach)}
.steps{display:grid;gap:1.2rem;grid-template-columns:repeat(4,1fr);counter-reset:s;list-style:none;padding:0}
@media(max-width:900px){.steps{grid-template-columns:1fr 1fr}}
@media(max-width:560px){.steps{grid-template-columns:1fr}}
.steps li{counter-increment:s;padding-top:1rem;border-top:3px solid var(--ink)}
.steps li::before{content:counter(s);font:800 2.4rem var(--head);color:var(--accent)}
.steps p{color:var(--muted);font-size:.98rem}

/* ===== 7. Precios ===== */
.plans{align-items:stretch}
.plan{display:flex;flex-direction:column;padding:1.8rem;border-radius:var(--r);background:var(--surface);border:1px solid var(--line)}
.plan.top{border:2px solid var(--accent);position:relative}
.plan.top::after{content:"La más elegida";position:absolute;top:-14px;right:18px;background:var(--accent);color:var(--on-accent);
  font:700 .8rem var(--body);padding:.25rem .8rem;border-radius:999px}
.price{font:800 2.6rem var(--head);margin:.6rem 0}
.price small{font:500 .95rem var(--body);color:var(--muted)}
.plan ul{list-style:none;padding:0;margin:1rem 0 1.6rem;display:grid;gap:.5rem;color:var(--muted);flex:1}
.plan li::before{content:"✓";color:var(--accent);font-weight:700;margin-right:.55rem}
.note{margin-top:1.4rem;color:var(--muted);font-size:.95rem}

/* ===== 8. Sobre nosotros ===== */
.about .wrap{display:grid;gap:3rem;grid-template-columns:1fr 1fr;align-items:center}
@media(max-width:860px){.about .wrap{grid-template-columns:1fr}}
.about p+p{margin-top:1rem}
.values{display:grid;gap:1rem}
.values div{padding:1.2rem 1.4rem;border-left:5px solid var(--sun);background:var(--surface);border-radius:0 var(--r) var(--r) 0}
.values p{color:var(--muted);font-size:.98rem}

/* ===== 9. Testimonios ===== */
.quote{padding:1.6rem;border-radius:var(--r);background:var(--surface);border:1px solid var(--line);display:flex;flex-direction:column;gap:1.2rem}
.quote blockquote{font-size:1.05rem}
.who{display:flex;align-items:center;gap:.8rem;margin-top:auto}
.who i{width:44px;height:44px;border-radius:50%;display:grid;place-items:center;font:700 1.1rem var(--head);font-style:normal;
  background:var(--sun);color:#2E1B17}
.who span{font-size:.9rem;color:var(--muted);line-height:1.3}
.who b{display:block;color:var(--ink)}

/* ===== 10. Contacto ===== */
.contact{background:var(--peach)}
.contact .wrap{display:grid;gap:3rem;grid-template-columns:.9fr 1.1fr}
@media(max-width:860px){.contact .wrap{grid-template-columns:1fr}}
form{display:grid;gap:1rem;background:var(--surface);padding:1.8rem;border-radius:var(--r);border:1px solid var(--line)}
label{display:grid;gap:.35rem;font-weight:500;font-size:.95rem}
input,select,textarea{font:inherit;color:var(--ink);background:var(--bg);border:2px solid var(--line);border-radius:12px;padding:.8rem 1rem;width:100%}
input:focus,select:focus,textarea:focus{outline:none;border-color:var(--accent)}
textarea{min-height:110px;resize:vertical}
.err{color:var(--accent);font-size:.85rem;min-height:1em}
#ok{display:none;padding:1rem;border-radius:12px;background:var(--peach);font-weight:500}

/* ===== Vista de pedido (se abre al elegir un plan) ===== */
[hidden]{display:none!important}
.back{display:inline-block;margin-bottom:1.5rem;font-weight:700;color:var(--accent);text-decoration:none}
.order{display:grid;gap:3rem;grid-template-columns:1fr 1fr;align-items:start}
@media(max-width:860px){.order{grid-template-columns:1fr}}
.olist{list-style:none;padding:0;display:grid;gap:.5rem;color:var(--muted)}
.olist li::before{content:"✓";color:var(--accent);font-weight:700;margin-right:.55rem}

/* ===== 11. Footer ===== */
footer{padding:3rem 0 2.5rem;border-top:1px solid var(--line)}
footer .wrap{display:flex;flex-wrap:wrap;gap:1.5rem;justify-content:space-between;align-items:center}
footer small{color:var(--muted)}
.social{display:flex;gap:.7rem}
.social a{width:44px;height:44px;border-radius:50%;display:grid;place-items:center;background:var(--surface);border:1px solid var(--line);transition:background .2s,color .2s}
.social a:hover{background:var(--accent);color:var(--on-accent)}
.social svg{width:20px;height:20px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}

/* ===== 12. Animación al hacer scroll (suave y discreta) ===== */
.reveal{opacity:0;transform:translateY(18px);transition:opacity .7s ease,transform .7s ease}
.reveal.in{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){
  .reveal{opacity:1;transform:none;transition:none}
  .screen div{animation:none} html{scroll-behavior:auto}
}
</style>
</head>
<body>

<!-- ===== NAVEGACIÓN ===== -->
<header>
  <nav class="wrap" aria-label="Principal">
    <a class="logo" href="#inicio"><i></i>Nuvira</a>
    <ul>
      <li><a href="#proceso">Cómo trabajo</a></li>
      <li><a href="#precios">Precios</a></li>
      <li><a href="#nosotros">Nosotros</a></li>
      <li><a href="#testimonios">Clientes</a></li>
    </ul>
    <a class="btn" href="#contacto" style="padding:.6rem 1.2rem">Pedir presupuesto</a>
  </nav>
</header>

<main id="home">
<!-- ===== 1. HERO ===== -->
<section class="hero" id="inicio">
  <div class="wrap">
    <div>
      <h1>Tu negocio merece una web que venda por ti</h1>
      <p>Diseñamos páginas web claras, rápidas y a tu medida para emprendedores y comerciantes. Con precio cerrado y sin tecnicismos.</p>
      <div class="cta">
        <a class="btn" href="#contacto">Quiero mi página web</a>
        <a class="btn ghost" href="#precios">Ver precios</a>
      </div>
    </div>
    <!-- Maqueta decorativa de una web armándose -->
    <div class="browser" aria-hidden="true">
      <div class="bar"><b></b><b></b><b></b><span>tunegocio.com</span></div>
      <div class="screen">
        <div class="big"></div><div class="w85"></div><div class="w60"></div>
        <div class="row"><i></i><i></i><i></i></div>
        <div class="pill"></div>
      </div>
    </div>
  </div>
</section>

<!-- ===== 2. BENEFICIOS ===== -->
<section id="beneficios">
  <div class="wrap">
    <h2 class="reveal">Una web pensada para que te encuentren y te escriban</h2>
    <p class="lead reveal">Lo esencial para que tus clientes te conozcan, confíen y te contacten.</p>
    <div class="grid3">
      <article class="benefit reveal">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13 2 4 14h7l-1 8 9-12h-7z"/></svg>
        <h3>Rápida y ligera</h3>
        <p>Carga en segundos, incluso con internet lento. Tus clientes no se van antes de verte.</p>
      </article>
      <article class="benefit reveal">
        <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="7" y="2" width="10" height="20" rx="2"/><path d="M11 18h2"/></svg>
        <h3>Perfecta en el celular</h3>
        <p>La mayoría de tus clientes te visita desde el móvil. Tu página se ve y funciona bien ahí.</p>
      </article>
      <article class="benefit reveal">
        <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="m20 20-4-4"/></svg>
        <h3>Te encuentran en Google</h3>
        <p>La estructura y los textos se preparan para aparecer cuando alguien busca lo que vendes.</p>
      </article>
    </div>
  </div>
</section>

<!-- ===== 3. FORMA DE TRABAJO ===== -->
<section class="process" id="proceso">
  <div class="wrap">
    <h2 class="reveal">Así trabajamos, paso a paso</h2>
    <p class="lead reveal">Sabrás en todo momento qué sigue y cuánto va a costar.</p>
    <ol class="steps">
      <li class="reveal"><h3>Conversamos</h3><p>Me cuentas de tu negocio, tus clientes y lo que quieres lograr. Sin costo.</p></li>
      <li class="reveal"><h3>Propuesta y precio</h3><p>Recibes un plan claro con precio cerrado y fecha de entrega.</p></li>
      <li class="reveal"><h3>Diseño y revisión</h3><p>Ves un avance y pides ajustes hasta que te encante.</p></li>
      <li class="reveal"><h3>Publicación</h3><p>Lanzamos tu web, te enseño a usarla y sigo disponible para dudas.</p></li>
    </ol>
  </div>
</section>

<!-- ===== 4. PRECIOS =====
     Los montos son de ejemplo: cámbialos por los tuyos. -->
<section id="precios">
  <div class="wrap">
    <h2 class="reveal">Precios claros, sin sorpresas</h2>
    <p class="lead reveal">Pago único por el diseño. Elige según lo que necesita tu negocio hoy; podrás crecer después.</p>
    <div class="grid3 plans">
      <article class="plan reveal">
        <h3>Esencial</h3>
        <p>Para empezar a tener presencia online.</p>
        <div class="price">$25.000 <small>pago único</small></div>
        <ul><li>Una página (landing)</li><li>Diseño adaptado al celular</li><li>Botón de WhatsApp y mapa</li><li>Entrega en 5 días</li></ul>
        <a class="btn ghost" href="#pedido-esencial">Elegir Esencial</a>
      </article>
      <article class="plan top reveal">
        <h3>Negocio</h3>
        <p>Para mostrar todo lo que ofreces.</p>
        <div class="price">$30.000 <small>pago único</small></div>
        <ul><li>Hasta 5 secciones o páginas</li><li>Galería de productos o servicios</li><li>Formulario de contacto</li><li>Preparada para Google</li><li>Entrega en 10 días</li></ul>
        <a class="btn" href="#pedido-negocio">Elegir Negocio</a>
      </article>
      <article class="plan reveal">
        <h3>Tienda</h3>
        <p>Para vender directamente en línea.</p>
        <div class="price">$40.000 <small>pago único</small></div>
        <ul><li>Catálogo y carrito de compras</li><li>Pagos en línea</li><li>Panel para editar productos</li><li>Capacitación incluida</li><li>Entrega en 20 días</li></ul>
        <a class="btn ghost" href="#pedido-tienda">Elegir Tienda</a>
      </article>
    </div>
    <p class="note reveal">Dominio y hosting se cotizan aparte. ¿Necesitas algo distinto? Te preparo una propuesta a medida.</p>
  </div>
</section>

<!-- ===== 5. SOBRE NOSOTROS ===== -->
<section class="about" id="nosotros" style="background:var(--surface)">
  <div class="wrap">
    <div class="reveal">
      <h2>Somos Nuvira, y trabajamos como te gustaría que trabajara un socio</h2>
      <p>Nacimos para que los negocios pequeños tengan una web de calidad sin pagar de más ni perderse entre palabras técnicas.</p>
      <p>Cada proyecto empieza por entender cómo vendes. Luego lo traducimos en una página sencilla, bonita y que funcione.</p>
    </div>
    <div class="values">
      <div class="reveal"><h3>Hablamos claro</h3><p>Nada de jerga. Te explico cada decisión en palabras que se entienden.</p></div>
      <div class="reveal"><h3>Precio cerrado</h3><p>Lo que acordamos es lo que pagas. Sin costos escondidos.</p></div>
      <div class="reveal"><h3>La web es tuya</h3><p>Te entrego todo: dominio, accesos y archivos. Tú mandas.</p></div>
    </div>
  </div>
</section>

<!-- ===== 6. TESTIMONIOS =====
     IMPORTANTE: reemplaza estos textos por testimonios reales de tus clientes. -->
<section id="testimonios">
  <div class="wrap">
    <h2 class="reveal">Lo que dicen quienes ya tienen su web</h2>
    <p class="lead reveal">Negocios como el tuyo.</p>
    <div class="grid3">
      <figure class="quote reveal">
        <blockquote>«Antes me escribían solo por Instagram. Ahora llegan clientes nuevos cada semana desde la página.»</blockquote>
        <figcaption class="who"><i>M</i><span><b>María Fernández</b>Pastelería artesanal</span></figcaption>
      </figure>
      <figure class="quote reveal">
        <blockquote>«Me explicó todo sin complicarme y entregó antes de la fecha. Se nota que le importa tu negocio.»</blockquote>
        <figcaption class="who"><i>C</i><span><b>Carlos Ramírez</b>Ferretería Ramírez</span></figcaption>
      </figure>
      <figure class="quote reveal">
        <blockquote>«Mi tienda se ve profesional y mis clientes compran desde el celular sin problema. Súper recomendable.»</blockquote>
        <figcaption class="who"><i>L</i><span><b>Lucía Torres</b>Tienda de ropa</span></figcaption>
      </figure>
    </div>
  </div>
</section>

<!-- ===== 7. CONTACTO ===== -->
<section class="contact" id="contacto">
  <div class="wrap">
    <div class="reveal">
      <h2>Hablemos de tu proyecto</h2>
      <p>Cuéntame qué vendes y qué necesitas. Te respondo en menos de 24 horas con una propuesta y un precio claro.</p>
    </div>
    <form id="form" class="reveal" novalidate>
      <label>Nombre<input name="nombre" autocomplete="name" required><span class="err"></span></label>
      <label>Correo o WhatsApp<input name="contacto" autocomplete="email" required><span class="err"></span></label>
      <label>Plan que te interesa
        <select name="plan" id="plan"><option>Esencial ($25.000)</option><option selected>Negocio ($30.000)</option><option>Tienda ($40.000)</option><option>Aún no lo sé</option></select>
      </label>
      <label>Tipo de negocio
        <select name="tipo"><option>Comercio o tienda</option><option>Servicios</option><option>Gastronomía</option><option>Otro</option></select>
      </label>
      <label>¿Qué necesitas?<textarea name="mensaje" required></textarea><span class="err"></span></label>
      <button class="btn" type="submit">Enviar por WhatsApp</button>
      <p id="ok" role="status">Abrimos WhatsApp con tu mensaje listo. Solo presiona enviar ahí y te respondo pronto.</p>
    </form>
  </div>
</section>
</main>

<!-- ===== VISTA DE PEDIDO: se muestra al elegir un plan (#pedido-esencial, #pedido-negocio, #pedido-tienda) ===== -->
<section id="pedido" hidden>
  <div class="wrap">
    <a class="back" href="#precios">Volver a los planes</a>
    <div class="order">
      <div>
        <h2 id="o-title"></h2>
        <div class="price" id="o-price"></div>
        <p class="lead" id="o-desc"></p>
        <ul class="olist" id="o-list"></ul>
      </div>
      <form id="form2" novalidate>
        <label>Nombre<input name="nombre" autocomplete="name" required><span class="err"></span></label>
        <label>Correo o WhatsApp<input name="contacto" autocomplete="email" required><span class="err"></span></label>
        <label>Tipo de negocio
          <select name="tipo"><option>Comercio o tienda</option><option>Servicios</option><option>Gastronomía</option><option>Otro</option></select>
        </label>
        <label>¿Qué necesitas?<textarea name="mensaje" required></textarea><span class="err"></span></label>
        <button class="btn" type="submit">Enviar por WhatsApp</button>
        <p id="ok2" role="status" style="display:none;padding:1rem;border-radius:12px;background:var(--peach);font-weight:500">Abrimos WhatsApp con tu pedido listo. Solo presiona enviar allí y te respondo pronto.</p>
      </form>
    </div>
  </div>
</section>

<!-- ===== 8. FOOTER ===== -->
<footer>
  <div class="wrap">
    <div><a class="logo" href="#inicio"><i></i>Nuvira</a><small>© <span id="y"></span> Nuvira. Páginas web para negocios.</small></div>
    <div class="social" aria-label="Redes sociales">
      <!-- Cambia los href por tus perfiles -->
      <a href="#" aria-label="Instagram"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><path d="M17.5 6.5h.01"/></svg></a>
      <a href="#" aria-label="Facebook"><svg viewBox="0 0 24 24"><path d="M14 8h3V4h-3a4 4 0 0 0-4 4v3H7v4h3v6h4v-6h3l1-4h-4V8z"/></svg></a>
      <a href="https://wa.me/56982001634" target="_blank" rel="noopener" aria-label="WhatsApp"><svg viewBox="0 0 24 24"><path d="M3 21l1.6-4.8A8.5 8.5 0 1 1 8 19.5z"/><path d="M9 9c0 3 3 6 6 6l1-2-2-1-1 .8c-.8-.4-1.6-1.2-2-2l.8-1-1-2z"/></svg></a>
      <a href="#" aria-label="LinkedIn"><svg viewBox="0 0 24 24"><path d="M6 9v9M6 5.5v.01M10 18V9m0 4a4 4 0 0 1 8 0v5"/></svg></a>
    </div>
  </div>
</footer>

<script>
/* ===== Animaciones al hacer scroll: aparece cada elemento al entrar en pantalla ===== */
const io = new IntersectionObserver((items) => {
  items.forEach(e => { if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); } });
}, { threshold: .15 });
document.querySelectorAll('.reveal').forEach(el => io.observe(el));

/* ===== Año actual en el footer ===== */
document.getElementById('y').textContent = new Date().getFullYear();

/* ===== Formulario: valida y envía los datos directo a WhatsApp =====
   Para cambiar de número, edita WA (código de país + número, sin + ni espacios). */
const WA = '56982001634';
const form = document.getElementById('form');
form.addEventListener('submit', (ev) => {
  ev.preventDefault();
  let valid = true;
  form.querySelectorAll('[required]').forEach(field => {
    const err = field.parentElement.querySelector('.err');
    const empty = !field.value.trim();
    err.textContent = empty ? 'Completa este campo.' : '';
    if (empty) valid = false;
  });
  if (!valid) return;
  // --- arma el mensaje y abre WhatsApp ---
  const d = new FormData(form);
  const texto = 'Hola Nuvira, quiero cotizar una página web.\n\n' +
    'Nombre: ' + d.get('nombre') + '\n' +
    'Contacto: ' + d.get('contacto') + '\n' +
    'Plan: ' + d.get('plan') + '\n' +
    'Tipo de negocio: ' + d.get('tipo') + '\n' +
    'Necesito: ' + d.get('mensaje');
  const a = document.createElement('a');
  a.href = 'https://wa.me/' + WA + '?text=' + encodeURIComponent(texto);
  a.target = '_blank'; a.rel = 'noopener';
  document.body.appendChild(a); a.click(); a.remove();
  document.getElementById('ok').style.display = 'block';
  form.reset();
});

/* ===== Vista de pedido: cada plan abre su propia "pestaña" (#pedido-plan) ===== */
const PLANES = {
  esencial: { n: 'Esencial', p: '$25.000', d: 'Para empezar a tener presencia online.',
    i: ['Una página (landing)', 'Diseño adaptado al celular', 'Botón de WhatsApp y mapa', 'Entrega en 5 días'] },
  negocio: { n: 'Negocio', p: '$30.000', d: 'Para mostrar todo lo que ofreces.',
    i: ['Hasta 5 secciones o páginas', 'Galería de productos o servicios', 'Formulario de contacto', 'Preparada para Google', 'Entrega en 10 días'] },
  tienda: { n: 'Tienda', p: '$40.000', d: 'Para vender directamente en línea.',
    i: ['Catálogo y carrito de compras', 'Pagos en línea', 'Panel para editar productos', 'Capacitación incluida', 'Entrega en 20 días'] }
};
const home = document.getElementById('home'), view = document.getElementById('pedido');
let actual = null;

/* Muestra la vista de pedido o la página principal según el # de la dirección */
function route() {
  const h = location.hash.slice(1);
  actual = h.startsWith('pedido-') ? PLANES[h.slice(7)] : null;
  home.hidden = !!actual;
  view.hidden = !actual;
  if (actual) {
    document.getElementById('o-title').textContent = 'Plan ' + actual.n;
    document.getElementById('o-price').innerHTML = actual.p + ' <small style="font:500 .95rem var(--body);color:var(--muted)">CLP, pago único</small>';
    document.getElementById('o-desc').textContent = actual.d;
    document.getElementById('o-list').innerHTML = actual.i.map(t => '<li>' + t + '</li>').join('');
    document.getElementById('ok2').style.display = 'none';
    window.scrollTo(0, 0);
  } else if (h && document.getElementById(h)) {
    document.getElementById(h).scrollIntoView();
  }
}
window.addEventListener('hashchange', route);
route();

/* Formulario del plan: valida y envía a WhatsApp */
document.getElementById('form2').addEventListener('submit', (ev) => {
  ev.preventDefault();
  const f = ev.target;
  let valid = true;
  f.querySelectorAll('[required]').forEach(field => {
    const empty = !field.value.trim();
    field.parentElement.querySelector('.err').textContent = empty ? 'Completa este campo.' : '';
    if (empty) valid = false;
  });
  if (!valid || !actual) return;
  const d = new FormData(f);
  const texto = 'Hola Nuvira, quiero contratar el plan ' + actual.n + ' (' + actual.p + ' CLP).\n\n' +
    'Nombre: ' + d.get('nombre') + '\n' +
    'Contacto: ' + d.get('contacto') + '\n' +
    'Tipo de negocio: ' + d.get('tipo') + '\n' +
    'Necesito: ' + d.get('mensaje');
  const a = document.createElement('a');
  a.href = 'https://wa.me/' + WA + '?text=' + encodeURIComponent(texto);
  a.target = '_blank'; a.rel = 'noopener';
  document.body.appendChild(a); a.click(); a.remove();
  document.getElementById('ok2').style.display = 'block';
  f.reset();
});
</script>
</body>
</html>
