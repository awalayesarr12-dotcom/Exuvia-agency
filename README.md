
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EXUVIA AGENCY | Creative Digital Agency</title>
<meta name="description" content="EXUVIA AGENCY, agence créative spécialisée en branding, design graphique et communication digitale.">
<style>
:root {
  --purple:#8b42c7;
  --deep:#32134f;
  --light:#f5eaff;
  --pink:#d9a5f5;
  --white:#fff;
}
*{margin:0;padding:0;box-sizing:border-box;scroll-behavior:smooth}
body{
 font-family:Arial,sans-serif;
 background:#10091a;
 color:white;
 line-height:1.6;
}
header{
 display:flex;justify-content:space-between;align-items:center;
 padding:20px 8%;position:sticky;top:0;z-index:10;
 background:rgba(20,10,32,.95);backdrop-filter:blur(12px);
 border-bottom:1px solid #603581;
}
.logo{font-size:27px;font-weight:900;letter-spacing:4px;color:#d7a1ff}
.logo span{display:block;font-size:9px;letter-spacing:6px;text-align:center}
nav{display:flex;gap:25px}
nav a{color:white;text-decoration:none;font-size:14px}
nav a:hover{color:#d7a1ff}
.hero{
 min-height:85vh;display:flex;align-items:center;
 padding:80px 10%;
 background:radial-gradient(circle at 80% 30%,#7137a5 0%,#28123c 38%,#10091a 75%);
}
.hero-content{max-width:720px}
.tag{color:#d9a5f5;letter-spacing:4px;font-size:12px}
h1{font-size:clamp(45px,8vw,85px);line-height:1.08;margin:20px 0}
h1 span{color:#d5a0ff}
.hero p{color:#e4d8ed;max-width:550px;margin-bottom:30px}
.btn{
 display:inline-block;background:#a75bd8;color:white;
 padding:14px 25px;border-radius:30px;text-decoration:none;
 font-weight:bold;transition:.3s;
}
.btn:hover{background:#d09af2;transform:translateY(-3px)}
section{padding:85px 10%}
.section-title{text-align:center;margin-bottom:45px}
.section-title h2{font-size:35px;margin-bottom:10px}
.section-title p{color:#c5b0d4}
.about{background:#1b1026}
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
.about-card{
 padding:35px;background:linear-gradient(135deg,#522674,#241032);
 border:1px solid #8553a7;border-radius:20px;
}
.about-card h3{font-size:28px;color:#e0b6ff;margin-bottom:15px}
.about-card p{color:#e0d4e9}
.services-grid,.portfolio-grid{
 display:grid;grid-template-columns:repeat(3,1fr);gap:22px;
}
.service,.project{
 background:#21122e;border:1px solid #54366c;
 border-radius:18px;padding:28px;transition:.3s;
}
.service:hover,.project:hover{
 transform:translateY(-7px);border-color:#c58aef;
}
.service .symbol{font-size:35px;margin-bottom:15px}
.service h3,.project h3{color:#d9a5f5;margin-bottom:10px}
.service p,.project p{color:#cbbbd6;font-size:14px}
.portfolio{background:#1b1026}
.project{
 min-height:220px;
 display:flex;flex-direction:column;justify-content:flex-end;
 background:linear-gradient(145deg,#683a89,#281438);
}
.project:nth-child(2){background:linear-gradient(145deg,#8549ae,#29123e)}
.project:nth-child(3){background:linear-gradient(145deg,#533174,#180e27)}
.project .project-label{
 font-size:11px;letter-spacing:2px;color:#e8c7ff;margin-bottom:12px;
}
.cta{
 text-align:center;
 background:linear-gradient(135deg,#7439a0,#32134f);
 border-radius:25px;padding:55px 25px;
}
.cta h2{font-size:35px;margin-bottom:15px}
.cta p{margin-bottom:25px;color:#f0e3f8}
.contact-grid{
 display:grid;grid-template-columns:1fr 1fr;gap:25px;
}
.contact-card{
 padding:25px;background:#21122e;border-radius:15px;
 border:1px solid #54366c;
}
.contact-card h3{color:#d9a5f5;margin-bottom:8px}
.contact-card a{color:white;text-decoration:none;overflow-wrap:anywhere}
footer{
 text-align:center;padding:30px 15px;
 background:#0b0611;color:#bca8c9;font-size:13px;
}
footer strong{color:#d9a5f5}
@media(max-width:750px){
 header{padding:16px 5%;flex-direction:column;gap:12px}
 nav{gap:13px;flex-wrap:wrap;justify-content:center}
 nav a{font-size:12px}
 .hero{padding:75px 7%;min-height:75vh}
 section{padding:65px 7%}
 .about-grid,.contact-grid{grid-template-columns:1fr}
 .services-grid,.portfolio-grid{grid-template-columns:1fr}
 .section-title h2{font-size:29px}
}
</style>
</head>
<body>

<header>
 <div class="logo">EXUVIA<span>CREATIVE AGENCY</span></div>
 <nav>
  <a href="#accueil">Accueil</a>
  <a href="#apropos">À propos</a>
  <a href="#services">Services</a>
  <a href="#portfolio">Portfolio</a>
  <a href="#contact">Contact</a>
 </nav>
</header>

<main>
<section class="hero" id="accueil">
 <div class="hero-content">
  <div class="tag">WELCOME TO EXUVIA AGENCY</div>
  <h1>We create.<br>We inspire.<br><span>We evolve.</span></h1>
  <p>
   Nous transformons vos idées en expériences visuelles
   uniques. Créativité, innovation et stratégie au service
   de votre image de marque.
  </p>
  <a class="btn" href="#contact">Démarrer un projet ↗</a>
 </div>
</section>

<section class="about" id="apropos">
 <div class="section-title">
  <h2>À propos de nous</h2>
  <p>Une vision créative, une ambition internationale.</p>
 </div>
 <div class="about-grid">
  <div>
   <h2 style="font-size:34px;color:#d9a5f5;margin-bottom:18px">
    L'évolution commence avec une idée.
   </h2>
   <p>
    EXUVIA AGENCY est une agence créative tournée vers
    l'innovation et l'expression visuelle. Nous accompagnons
    les marques, entrepreneurs et entreprises dans leur
    développement et leur présence digitale.
   </p>
  </div>
  <div class="about-card">
   <h3>Notre mission</h3>
   <p>
    Donner vie à vos idées, construire des identités fortes
    et créer une communication qui marque les esprits.
   </p>
   <br>
   <h3>Notre vision</h3>
   <p>
    Devenir une référence créative en proposant des solutions
    digitales modernes, originales et accessibles à l'international.
   </p>
  </div>
 </div>
</section>

<section id="services">
 <div class="section-title">
  <h2>Nos services</h2>
  <p>Nous donnons une nouvelle dimension à votre marque.</p>
 </div>
 <div class="services-grid">
  <div class="service">
   <div class="symbol">✦</div>
   <h3>Branding & Identité visuelle</h3>
   <p>Création de logos, chartes graphiques et identités de marque uniques.</p>
  </div>
  <div class="service">
   <div class="symbol">◈</div>
   <h3>Design graphique</h3>
   <p>Affiches publicitaires, flyers, visuels promotionnels et supports de communication.</p>
  </div>
  <div class="service">
   <div class="symbol">◎</div>
   <h3>Communication digitale</h3>
   <p>Stratégie digitale, création de contenus et gestion des réseaux sociaux.</p>
  </div>
  <div class="service">
   <div class="symbol">⌘</div>
   <h3>Création web</h3>
   <p>Conception de sites web modernes et adaptés aux mobiles.</p>
  </div>
  <div class="service">
   <div class="symbol">✧</div>
   <h3>Marketing digital</h3>
   <p>Solutions créatives pour développer votre visibilité et votre activité.</p>
  </div>
  <div class="service">
   <div class="symbol">✺</div>
   <h3>Conseil & Créativité</h3>
   <p>Accompagnement et idées innovantes pour faire évoluer votre entreprise.</p>
  </div>
 </div>
</section>

<section class="portfolio" id="portfolio">
 <div class="section-title">
  <h2>Notre portfolio</h2>
  <p>La créativité prend forme à travers nos projets.</p>
 </div>
 <div class="portfolio-grid">
  <div class="project">
   <div class="project-label">BRANDING</div>
   <h3>EXUVIA AGENCY</h3>
   <p>Identité visuelle et univers créatif de notre agence.</p>
  </div>
  <div class="project">
   <div class="project-label">DIGITAL DESIGN</div>
   <h3>MEDIAxis Digital Solutions</h3>
   <p>Univers de marque et communication digitale.</p>
  </div>
  <div class="project">
   <div class="project-label">GRAPHIC DESIGN</div>
   <h3>Creative Projects</h3>
   <p>Créations graphiques et supports publicitaires.</p>
  </div>
 </div>
</section>

<section>
 <div class="cta">
  <h2>Votre vision mérite d'exister.</h2>
  <p>Parlons ensemble de votre prochain projet créatif.</p>
  <a class="btn" href="https://wa.me/221707816918" target="_blank">
   Discuter sur WhatsApp ↗
  </a>
 </div>
</section>

<section id="contact">
 <div class="section-title">
  <h2>Contactez-nous</h2>
  <p>Construisons quelque chose d'exceptionnel ensemble.</p>
 </div>
 <div class="contact-grid">
  <div class="contact-card">
   <h3>✉ Notre e-mail</h3>
   <a href="mailto:exuviagency@gmail.com">exuviagency@gmail.com</a>
  </div>
  <div class="contact-card">
   <h3>☎ Téléphone / WhatsApp</h3>
   <a href="https://wa.me/221707816918" target="_blank">+221 70 781 69 18</a>
  </div>
 </div>
</section>
</main>

<footer>
 <p><strong>EXUVIA AGENCY</strong> — We create, we inspire, we evolve.</p>
 <p>© 2026 EXUVIA AGENCY. Tous droits réservés.</p>
</footer>

</body>
</html>

