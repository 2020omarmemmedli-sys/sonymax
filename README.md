<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PlayStation Satışı</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: #0b0f1a;
    color: white;
}

/* HEADER */
header {
    text-align: center;
    padding: 30px 15px;
    font-size: 28px;
    font-weight: bold;
    background: linear-gradient(90deg, #00c6ff, #0072ff);
}

/* CONTAINER */
.container {
    padding: 20px;
}

/* PRODUCT */
.product {
    max-width: 400px;
    margin: auto;
    background: rgba(255,255,255,0.05);
    border-radius: 20px;
    padding: 20px;
    backdrop-filter: blur(10px);
    box-shadow: 0 0 20px rgba(0,0,0,0.5);
    text-align: center;
}

.product img {
    width: 100%;
    border-radius: 10px;
}

.price {
    font-size: 24px;
    margin: 10px 0;
    color: #00ffcc;
}

/* BUTTON */
button {
    width: 100%;
    padding: 15px;
    font-size: 18px;
    border: none;
    border-radius: 10px;
    background: linear-gradient(90deg, #00ffcc, #00c6ff);
    color: black;
    font-weight: bold;
    cursor: pointer;
}

button:hover {
    opacity: 0.8;
}

/* ABOUT */
.about {
    margin-top: 40px;
    text-align: center;
    line-height: 1.6;
}

/* TESTIMONIALS */
.testimonials {
    margin-top: 50px;
}

.testimonial {
    background: rgba(255,255,255,0.05);
    padding: 15px;
    border-radius: 15px;
    margin: 10px 0;
}

/* MOBILE RESPONSIVE */
@media (max-width: 600px) {
    header {
        font-size: 22px;
    }
}
</style>

</head>
<body>

<header>
XOŞ GƏLMİSİNİZ
</header>

<div class="container">

<h2 style="text-align:center;">Məhsullarımız</h2>

<div class="product">
    <img src="https://upload.wikimedia.org/wikipedia/commons/0/00/PlayStation_5_and_DualSense_with_transparent_background.png">
    <div class="price">1500 manat</div>
    <button onclick="buyNow()">Al</button>
</div>

<div class="about">
<h2>Haqqında</h2>
<p>
Biz sadəcə məhsul satmırıq — biz keyfiyyət təqdim edirik. 
PlayStation 5 ilə oyun dünyasına tam fərqli səviyyədə daxil olacaqsan. 
Sürət, performans və real qrafika — hamısı bir cihazda.
</p>
</div>

<div class="testimonials">
<h2 style="text-align:center;">Müştəri fikirləri</h2>

<div class="testimonial">⭐⭐⭐⭐⭐ — Çox sürətli çatdırılma və original məhsul. (Elvin)</div>
<div class="testimonial">⭐⭐⭐⭐⭐ — Qiymətə görə əla seçimdir. Tövsiyə edirəm. (Murad)</div>
<div class="testimonial">⭐⭐⭐⭐⭐ — PS5 çox güclüdür, oyunlar super işləyir. (Aysel)</div>
<div class="testimonial">⭐⭐⭐⭐⭐ — Satıcı çox etibarlıdır, razı qaldım. (Rauf)</div>
<div class="testimonial">⭐⭐⭐⭐⭐ — Hər şey gözlədiyimdən daha yaxşı oldu. (Nihat)</div>

</div>

</div>

<script>
function buyNow() {
    let phone = "994102131033";
    let message = "MEN PLAYSTATION 5 ALMAQ ISTEYIREM";
    let url = "https://wa.me/" + phone + "?text=" + encodeURIComponent(message);
    window.open(url, "_blank");
}
</script>

</body>
</html>
