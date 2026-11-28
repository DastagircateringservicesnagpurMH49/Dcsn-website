
<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#10100e">
<meta name="description" content="Dastagir Catering Service Nagpur - Premium Indian, Mughlai, Arabian, Chinese, Italian and Mexican catering for weddings, parties and special events.">
<title>DCSN | Dastagir Catering Service</title><link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet"><style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:#10100e;color:#fff;font-family:'Poppins',sans-serif}
:root{--gold:#d6ad60;--dark:#10100e}
header{
position:fixed;top:0;width:100%;z-index:100;
background:rgba(16,16,14,.94);
padding:16px 7%;display:flex;justify-content:space-between;
align-items:center;border-bottom:1px solid #554322
}
.logo{font-family:'Cinzel',serif;color:var(--gold);font-size:25px;font-weight:bold}
nav{display:flex;gap:22px}
nav a{color:white;text-decoration:none;font-size:12px}
nav a:hover{color:var(--gold)}
.menu{display:none;background:none;color:var(--gold);border:0;font-size:26px}
.hero{
min-height:100vh;display:flex;align-items:center;justify-content:center;
text-align:center;padding:130px 20px 70px;
background:linear-gradient(#0009,#000b),url('https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=1800') center/cover
}
.hero-content{max-width:800px}
.tag{color:var(--gold);letter-spacing:5px;font-size:12px}
h1{font-family:'Cinzel',serif;font-size:clamp(38px,8vw,75px);margin:20px 0}
h1 span{color:var(--gold)}
.hero p{color:#ddd;line-height:1.8;font-size:15px}
.btn{
display:inline-block;margin-top:30px;padding:14px 30px;
background:var(--gold);color:#111;text-decoration:none;
font-weight:600;border-radius:2px;transition:.3s
}
.btn:hover{background:#fff;transform:translateY(-3px)}
section{padding:85px 8%}
.section-title{text-align:center;margin-bottom:45px}
.section-title small{color:var(--gold);letter-spacing:4px}
.section-title h2{font-family:'Cinzel',serif;font-size:34px;margin-top:12px}
.section-title h2 span{color:var(--gold)}
.about{display:grid;grid-template-columns:1fr 1fr;gap:45px;align-items:center}
.about img{width:100%;height:380px;object-fit:cover;border:1px solid var(--gold)}
.about h2{font-family:'Cinzel',serif;color:var(--gold);font-size:30px;margin-bottom:20px}
.about p{color:#ccc;line-height:1.9;font-size:14px}
.cuisines{background:#171713}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.card{
background:#22221c;border:1px solid #42351f;
overflow:hidden;transition:.3s
}
.card:hover{transform:translateY(-7px);border-color:var(--gold)}
.card img{width:100%;height:210px;object-fit:cover}
.card h3{font-family:'Cinzel',serif;color:var(--gold);padding:20px 18px 8px}
.card p{color:#bbb;font-size:13px;padding:0 18px 22px;line-height:1.7}
.services{display:grid;grid-template-columns:repeat(2,1fr);gap:20px}
.service{padding:30px;border:1px solid #554322;text-align:center}
.service h3{font-family:'Cinzel',serif;color:var(--gold);margin-bottom:12px}
.service p{font-size:13px;color:#bbb}
.gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.gallery img{width:100%;height:220px;object-fit:cover;transition:.3s}
.gallery img:hover{transform:scale(1.03)}
.contact{background:#171713;text-align:center}
.contact p{color:#ccc;line-height:2}
footer{text-align:center;padding:30px;color:#999;font-size:12px;border-top:1px solid #44351e}
footer span{color:var(--gold)}
.whatsapp{
position:fixed;right:20px;bottom:20px;z-index:200;
background:#25d366;color:#fff;padding:14px 20px;
border-radius:40px;text-decoration:none;font-size:13px;font-weight:bold;
box-shadow:0 5px 20px #0008
}
@media(max-width:750px){
header{padding:14px 5%}
.menu{display:block}
nav{
display:none;position:absolute;top:60px;left:0;width:100%;
background:#10100e;flex-direction:column;text-align:center;padding:25px
}
nav.active{display:flex}
nav a{padding:8px}
.about{grid-template-columns:1fr}
.grid{grid-template-columns:repeat(2,1fr);gap:12px}
.card img{height:145px}
.card h3{font-size:15px}
.card p{font-size:11px}
.gallery{grid-template-columns:repeat(2,1fr)}
.gallery img{height:150px}
section{padding:65px 6%}
}
@media(max-width:400px){
.grid{grid-template-columns:1fr}
.services{grid-template-columns:1fr}
}
</style></head><body><header>
<div class="logo">DCSN</div>
<button class="menu" onclick="toggleMenu()" aria-label="Open navigation">☰</button>
<nav id="nav">
<a href="#home" onclick="closeMenu()">Home</a>
<a href="#about" onclick="closeMenu()">About</a>
<a href="#cuisines" onclick="closeMenu()">Cuisines</a>
<a href="#services" onclick="closeMenu()">Services</a>
<a href="#gallery" onclick="closeMenu()">Gallery</a>
<a href="#contact" onclick="closeMenu()">Contact</a>
</nav>
</header><div class="hero" id="home">
<div class="hero-content">
<div class="tag">ELEGANCE • TASTE • EXCELLENCE</div>
<h1>DASTAGIR<br><span>CATERING</span></h1>
<p>Creating unforgettable experiences through exceptional food, royal hospitality and extraordinary flavours.</p>
<a href="#contact" class="btn">EXPLORE OUR SERVICES</a>
</div>
</div><section id="about">
<div class="about">
<img src="https://images.unsplash.com/photo-1555244162-803834f70033?w=900" alt="Elegant catering food presentation">
<div>
<h2>A Taste of Excellence</h2>
<p>Welcome to Dastagir Catering Service Nagpur. We believe every celebration deserves exceptional food and unforgettable hospitality.</p>
<br>
<p>From traditional Indian delicacies to international cuisines, we bring flavour, elegance and quality to every occasion.</p>
<br>
<p><b style="color:#d6ad60">Our Promise:</b> Quality ingredients, beautiful presentation and memorable experiences.</p>
</div>
</div>
</section><section class="cuisines" id="cuisines">
<div class="section-title">
<small>EXPLORE OUR FLAVOURS</small>
<h2>Our <span>Cuisines</span></h2>
</div><div class="grid">
<div class="card">
<img src="https://images.unsplash.com/photo-1585937421612-70a008356fbe?w=700" alt="Indian cuisine">
<h3>Indian</h3><p>Authentic Indian flavours and traditional delicacies.</p>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1544025162-d76694265947?w=700" alt="Mughlai cuisine">
<h3>Mughlai</h3><p>Royal recipes, aromatic spices and rich flavours.</p>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=700" alt="Arabian food">
<h3>Arabian</h3><p>Middle Eastern specialities and authentic preparations.</p>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1563245372-f21724e3856d?w=700" alt="Chinese food">
<h3>Chinese</h3><p>Delicious Asian flavours and popular classics.</p>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=700" alt="Italian food">
<h3>Italian</h3><p>Classic Italian favourites and delicious creations.</p>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1551504734-5ee1c4a1479b?w=700" alt="Mexican food">
<h3>Mexican</h3><p>Vibrant Mexican flavours and colourful dishes.</p>
</div>
</div>
</section><section id="services">
<div class="section-title">
<small>MAKE EVERY OCCASION SPECIAL</small>
<h2>Our <span>Services</span></h2>
</div>
<div class="services">
<div class="service"><h3>Wedding Catering</h3><p>Make your special day unforgettable.</p></div>
<div class="service"><h3>Birthday Parties</h3><p>Celebrate with delicious food and great service.</p></div>
<div class="service"><h3>Corporate Events</h3><p>Professional catering for business occasions.</p></div>
<div class="service"><h3>Private Events</h3><p>Personalised catering for your celebrations.</p></div>
</div>
</section><section id="gallery">
<div class="section-title">
<small>OUR FOOD & PRESENTATION</small>
<h2>Food <span>Gallery</span></h2>
</div>
<div class="gallery">
<img src="https://images.unsplash.com/photo-1547592180-85f173990554?w=600" alt="Food presentation">
<img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=600" alt="Fresh cuisine">
<img src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=600" alt="Fine dining">
<img src="https://images.unsplash.com/photo-1515003197210-e0cd7184f8b5?w=600" alt="Catering food">
<img src="https://images.unsplash.com/photo-1490645935967-10de6ba17061?w=600" alt="Food platter">
<img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=600" alt="Dining setup">
</div>
</section><section class="contact" id="contact">
<div class="section-title">
<small>LET'S PLAN YOUR EVENT</small>
<h2>Contact <span>Us</span></h2>
</div>
<p>Looking for exceptional catering in Nagpur?</p>
<p>Let's make your celebration extraordinary.</p>
<a class="btn" href="https://wa.me/91XXXXXXXXXX?text=Hello%20DCSN,%20I%20want%20to%20enquire%20about%20catering." target="_blank">BOOK VIA WHATSAPP</a>
</section><footer>
<p>© 2026 <span>DCSN – Dastagir Catering Service</span></p>
<p>Nagpur, Maharashtra | All Rights Reserved</p>
</footer><a class="whatsapp" href="https://wa.me/91XXXXXXXXXX?text=Hello%20DCSN,%20I%20want%20to%20book%20catering." target="_blank">WhatsApp Booking</a>

<script>
function toggleMenu(){
document.getElementById('nav').classList.toggle('active');
}
function closeMenu(){
document.getElementById('nav').classList.remove('active');
}
</script></body>
</html>
