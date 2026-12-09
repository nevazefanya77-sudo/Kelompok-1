<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Ovena Bakery</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Poppins:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* ===== Ovena Bakery - style.css ===== */
:root{
  --bg:#fff8ef; --surface:#ffffff; --text:#3b2a20; --muted:#7a6558;
  --primary:#c8702a; --primary-dark:#9d531a; --accent:#f6e3c5; --border:#ecdcc6;
  --shadow:0 6px 20px rgba(80,45,15,.10); --radius:16px; --danger:#c0392b; --ok:#2e8b57;
}
[data-theme="dark"]{
  --bg:#1b1410; --surface:#271d17; --text:#f6e9da; --muted:#c4ad98;
  --primary:#e8924a; --primary-dark:#f3b07a; --accent:#3a2b20; --border:#43332a;
  --shadow:0 6px 20px rgba(0,0,0,.45); --danger:#ff7b6b; --ok:#5fcf91;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:"Poppins","Segoe UI",system-ui,sans-serif;background:var(--bg);color:var(--text);line-height:1.6;transition:background .3s,color .3s}
h1,h2,h3{font-family:"Playfair Display",Georgia,serif;line-height:1.25}
a{color:inherit;text-decoration:none}
img{max-width:100%}
.container{width:min(1100px,92%);margin-inline:auto}
section{padding:56px 0}
.section-title{text-align:center;font-size:2rem;margin-bottom:8px}
.section-sub{text-align:center;color:var(--muted);margin-bottom:32px}

/* Header */
.site-header{position:sticky;top:0;z-index:50;background:var(--surface);border-bottom:1px solid var(--border);box-shadow:var(--shadow)}
.nav{display:flex;align-items:center;gap:16px;min-height:64px}
.brand{font-family:"Playfair Display",Georgia,serif;font-weight:700;font-size:1.5rem;color:var(--primary)}
#nav{margin-left:auto;display:flex;gap:6px;align-items:center}
#nav a{padding:8px 12px;border-radius:999px;font-weight:500;font-size:.95rem}
#nav a:hover,#nav a.active{background:var(--accent);color:var(--primary-dark)}
.badge{display:inline-block;min-width:20px;padding:0 6px;border-radius:999px;background:var(--primary);color:#fff;font-size:.75rem;text-align:center}
.theme-btn,.nav-toggle{border:1px solid var(--border);background:var(--bg);color:var(--text);border-radius:999px;width:40px;height:40px;cursor:pointer;font-size:1.1rem}
.nav-toggle{display:none}

/* Buttons & forms */
.btn{display:inline-block;border:0;cursor:pointer;background:var(--primary);color:#fff;padding:11px 22px;border-radius:999px;font-weight:600;font-size:.95rem;font-family:inherit;transition:transform .15s,background .2s}
.btn:hover{background:var(--primary-dark);transform:translateY(-2px)}
.btn-outline{background:transparent;color:var(--primary);border:2px solid var(--primary)}
.btn-outline:hover{background:var(--primary);color:#fff}
.btn-sm{padding:7px 14px;font-size:.85rem}
.btn-danger{background:var(--danger)}
input,select,textarea{width:100%;padding:11px 14px;border:1px solid var(--border);border-radius:12px;background:var(--surface);color:var(--text);font:inherit}
input:focus,select:focus,textarea:focus{outline:2px solid var(--primary);border-color:transparent}
label{font-weight:600;font-size:.9rem;display:block;margin-bottom:4px}
.field{margin-bottom:16px}
.error-msg{color:var(--danger);font-size:.82rem;min-height:1.1em;margin-top:3px}
.field.invalid input,.field.invalid textarea,.field.invalid select{border-color:var(--danger)}
.card{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);box-shadow:var(--shadow);padding:24px}

/* Hero */
.hero{padding:72px 0;background:linear-gradient(135deg,var(--accent),var(--bg))}
.hero .container{display:grid;grid-template-columns:1.1fr .9fr;gap:32px;align-items:center}
.hero h1{font-size:clamp(2rem,5vw,3.2rem);margin-bottom:12px}
.hero p{color:var(--muted);margin-bottom:24px;max-width:480px}
.hero-art{font-size:9rem;text-align:center;animation:float 4s ease-in-out infinite}
.hero-actions{display:flex;gap:12px;flex-wrap:wrap}
@keyframes float{50%{transform:translateY(-14px) rotate(3deg)}}
.page-banner{padding:44px 0;text-align:center;background:linear-gradient(135deg,var(--accent),var(--bg))}
.page-banner h1{font-size:2.2rem}
.page-banner p{color:var(--muted)}

/* Carousel */
.carousel{position:relative;overflow:hidden;border-radius:var(--radius);box-shadow:var(--shadow);background:var(--surface);border:1px solid var(--border)}
.track{display:flex;transition:transform .6s ease}
.slide{min-width:100%;padding:40px 32px;display:grid;grid-template-columns:auto 1fr;gap:28px;align-items:center}
.slide .emoji{font-size:6rem;background:var(--accent);border-radius:50%;width:150px;height:150px;display:grid;place-items:center}
.slide h3{font-size:1.5rem;margin-bottom:6px}
.slide .price{color:var(--primary);font-weight:700;font-size:1.2rem;margin:6px 0 14px}
.car-btn{position:absolute;top:50%;transform:translateY(-50%);border:0;background:var(--primary);color:#fff;width:40px;height:40px;border-radius:50%;cursor:pointer;font-size:1.2rem}
.car-btn.prev{left:10px}.car-btn.next{right:10px}
.dots{display:flex;gap:8px;justify-content:center;padding:12px}
.dot{width:10px;height:10px;border-radius:50%;border:0;background:var(--border);cursor:pointer}
.dot.active{background:var(--primary);width:26px;border-radius:99px}

/* Countdown */
.promo{background:var(--primary);color:#fff;border-radius:var(--radius);padding:28px;text-align:center}
.promo h2{margin-bottom:6px}
.countdown{display:flex;gap:12px;justify-content:center;margin:16px 0}
.cd-box{background:rgba(255,255,255,.18);border-radius:12px;padding:10px 16px;min-width:76px}
.cd-box b{display:block;font-size:1.8rem;font-variant-numeric:tabular-nums}
.cd-box span{font-size:.75rem;text-transform:uppercase;letter-spacing:.06em}

/* Grids */
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:22px}
.features{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px;text-align:center}
.features .card .ico{font-size:2.4rem}
.product{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);overflow:hidden;box-shadow:var(--shadow);display:flex;flex-direction:column;transition:transform .2s}
.product:hover{transform:translateY(-5px)}
.thumb{height:150px;display:grid;place-items:center;font-size:4.6rem;background:linear-gradient(135deg,var(--accent),var(--border))}
.product .body{padding:16px;display:flex;flex-direction:column;gap:6px;flex:1}
.product .cat{font-size:.75rem;color:var(--primary);font-weight:600;text-transform:uppercase}
.product .price{font-weight:700;color:var(--primary)}
.product .actions{margin-top:auto;display:flex;gap:8px;padding-top:8px}
.stars{color:#f5a623;letter-spacing:2px}

/* Toolbar */
.toolbar{display:grid;grid-template-columns:2fr 1fr;gap:12px;margin-bottom:16px}
.chips{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:24px}
.chip{border:1px solid var(--border);background:var(--surface);color:var(--text);padding:7px 16px;border-radius:999px;cursor:pointer;font:inherit;font-size:.9rem}
.chip.active{background:var(--primary);color:#fff;border-color:var(--primary)}
.empty{text-align:center;color:var(--muted);padding:40px}

/* Modal */
.modal{position:fixed;inset:0;background:rgba(0,0,0,.55);display:none;align-items:center;justify-content:center;z-index:100;padding:16px}
.modal.open{display:flex;animation:fade .2s}
.modal-box{background:var(--surface);border-radius:var(--radius);max-width:460px;width:100%;padding:28px;position:relative;text-align:center}
.modal-close{position:absolute;top:10px;right:14px;border:0;background:none;font-size:1.6rem;cursor:pointer;color:var(--text)}
.modal-box .big{font-size:5rem}
@keyframes fade{from{opacity:0}}

/* Cart */
.cart-layout{display:grid;grid-template-columns:1.5fr 1fr;gap:24px;align-items:start}
.cart-item{display:grid;grid-template-columns:60px 1fr auto;gap:14px;align-items:center;padding:14px 0;border-bottom:1px solid var(--border)}
.cart-item .em{font-size:2.4rem;background:var(--accent);border-radius:12px;text-align:center}
.qty{display:inline-flex;align-items:center;gap:8px;margin-top:4px}
.qty button{width:28px;height:28px;border-radius:50%;border:1px solid var(--border);background:var(--bg);color:var(--text);cursor:pointer}
.sum-row{display:flex;justify-content:space-between;padding:6px 0}
.sum-total{font-weight:700;font-size:1.2rem;border-top:2px dashed var(--border);margin-top:8px;padding-top:12px}
.radio-row{display:flex;gap:16px;flex-wrap:wrap}
.radio-row label{font-weight:500;display:flex;gap:6px;align-items:center}
.radio-row input{width:auto}
.hint{color:var(--muted);font-size:.85rem}
.ok{color:var(--ok)}.bad{color:var(--danger)}

/* Tabs / accordion */
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px}
.tab-btn{border:0;background:var(--accent);color:var(--text);padding:10px 20px;border-radius:999px;cursor:pointer;font:inherit;font-weight:600}
.tab-btn.active{background:var(--primary);color:#fff}
.tab-panel{display:none}.tab-panel.active{display:block;animation:fade .3s}
.acc-item{border:1px solid var(--border);border-radius:12px;margin-bottom:10px;background:var(--surface);overflow:hidden}
.acc-head{width:100%;text-align:left;border:0;background:none;color:var(--text);padding:16px 18px;font:inherit;font-weight:600;cursor:pointer;display:flex;justify-content:space-between}
.acc-body{max-height:0;overflow:hidden;transition:max-height .35s;padding:0 18px;color:var(--muted)}
.acc-item.open .acc-body{padding-bottom:16px}
.acc-item.open .acc-head span{transform:rotate(45deg)}
.acc-head span{transition:transform .2s}

/* Rating */
.star-input{display:flex;gap:4px;font-size:2rem;cursor:pointer}
.star-input span{color:var(--border);transition:color .15s,transform .15s}
.star-input span.on{color:#f5a623}
.star-input span:hover{transform:scale(1.2)}
.bar-row{display:grid;grid-template-columns:36px 1fr 28px;gap:8px;align-items:center;font-size:.85rem;margin:4px 0}
.bar{height:10px;background:var(--border);border-radius:99px;overflow:hidden}
.bar i{display:block;height:100%;background:#f5a623;border-radius:99px;transition:width .5s}
.review{border-bottom:1px solid var(--border);padding:12px 0}
.two-col{display:grid;grid-template-columns:1fr 1fr;gap:24px}
.status-pill{display:inline-block;padding:4px 14px;border-radius:99px;font-weight:600;color:#fff}
.status-pill.open{background:var(--ok)}.status-pill.closed{background:var(--danger)}

/* Footer, toast, reveal */
.site-footer{background:var(--surface);border-top:1px solid var(--border);padding:32px 0;text-align:center;color:var(--muted)}
.toast{position:fixed;bottom:24px;left:50%;transform:translate(-50%,30px);background:var(--text);color:var(--bg);padding:12px 22px;border-radius:999px;opacity:0;pointer-events:none;transition:.3s;z-index:200;max-width:90%}
.toast.show{opacity:1;transform:translate(-50%,0)}
.reveal{opacity:0;transform:translateY(30px);transition:opacity .7s,transform .7s}
.reveal.visible{opacity:1;transform:none}

@media(max-width:800px){
  .hero .container,.cart-layout,.two-col,.toolbar{grid-template-columns:1fr}
  .hero-art{font-size:6rem}
  .nav-toggle{display:block;margin-left:auto}
  #nav{display:none;position:absolute;top:64px;left:0;right:0;background:var(--surface);flex-direction:column;padding:12px;border-bottom:1px solid var(--border);margin:0}
  #nav.open{display:flex}
  .slide{grid-template-columns:1fr;text-align:center;justify-items:center;padding:32px 20px 24px}
  .cd-box{min-width:60px;padding:8px 10px}
}

.theme-btn{width:auto;padding:0 14px;font-size:.85rem;font-weight:600;font-family:inherit}
.thumb{overflow:hidden}
.thumb img{width:100%;height:100%;object-fit:cover}
.slide .emoji{overflow:hidden}
.slide .emoji img{width:100%;height:100%;object-fit:cover}
.modal-box .big img{width:100%;max-height:260px;object-fit:cover;border-radius:12px}
.cart-item .em{width:60px;height:60px;overflow:hidden;display:grid;place-items:center}
.cart-item .em img{width:100%;height:100%;object-fit:cover}
.hero-art img{width:100%;max-width:420px;aspect-ratio:1/1;border-radius:24px;object-fit:cover}
.ph{display:grid;place-items:center;width:100%;height:100%;min-height:60px;padding:6px;text-align:center;font-weight:600;font-size:.8rem;line-height:1.2;color:var(--muted);background:var(--accent);border-radius:12px}
.modal-box .big .ph{min-height:160px}

.page{display:none}.page.active{display:block}

</style>
</head>
<body>
<header class="site-header" id="siteHeader"></header>
<div class="page" id="page-index">

  <section class="hero">
    <div class="container">
      <div class="reveal">
        <h1>Hangat Rotinya, <br>Manis Harinya.</h1>
        <p>Di Ovena, setiap roti dan kue dipanggang segar setiap pagi dengan bahan pilihan dan mentega asli. Pesan online, ambil atau kami antar.</p>
        <div class="hero-actions">
          <a href="#menu" class="btn">Lihat Menu</a>
          <a href="#tentang" class="btn btn-outline">Kenali Ovena</a>
        </div>
      </div>
      <div class="hero-art"><img src="roti aneka.jpg" alt="Roti segar Ovena" onerror="imgFail(this)"></div>
    </div>
  </section>

  <section>
    <div class="container">
      <h2 class="section-title reveal">Menu Andalan</h2>
      <p class="section-sub reveal">Geser untuk melihat favorit pelanggan kami</p>
      <div class="carousel reveal" id="carousel">
        <div class="track"></div>
        <button class="car-btn prev" aria-label="Sebelumnya">‹</button>
        <button class="car-btn next" aria-label="Berikutnya">›</button>
        <div class="dots"></div>
      </div>
    </div>
  </section>

  <section>
    <div class="container">
      <div class="promo reveal">
        <h2>Promo Akhir Pekan</h2>
        <p>Gunakan kode <b>OVENA10</b> untuk diskon 10%, atau <b>HEMAT20</b> untuk diskon 20% (min. belanja Rp100.000).</p>
        <div class="countdown" id="countdown" aria-live="off"></div>
        <a href="#menu" class="btn" style="background:#fff;color:var(--primary-dark)">Belanja Sekarang</a>
      </div>
    </div>
  </section>

  <section>
    <div class="container">
      <h2 class="section-title reveal">Kenapa Ovena?</h2>
      <p class="section-sub reveal">Tiga alasan pelanggan kembali lagi</p>
      <div class="features">
        <div class="card reveal"><h3>Bahan Pilihan</h3><p class="hint">Tepung premium, mentega asli, dan cokelat pilihan tanpa pengawet.</p></div>
        <div class="card reveal"><h3>Selalu Segar</h3><p class="hint">Dipanggang setiap pagi sehingga roti masih hangat saat sampai.</p></div>
        <div class="card reveal"><h3>Antar atau Ambil</h3><p class="hint">Ambil di toko tanpa biaya atau diantar langsung ke rumah Anda.</p></div>
      </div>
    </div>
  </section>

  <section>
    <div class="container">
      <h2 class="section-title reveal">Paling Laris</h2>
      <p class="section-sub reveal">Empat produk yang paling sering dipesan</p>
      <div class="grid" id="popular"></div>
      <p style="text-align:center;margin-top:28px"><a href="#menu" class="btn btn-outline">Lihat Semua Menu →</a></p>
    </div>
  </section>

  </div>
<div class="page" id="page-menu">

  <div class="page-banner">
    <h1>Menu Ovena</h1>
    <p>Cari, saring, dan urutkan sesuai selera Anda</p>
  </div>

  <section>
    <div class="container">
      <div class="toolbar">
        <input type="search" id="search" placeholder="Cari roti, kue, kopi..." aria-label="Cari produk">
        <select id="sort" aria-label="Urutkan">
          <option value="pop">Paling populer</option>
          <option value="rating">Rating tertinggi</option>
          <option value="low">Harga: termurah</option>
          <option value="high">Harga: termahal</option>
          <option value="name">Nama A–Z</option>
        </select>
      </div>
      <div class="chips" id="chips"></div>
      <p class="hint" id="count" style="margin-bottom:14px"></p>
      <div class="grid" id="grid"></div>
    </div>
  </section>

  </div>
<div class="page" id="page-keranjang">

  <div class="page-banner">
    <h1>Keranjang Belanja</h1>
    <p>Periksa pesanan Anda sebelum checkout</p>
  </div>

  <section>
    <div class="container cart-layout">
      <div class="card">
        <h2 style="margin-bottom:8px">Pesanan Anda</h2>
        <div id="cartList"></div>
      </div>

      <aside class="card">
        <h2 style="margin-bottom:14px">Ringkasan</h2>

        <div class="field">
          <label>Metode pengambilan</label>
          <div class="radio-row">
            <label><input type="radio" name="delivery" value="pickup" checked> Ambil di toko (gratis)</label>
            <label><input type="radio" name="delivery" value="delivery"> Antar (Rp10.000)</label>
          </div>
        </div>

        <div class="field">
          <label for="voucher">Kode voucher</label>
          <div style="display:flex;gap:8px">
            <input id="voucher" placeholder="Contoh: OVENA10">
            <button class="btn btn-sm" id="voucherBtn" type="button">Pakai</button>
          </div>
          <div class="hint" id="voucherMsg" style="margin-top:4px"></div>
        </div>

        <div class="sum-row"><span>Subtotal</span><span id="sumSub">Rp0</span></div>
        <div class="sum-row"><span>Diskon</span><span id="sumDisc">- Rp0</span></div>
        <div class="sum-row"><span>Ongkir</span><span id="sumShip">Rp0</span></div>
        <div class="sum-row sum-total"><span>Total</span><span id="sumTotal">Rp0</span></div>

        <button class="btn" id="checkoutBtn" style="width:100%;margin-top:16px">Checkout</button>
        <p class="hint" style="margin-top:8px;text-align:center">Checkout membutuhkan akun. Belum punya? <a href="#akun" style="color:var(--primary);font-weight:600">Daftar di sini</a></p>
      </aside>
    </div>
  </section>

  </div>
<div class="page" id="page-tentang">

  <div class="page-banner">
    <h1>Tentang Ovena</h1>
    <p>Cerita di balik aroma roti yang hangat</p>
  </div>

  <section>
    <div class="container two-col">
      <div>
        <div class="tabs" id="tabs">
          <button class="tab-btn active" data-tab="tab-cerita">Cerita Kami</button>
          <button class="tab-btn" data-tab="tab-misi">Misi</button>
          <button class="tab-btn" data-tab="tab-tim">Tim</button>
        </div>
        <div class="card">
          <div class="tab-panel active" id="tab-cerita">
            <h2>Dari dapur kecil, untuk semua orang</h2>
            <p style="margin-top:10px">Ovena bermula dari oven rumahan dan kecintaan pada aroma roti pagi hari. Kini kami melayani pelanggan setiap hari dengan resep yang terus disempurnakan, tanpa pengawet dan dengan bahan berkualitas.</p>
          </div>
          <div class="tab-panel" id="tab-misi">
            <h2>Misi kami</h2>
            <p style="margin-top:10px">Menyajikan roti segar berkualitas dengan harga bersahabat.<br>Mendukung petani dan pemasok lokal.<br>Mengurangi sampah makanan dengan produksi harian terukur.</p>
          </div>
          <div class="tab-panel" id="tab-tim">
            <h2>Tim di balik Ovena</h2>
            <p style="margin-top:10px">Head Baker (Mendes) — meracik adonan dan resep.<br>Pastry Chef (Rae)— kreasi kue dan dekorasi.<br>Tim Layanan (Neva, Gendis, Jihan, Naca) — memastikan pesanan sampai hangat.</p>
          </div>
        </div>
      </div>

      <div class="card" style="text-align:center">
        <h2>Jam Operasional</h2>
        <p class="hint" style="margin:6px 0">Setiap hari, 07.00–22.00 WIB</p>
        <p style="font-size:2.2rem;font-weight:600;margin:10px 0;font-variant-numeric:tabular-nums" id="clock">--:--:--</p>
        <span class="status-pill" id="openStatus">...</span>
        <p class="hint" style="margin-top:14px">Alamat: Jl. Roti Manis No. 12, Jakarta<br>Telepon: 0812-3456-7890</p>
      </div>
    </div>
  </section>

  <section>
    <div class="container" style="max-width:800px">
      <h2 class="section-title reveal">Pertanyaan Umum</h2>
      <p class="section-sub reveal">Klik pertanyaan untuk melihat jawabannya</p>
      <div id="accordion" class="reveal">
        <div class="acc-item"><button class="acc-head">Apakah roti dibuat setiap hari? <span>+</span></button><div class="acc-body">Ya. Semua roti dan pastry dipanggang segar setiap pagi. Produk yang tersisa tidak dijual keesokan harinya.</div></div>
        <div class="acc-item"><button class="acc-head">Bagaimana cara memesan kue ulang tahun? <span>+</span></button><div class="acc-body">Gunakan kalkulator kue custom di halaman Kontak untuk estimasi harga, lalu kirim pesan kepada kami minimal 3 hari sebelumnya.</div></div>
        <div class="acc-item"><button class="acc-head">Apakah tersedia layanan antar? <span>+</span></button><div class="acc-body">Tersedia. Ongkir Rp10.000, atau gratis dengan kode GRATISONGKIR untuk belanja minimal Rp50.000.</div></div>
        <div class="acc-item"><button class="acc-head">Apakah produk Ovena halal? <span>+</span></button><div class="acc-body">Semua bahan yang kami gunakan berasal dari pemasok bersertifikat halal dan tanpa pengawet buatan.</div></div>
      </div>
    </div>
  </section>

  </div>
<div class="page" id="page-ulasan">

  <div class="page-banner">
    <h1>Ulasan Pelanggan</h1>
    <p>Apa kata mereka tentang Ovena</p>
  </div>

  <section>
    <div class="container two-col">
      <div>
        <div class="card" style="margin-bottom:24px">
          <h2>Ringkasan Rating</h2>
          <div style="display:flex;gap:20px;align-items:center;margin:12px 0;flex-wrap:wrap">
            <div style="text-align:center"><div style="font-size:3rem;font-weight:700;color:var(--primary)" id="avg">0.0</div><div class="stars" id="avgStars"></div><div class="hint" id="total"></div></div>
            <div style="flex:1;min-width:180px" id="bars"></div>
          </div>
        </div>
        <div class="card">
          <h2>Tulis Ulasan</h2>
          <form id="reviewForm" novalidate style="margin-top:12px">
            <div class="field"><label for="rvName">Nama</label><input id="rvName" placeholder="Nama Anda"><div class="error-msg"></div></div>
            <div class="field"><label>Rating</label><div class="star-input" id="starInput"></div><div class="error-msg" id="ratingErr"></div></div>
            <div class="field"><label for="rvText">Ulasan</label><textarea id="rvText" rows="4" placeholder="Ceritakan pengalaman Anda..."></textarea><div class="error-msg"></div></div>
            <button class="btn" type="submit">Kirim Ulasan</button>
          </form>
        </div>
      </div>
      <div class="card">
        <h2>Semua Ulasan</h2>
        <div id="reviewList"></div>
      </div>
    </div>
  </section>

  </div>
<div class="page" id="page-kontak">

  <div class="page-banner">
    <h1>Hubungi Kami</h1>
    <p>Pertanyaan, saran, atau pesan kue custom</p>
  </div>

  <section>
    <div class="container two-col">
      <div class="card">
        <h2>Kirim Pesan</h2>
        <form id="contactForm" novalidate style="margin-top:12px">
          <div class="field"><label for="cName">Nama lengkap</label><input id="cName" placeholder="Nama Anda"><div class="error-msg"></div></div>
          <div class="field"><label for="cEmail">Email</label><input id="cEmail" type="email" placeholder="nama@email.com"><div class="error-msg"></div></div>
          <div class="field"><label for="cPhone">No. HP / WhatsApp</label><input id="cPhone" placeholder="081234567890"><div class="error-msg"></div></div>
          <div class="field"><label for="cTopic">Topik</label>
            <select id="cTopic"><option value="">-- Pilih topik --</option><option>Pertanyaan menu</option><option>Pesanan kue custom</option><option>Kerja sama</option><option>Saran &amp; kritik</option></select>
            <div class="error-msg"></div></div>
          <div class="field"><label for="cMsg">Pesan</label><textarea id="cMsg" rows="4" placeholder="Tulis pesan Anda..."></textarea>
            <div class="hint" id="msgCount">0 karakter</div><div class="error-msg"></div></div>
          <button class="btn" type="submit">Kirim Pesan</button>
        </form>
      </div>

      <div class="card">
        <h2>Kalkulator Kue Custom</h2>
        <p class="hint">Hitung estimasi harga kue ulang tahun Anda.</p>
        <form id="calcForm" style="margin-top:12px" onsubmit="return false">
          <div class="field"><label for="kSize">Ukuran</label>
            <select id="kSize"><option value="150000">Diameter 16 cm — Rp150.000</option><option value="220000">Diameter 20 cm — Rp220.000</option><option value="300000">Diameter 24 cm — Rp300.000</option></select></div>
          <div class="field"><label for="kFlavor">Rasa</label>
            <select id="kFlavor"><option value="0">Vanilla (+Rp0)</option><option value="20000">Cokelat (+Rp20.000)</option><option value="35000">Red Velvet (+Rp35.000)</option></select></div>
          <div class="field"><label>Topping</label>
            <div class="radio-row">
              <label><input type="checkbox" name="top" value="15000"> Buah segar +15rb</label>
              <label><input type="checkbox" name="top" value="10000"> Choco chips +10rb</label>
              <label><input type="checkbox" name="top" value="20000"> Cream cheese +20rb</label>
            </div></div>
          <div class="field"><label><input type="checkbox" id="kText" style="width:auto"> Tulisan ucapan (+Rp15.000)</label></div>
          <div class="field"><label for="kQty">Jumlah kue</label><input id="kQty" type="number" min="1" max="20" value="1"></div>
          <div class="field"><label for="kDate">Tanggal pengambilan</label><input id="kDate" type="date"></div>

          <div class="sum-row"><span>Harga per kue</span><span id="kPer">Rp0</span></div>
          <div class="sum-row"><span>Biaya kilat</span><span id="kRush">Rp0</span></div>
          <div class="sum-row sum-total"><span>Estimasi total</span><span id="kTotal">Rp0</span></div>
          <p class="hint" id="kNote" style="margin-top:8px"></p>
        </form>
      </div>
    </div>
  </section>

  </div>
<div class="page" id="page-akun">

  <div class="page-banner">
    <h1>Akun Saya</h1>
    <p>Masuk atau daftar untuk checkout dan melihat riwayat pesanan</p>
  </div>

  <section>
    <div class="container" style="max-width:560px" id="accountBox">

      <!-- Tampilan belum login -->
      <div id="authView">
        <div class="tabs">
          <button class="tab-btn active" data-tab="tab-login">Masuk</button>
          <button class="tab-btn" data-tab="tab-register">Daftar</button>
        </div>
        <div class="card">
          <div class="tab-panel active" id="tab-login">
            <form id="loginForm" novalidate>
              <div class="field"><label for="lEmail">Email</label><input id="lEmail" type="email" placeholder="nama@email.com"><div class="error-msg"></div></div>
              <div class="field"><label for="lPass">Password</label><input id="lPass" type="password" placeholder="Password"><div class="error-msg"></div></div>
              <button class="btn" type="submit" style="width:100%">Masuk</button>
            </form>
          </div>
          <div class="tab-panel" id="tab-register">
            <form id="registerForm" novalidate>
              <div class="field"><label for="rName">Nama lengkap</label><input id="rName" placeholder="Nama Anda"><div class="error-msg"></div></div>
              <div class="field"><label for="rEmail">Email</label><input id="rEmail" type="email" placeholder="nama@email.com"><div class="error-msg"></div></div>
              <div class="field"><label for="rPass">Password</label><input id="rPass" type="password" placeholder="Min. 6 karakter + angka"><div class="error-msg"></div></div>
              <div class="field"><label for="rPass2">Konfirmasi password</label><input id="rPass2" type="password" placeholder="Ulangi password"><div class="error-msg"></div></div>
              <button class="btn" type="submit" style="width:100%">Daftar</button>
            </form>
          </div>
        </div>
      </div>

      <!-- Tampilan sudah login -->
      <div id="profileView" style="display:none">
        <div class="card">
          <h2 id="welcome"></h2>
          <p class="hint" id="profileEmail"></p>
          <button class="btn btn-outline btn-sm" id="logoutBtn" style="margin-top:12px">Keluar</button>
        </div>
        <div class="card" style="margin-top:20px">
          <h2>Riwayat Pesanan</h2>
          <div id="orders"></div>
        </div>
      </div>

    </div>
  </section>

  </div>
<footer class="site-footer" id="siteFooter"></footer>
<script>
/* ===== Ovena Bakery - data.js : data produk ===== */
const PRODUCTS = [
  { id: 1,  name: "Bolu Coklat", cat: "Roti",  price: 18000, img: "bolu coklat.jpg", rating: 4.9, pop: 98, featured: true,  desc: "Berlapis renyah di luar, lembut dan harum mentega di dalam. Dipanggang segar setiap pagi." },
  { id: 2,  name: "Bolu Keju", cat: "Roti",    price: 25000, img: "bolu keju.jpg", rating: 4.8, pop: 95, featured: true,  desc: "Roti sobek super empuk dengan isian cokelat leleh yang melimpah." },
  { id: 3,  name: "Bolen Pisang Coklat", cat: "Roti",    price: 28000, img: "bolen coklat.jpg", rating: 4.5, pop: 70, featured: false, desc: "Roti tawar gandum utuh tinggi serat, cocok untuk sarapan sehat." },
  { id: 4,  name: "Bolen Pisang Keju", cat: "Roti",  price: 22000, img: "bolen pisang keju.jpg", rating: 4.8, pop: 90, featured: true,  desc: "Gulungan kayu manis hangat dengan lelehan cream cheese glaze." },
  { id: 5,  name: "Brownis Coklat", cat: "Kue",    price: 8000,  img: "brownis coklat.jpg", rating: 4.4, pop: 85, featured: false, desc: "Donat klasik empuk bertabur gula halus. Favorit anak-anak." },
  { id: 6,  name: "Brownis Keju", cat: "Kue",  price: 22000, img: "brownis keju.jpg", rating: 4.7, pop: 82, featured: false, desc: "Pastry mentega dengan dua batang dark chocolate di tengahnya." },
  { id: 7,  name: "Nastar", cat: "Pastry",    price: 15000, img: "nastar.jpg", rating: 4.6, pop: 78, featured: false, desc: "Roti lembut dengan keju mozzarella dan cheddar yang meleleh." },
  { id: 8,  name: "Kastengel", cat: "Pastry",  price: 12000, img: "kastangel.jpg", rating: 4.5, pop: 66, featured: false, desc: "Kulit tart renyah dengan custard telur yang halus dan manis." },
  { id: 9,  name: "Kue Kacang", cat: "Pastry",     price: 24000, img: "kue kacang.jpg", rating: 4.9, pop: 97, featured: true,  desc: "Brownies padat, lumer, dan intens cokelatnya. Dibuat dari dark chocolate asli." },
  { id: 10, name: "Choco Chip Cookies", cat: "Kue",     price: 28000, img: "choco chip.jpg", rating: 4.8, pop: 88, featured: false, desc: "Potongan red velvet dengan cream cheese frosting yang lembut." },
  { id: 11, name: "Cheesecake Slice", cat: "Kue",     price: 32000, img: "chese cake.jpg", rating: 4.7, pop: 80, featured: false, desc: "New York style cheesecake creamy dengan dasar biskuit mentega." },
  { id: 12, name: "Capuccino", cat: "Minuman",     price: 30000, img: "Cappuccino.jpg", rating: 4.6, pop: 72, featured: false, desc: "Lapisan mascarpone dan sponge kopi dalam cup praktis." },
  { id: 13, name: "Es Teh Leci", cat: "Minuman", price: 35000, img: "es teh leci.jpg", rating: 4.7, pop: 84, featured: false, desc: "Enam cookies renyah di pinggir, chewy di tengah, penuh choco chip." },
  { id: 14, name: "Es Kopi Matcha", cat: "Minuman", price: 33000, img: "matcha.jpg", rating: 4.3, pop: 55, featured: false, desc: "Cookies oat dengan kismis, manisnya pas dan mengenyangkan." },
  { id: 15, name: "Es Milo", cat: "Minuman", price: 20000, img: "es milo.jpg", rating: 4.6, pop: 86, featured: false, desc: "Minuman milo dingin dengan es serut dan topping cokelat serut di atasnya." },
  { id: 16, name: "Es Susu Gula Aren", cat: "Minuman", price: 22000, img: "susu gula aren.jpg", rating: 4.5, pop: 74, featured: false, desc: "Cokelat pekat dingin dengan whipped cream di atasnya." }
];

const VOUCHERS = {
  OVENA10: { type: "percent", value: 10, min: 0,      label: "Diskon 10%" },
  HEMAT20: { type: "percent", value: 20, min: 100000, label: "Diskon 20% (min. belanja Rp100.000)" },
  GRATISONGKIR: { type: "ship", value: 0, min: 50000, label: "Gratis ongkir (min. belanja Rp50.000)" }
};

const DELIVERY_FEE = 10000;

</script>
<script>
/* ===== Ovena Bakery - main.js (vanilla JS) ===== */
(function () {
  'use strict';

  /* ---------- Helpers ---------- */
  const $  = (s, r = document) => r.querySelector(s);
  const $$ = (s, r = document) => [...r.querySelectorAll(s)];
  const rp = n => 'Rp' + Math.round(n).toLocaleString('id-ID');
  const esc = s => String(s).replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
  const load = (k, d) => { try { const v = JSON.parse(localStorage.getItem(k)); return v === null || v === undefined ? d : v; } catch (e) { return d; } };
  const save = (k, v) => { try { localStorage.setItem(k, JSON.stringify(v)); } catch (e) { /* storage penuh/diblokir */ } };
  const byId = id => PRODUCTS.find(p => p.id === Number(id));
  const pic = p => `<img src="${p.img}" alt="${esc(p.name)}" loading="lazy" onerror="imgFail(this)">`;
  window.imgFail = img => { const s = document.createElement('span'); s.className = 'ph'; s.textContent = img.alt; img.replaceWith(s); };
  const stars = n => '★'.repeat(Math.round(n)) + '☆'.repeat(5 - Math.round(n));

  /* ---------- Auth (tanpa backend: localStorage) ---------- */
  const getUsers = () => load('ovena-users', []);
  const getUser = () => { const e = load('ovena-session', null); return e ? getUsers().find(u => u.email === e) || null : null; };

  /* ---------- Layout bersama (header, footer, modal, toast) ---------- */
  const NAV = [
    ['#index', 'Beranda'], ['#menu', 'Menu'], ['#tentang', 'Tentang'],
    ['#ulasan', 'Ulasan'], ['#kontak', 'Kontak']
  ];

  function renderLayout() {
    const cur = location.hash || '#index';
    const user = getUser();
    const header = $('#siteHeader');
    if (header) {
      header.innerHTML = `
        <div class="container nav">
          <a href="#index" class="brand">Ovena</a>
          <nav id="nav" aria-label="Navigasi utama">
            ${NAV.map(([h, t]) => `<a href="${h}" class="${h === cur ? 'active' : ''}">${t}</a>`).join('')}
            <a href="#keranjang" class="${cur === '#keranjang' ? 'active' : ''}">Keranjang <span class="badge" id="cartCount">0</span></a>
            <a href="#akun" class="${cur === '#akun' ? 'active' : ''}">${user ? '' + esc(user.name.split(' ')[0]) : 'Masuk'}</a>
          </nav>
          <button class="theme-btn" id="themeBtn" aria-label="Ganti tema" title="Ganti tema">Mode Gelap</button>
          <button class="nav-toggle" id="navToggle" aria-label="Buka menu"></button>
        </div>`;
    }
    const footer = $('#siteFooter');
    if (footer) {
      footer.innerHTML = `
        <div class="container">
          <p><b>Ovena Bakery</b> — Roti hangat, hari yang hangat.</p>
          <p>Jl. Roti Manis No. 12, Jakarta · Buka setiap hari 07.00–22.00 WIB</p>
          <p style="margin-top:8px;font-size:.85rem">© ${new Date().getFullYear()} Ovena Bakery · Proyek UAS Pemrograman Web</p>
        </div>`;
    }
    document.body.insertAdjacentHTML('beforeend', `
      <div class="modal" id="modal" role="dialog" aria-modal="true">
        <div class="modal-box"><button class="modal-close" id="modalClose" aria-label="Tutup">&times;</button><div id="modalBody"></div></div>
      </div>
      <div class="toast" id="toast" role="status"></div>`);
  }

  /* ---------- Toast & Modal ---------- */
  let toastTimer;
  function toast(msg) {
    const t = $('#toast'); if (!t) return;
    t.textContent = msg; t.classList.add('show');
    clearTimeout(toastTimer); toastTimer = setTimeout(() => t.classList.remove('show'), 2200);
  }
  function openModal(html) { $('#modalBody').innerHTML = html; $('#modal').classList.add('open'); }
  function closeModal() { $('#modal').classList.remove('open'); }

  //---------- Tema gelap/terang ---------- //
  function applyTheme(t) {
    document.documentElement.setAttribute('data-theme', t);
    const b = $('#themeBtn'); if (b) b.textContent = t === 'dark' ? 'Mode Terang' : 'Mode Gelap';
  }
  function initTheme() {
    const saved = load('ovena-theme', null) || (window.matchMedia && matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
    applyTheme(saved);
    $('#themeBtn').addEventListener('click', () => {
      const next = document.documentElement.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
      applyTheme(next); save('ovena-theme', next);
    });
    $('#navToggle').addEventListener('click', () => $('#nav').classList.toggle('open'));
  }

  /* ---------- Keranjang ---------- */
  const getCart = () => load('ovena-cart', {});
  function setCart(c) { save('ovena-cart', c); updateBadge(); }
  function updateBadge() {
    const n = Object.values(getCart()).reduce((a, b) => a + b, 0);
    const el = $('#cartCount'); if (el) el.textContent = n;
  }
  function addToCart(id, qty = 1) {
    const c = getCart(); c[id] = (c[id] || 0) + qty; setCart(c);
    toast('✓ ' + byId(id).name + ' ditambahkan ke keranjang');
  }

  /* ---------- Kartu produk ---------- */
  function productCard(p) {
    return `
      <article class="product reveal">
        <div class="thumb">${pic(p)}</div>
        <div class="body">
          <span class="cat">${esc(p.cat)}</span>
          <h3>${esc(p.name)}</h3>
          <div class="stars" aria-label="Rating ${p.rating}">${stars(p.rating)} <small style="color:var(--muted)">${p.rating}</small></div>
          <div class="price">${rp(p.price)}</div>
          <div class="actions">
            <button class="btn btn-outline btn-sm" data-detail="${p.id}">Detail</button>
            <button class="btn btn-sm" data-add="${p.id}">+ Keranjang</button>
          </div>
        </div>
      </article>`;
  }
  function showDetail(id) {
    const p = byId(id);
    openModal(`
      <div class="big">${pic(p)}</div>
      <h2>${esc(p.name)}</h2>
      <p class="hint">${esc(p.cat)} · <span class="stars">${stars(p.rating)}</span> ${p.rating}</p>
      <p style="margin:12px 0">${esc(p.desc)}</p>
      <p class="price" style="font-size:1.4rem;font-weight:700;color:var(--primary);margin-bottom:14px">${rp(p.price)}</p>
      <button class="btn" data-add="${p.id}">+ Tambah ke Keranjang</button>`);
  }

  /* ---------- Scroll reveal ---------- */
  function initReveal() {
    const els = $$('.reveal:not(.visible)');
    if (!('IntersectionObserver' in window)) { els.forEach(e => e.classList.add('visible')); return; }
    const io = new IntersectionObserver(entries => {
      entries.forEach(en => { if (en.isIntersecting) { en.target.classList.add('visible'); io.unobserve(en.target); } });
    }, { threshold: 0.12 });
    els.forEach(e => io.observe(e));
  }

  /* ---------- Form helpers ---------- */
  function setError(input, msg) {
    const f = input.closest('.field'); if (!f) return !msg;
    f.classList.toggle('invalid', !!msg);
    const m = $('.error-msg', f); if (m) m.textContent = msg || '';
    return !msg;
  }
  const emailOk = v => /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(v);

  /* =========================================================
     BERANDA
     ========================================================= */
  function initHome() {
    // Carousel
    const root = $('#carousel');
    if (root) {
      const items = PRODUCTS.filter(p => p.featured);
      const track = $('.track', root), dots = $('.dots', root);
      track.innerHTML = items.map(p => `
        <div class="slide">
          <div class="emoji">${pic(p)}</div>
          <div><h3>${esc(p.name)}</h3><p>${esc(p.desc)}</p>
          <div class="price">${rp(p.price)}</div>
          <button class="btn btn-sm" data-add="${p.id}">+ Keranjang</button></div>
        </div>`).join('');
      dots.innerHTML = items.map((_, i) => `<button class="dot" data-i="${i}" aria-label="Slide ${i + 1}"></button>`).join('');
      let i = 0, timer;
      const go = n => {
        i = (n + items.length) % items.length;
        track.style.transform = `translateX(-${i * 100}%)`;
        $$('.dot', dots).forEach((d, k) => d.classList.toggle('active', k === i));
      };
      const play = () => { clearInterval(timer); timer = setInterval(() => go(i + 1), 4000); };
      $('.prev', root).addEventListener('click', () => { go(i - 1); play(); });
      $('.next', root).addEventListener('click', () => { go(i + 1); play(); });
      dots.addEventListener('click', e => { const d = e.target.closest('.dot'); if (d) { go(+d.dataset.i); play(); } });
      root.addEventListener('mouseenter', () => clearInterval(timer));
      root.addEventListener('mouseleave', play);
      go(0); play();
    }

    // Countdown promo: berakhir Minggu terdekat pukul 23:59:59
    const cd = $('#countdown');
    if (cd) {
      const end = new Date(); end.setDate(end.getDate() + ((7 - end.getDay()) % 7)); end.setHours(23, 59, 59, 0);
      if (end < new Date()) end.setDate(end.getDate() + 7);
      const pad = n => String(n).padStart(2, '0');
      const tick = () => {
        let s = Math.max(0, Math.floor((end - new Date()) / 1000));
        const d = Math.floor(s / 86400); s %= 86400;
        const h = Math.floor(s / 3600); s %= 3600;
        const m = Math.floor(s / 60); s %= 60;
        cd.innerHTML = [[d, 'Hari'], [h, 'Jam'], [m, 'Menit'], [s, 'Detik']]
          .map(([v, l]) => `<div class="cd-box"><b>${pad(v)}</b><span>${l}</span></div>`).join('');
      };
      tick(); setInterval(tick, 1000);
    }

    // Produk terlaris
    const pop = $('#popular');
    if (pop) pop.innerHTML = [...PRODUCTS].sort((a, b) => b.pop - a.pop).slice(0, 4).map(productCard).join('');
  }

  /* =========================================================
     MENU: search, filter, sort
     ========================================================= */
  function initMenu() {
    const grid = $('#grid'); if (!grid) return;
    const cats = ['Semua', ...new Set(PRODUCTS.map(p => p.cat))];
    let cat = 'Semua';
    const chips = $('#chips');
    chips.innerHTML = cats.map(c => `<button class="chip ${c === 'Semua' ? 'active' : ''}" data-cat="${c}">${c}</button>`).join('');
    const render = () => {
      const q = $('#search').value.trim().toLowerCase(), sort = $('#sort').value;
      let list = PRODUCTS.filter(p => (cat === 'Semua' || p.cat === cat) && (p.name + ' ' + p.desc).toLowerCase().includes(q));
      const sorters = {
        pop: (a, b) => b.pop - a.pop, low: (a, b) => a.price - b.price, high: (a, b) => b.price - a.price,
        name: (a, b) => a.name.localeCompare(b.name), rating: (a, b) => b.rating - a.rating
      };
      list.sort(sorters[sort]);
      $('#count').textContent = `${list.length} produk ditemukan`;
      grid.innerHTML = list.length ? list.map(productCard).join('') : '<p class="empty" style="grid-column:1/-1">Tidak ada produk yang cocok. Coba kata kunci lain.</p>';
      initReveal();
    };
    chips.addEventListener('click', e => {
      const b = e.target.closest('.chip'); if (!b) return;
      cat = b.dataset.cat; $$('.chip', chips).forEach(c => c.classList.toggle('active', c === b)); render();
    });
    $('#search').addEventListener('input', render);
    $('#sort').addEventListener('change', render);
    render();
  }

  
     //KERANJANG
    
  const cartState = { voucher: null };
  function calcTotals() {
    const cart = getCart();
    const subtotal = Object.entries(cart).reduce((s, [id, q]) => s + byId(id).price * q, 0);
    const delivery = ($('input[name="delivery"]:checked') || {}).value === 'delivery';
    let discount = 0, shipFee = delivery ? DELIVERY_FEE : 0;
    const v = cartState.voucher && VOUCHERS[cartState.voucher];
    if (v && subtotal >= v.min) {
      if (v.type === 'percent') discount = subtotal * v.value / 100;
      if (v.type === 'ship') shipFee = 0;
    }
    return { subtotal, discount, shipFee, total: subtotal - discount + shipFee };
  }
  function initCart() {
    const list = $('#cartList'); if (!list) return;
    const render = () => {
      const cart = getCart(), ids = Object.keys(cart);
      list.innerHTML = ids.length ? ids.map(id => {
        const p = byId(id), q = cart[id];
        return `<div class="cart-item">
          <div class="em" style="font-size:2.4rem">${pic(p)}</div>
          <div><b>${esc(p.name)}</b><div class="hint">${rp(p.price)} / item</div>
            <div class="qty"><button data-dec="${id}" aria-label="Kurangi">−</button><b>${q}</b><button data-inc="${id}" aria-label="Tambah">+</button></div></div>
          <div style="text-align:right"><b>${rp(p.price * q)}</b><br><button class="btn btn-sm btn-danger" data-del="${id}" style="margin-top:6px">Hapus</button></div>
        </div>`;
      }).join('') : '<p class="empty">Keranjang masih kosong.<br><a class="btn btn-sm" href="#menu" style="margin-top:12px">Lihat Menu</a></p>';
      const t = calcTotals();
      $('#sumSub').textContent = rp(t.subtotal);
      $('#sumDisc').textContent = '- ' + rp(t.discount);
      $('#sumShip').textContent = rp(t.shipFee);
      $('#sumTotal').textContent = rp(t.total);
      $('#checkoutBtn').disabled = !ids.length;
      $('#checkoutBtn').style.opacity = ids.length ? 1 : .5;
    };
    list.addEventListener('click', e => {
      const c = getCart();
      const inc = e.target.closest('[data-inc]'), dec = e.target.closest('[data-dec]'), del = e.target.closest('[data-del]');
      if (inc) c[inc.dataset.inc]++;
      if (dec) { c[dec.dataset.dec]--; if (c[dec.dataset.dec] <= 0) delete c[dec.dataset.dec]; }
      if (del) delete c[del.dataset.del];
      if (inc || dec || del) { setCart(c); render(); }
    });
    $$('input[name="delivery"]').forEach(r => r.addEventListener('change', render));
    $('#voucherBtn').addEventListener('click', () => {
      const code = $('#voucher').value.trim().toUpperCase(), msg = $('#voucherMsg');
      const t = calcTotals();
      if (!code) { msg.textContent = 'Masukkan kode voucher.'; msg.className = 'hint bad'; return; }
      const v = VOUCHERS[code];
      if (!v) { cartState.voucher = null; msg.textContent = 'Kode voucher tidak valid.'; msg.className = 'hint bad'; }
      else if (t.subtotal < v.min) { cartState.voucher = null; msg.textContent = 'Belum memenuhi syarat: ' + v.label; msg.className = 'hint bad'; }
      else { cartState.voucher = code; msg.textContent = '✓ Voucher dipakai: ' + v.label; msg.className = 'hint ok'; }
      render();
    });
    $('#checkoutBtn').addEventListener('click', () => {
      const user = getUser();
      if (!user) { toast('Silakan masuk dulu untuk checkout'); setTimeout(() => location.href = '#akun', 1200); return; }
      const cart = getCart(), t = calcTotals();
      const order = {
        id: 'OV' + Date.now().toString().slice(-6), date: new Date().toLocaleString('id-ID'), email: user.email,
        items: Object.entries(cart).map(([id, q]) => ({ name: byId(id).name, qty: q, price: byId(id).price })),
        total: t.total
      };
      const orders = load('ovena-orders', []); orders.push(order); save('ovena-orders', orders);
      setCart({}); cartState.voucher = null; render();
      openModal(`<h2>Pesanan Diterima!</h2>
        <p style="margin:10px 0">Terima kasih, ${esc(user.name)}. Nomor pesanan <b>${order.id}</b>.</p>
        <p>Total pembayaran: <b>${rp(order.total)}</b></p>
        <a class="btn" href="#akun" style="margin-top:14px">Lihat Riwayat Pesanan</a>`);
    });
    render();
  }

  /* =========================================================
     TENTANG: tabs, accordion, status buka (jam real-time)
     ========================================================= */
  function initAbout() {
    const tabs = $('#tabs');
    if (tabs) tabs.addEventListener('click', e => {
      const b = e.target.closest('.tab-btn'); if (!b) return;
      $$('.tab-btn', tabs).forEach(x => x.classList.toggle('active', x === b));
      $$('.tab-panel', tabs.parentElement).forEach(p => p.classList.toggle('active', p.id === b.dataset.tab));
    });
    const acc = $('#accordion');
    if (acc) acc.addEventListener('click', e => {
      const h = e.target.closest('.acc-head'); if (!h) return;
      const item = h.parentElement, body = $('.acc-body', item), open = item.classList.contains('open');
      $$('.acc-item', acc).forEach(i => { i.classList.remove('open'); $('.acc-body', i).style.maxHeight = 0; });
      if (!open) { item.classList.add('open'); body.style.maxHeight = body.scrollHeight + 'px'; }
    });
    const clock = $('#clock');
    if (clock) {
      const tick = () => {
        const now = new Date(new Date().toLocaleString('en-US', { timeZone: 'Asia/Jakarta' }));
        const hh = now.getHours(), isOpen = hh >= 7 && hh < 21;
        clock.textContent = now.toLocaleTimeString('id-ID', { hour12: false }).replace(/\./g, ':') + ' WIB';
        const s = $('#openStatus');
        s.textContent = isOpen ? 'Buka sekarang' : 'Tutup (buka 07.00)';
        s.className = 'status-pill ' + (isOpen ? 'open' : 'closed');
      };
      tick(); setInterval(tick, 1000);
    }
  }

  /* =========================================================
     ULASAN: rating bintang + form review + grafik
     ========================================================= */
  function initReviews() {
    const form = $('#reviewForm'); if (!form) return;
    const seed = [
      { name: 'Mendes', rating: 5, text: 'Matcha-nya juara sihh! Nyegerin banget dan wangi.', date: '01/12/2026' },
      { name: 'Jihan', rating: 5, text: 'Nastarnya bikin nagih polll, pasti selalu repeat order.', date: '28/11/2026' },
      { name: 'Naca', rating: 4, text: 'Bolu kejunya empuk banget, pengirimannya juga cepat. Tambah varian lagi ya!', date: '20/11/2026' },
      { name: 'Gendis', rating: 4, text: 'Brownis coklatnya pas, cocok banget dimakan bareng es capuccinonya.', date: '25/11/2026' },
      { name: 'Rae', rating: 4, text: 'Enak, cocok sharing sharing ke pacar buat bingkisan <3.', date: '28/11/2026' }
    ];
    let reviews = load('ovena-reviews', null); if (!reviews) { reviews = seed; save('ovena-reviews', reviews); }
    let rating = 0;
    const starBox = $('#starInput');
    starBox.innerHTML = [1, 2, 3, 4, 5].map(n => `<span data-n="${n}" role="button" aria-label="${n} bintang">★</span>`).join('');
    const paint = n => $$('span', starBox).forEach(s => s.classList.toggle('on', +s.dataset.n <= n));
    starBox.addEventListener('mouseover', e => { const s = e.target.closest('span'); if (s) paint(+s.dataset.n); });
    starBox.addEventListener('mouseleave', () => paint(rating));
    starBox.addEventListener('click', e => { const s = e.target.closest('span'); if (s) { rating = +s.dataset.n; paint(rating); $('#ratingErr').textContent = ''; } });
    const user = getUser(); if (user) $('#rvName').value = user.name;

    const render = () => {
      const n = reviews.length, avg = n ? reviews.reduce((a, r) => a + r.rating, 0) / n : 0;
      $('#avg').textContent = avg.toFixed(1);
      $('#avgStars').textContent = stars(avg);
      $('#total').textContent = n + ' ulasan';
      $('#bars').innerHTML = [5, 4, 3, 2, 1].map(s => {
        const c = reviews.filter(r => r.rating === s).length;
        return `<div class="bar-row"><span>${s} ★</span><div class="bar"><i style="width:${n ? c / n * 100 : 0}%"></i></div><span>${c}</span></div>`;
      }).join('');
      $('#reviewList').innerHTML = [...reviews].reverse().map(r => `
        <div class="review"><b>${esc(r.name)}</b> <span class="stars">${stars(r.rating)}</span>
        <small class="hint"> · ${esc(r.date)}</small><p>${esc(r.text)}</p></div>`).join('');
    };
    form.addEventListener('submit', e => {
      e.preventDefault();
      const name = $('#rvName'), text = $('#rvText');
      let ok = true;
      ok = setError(name, name.value.trim().length < 2 ? 'Nama minimal 2 karakter.' : '') && ok;
      ok = setError(text, text.value.trim().length < 10 ? 'Ulasan minimal 10 karakter.' : '') && ok;
      if (!rating) { $('#ratingErr').textContent = 'Pilih jumlah bintang dulu.'; ok = false; }
      if (!ok) return;
      reviews.push({ name: name.value.trim(), rating, text: text.value.trim(), date: new Date().toLocaleDateString('id-ID') });
      save('ovena-reviews', reviews); render(); form.reset(); rating = 0; paint(0);
      if (user) name.value = user.name;
      toast('Terima kasih atas ulasan Anda!');
    });
    render();
  }

  /* =========================================================
     KONTAK: validasi form + kalkulator kue custom
     ========================================================= */
  function initContact() {
    const form = $('#contactForm');
    if (form) {
      const rules = {
        cName: v => v.trim().length < 3 ? 'Nama minimal 3 karakter.' : '',
        cEmail: v => !v.trim() ? 'Email wajib diisi.' : (!emailOk(v.trim()) ? 'Format email tidak valid (contoh: nama@email.com).' : ''),
        cPhone: v => !/^(\+62|62|0)8[0-9]{8,11}$/.test(v.replace(/[\s-]/g, '')) ? 'Nomor HP tidak valid (contoh: 081234567890).' : '',
        cTopic: v => !v ? 'Pilih topik pesan.' : '',
        cMsg: v => v.trim().length < 15 ? 'Pesan minimal 15 karakter.' : ''
      };
      Object.keys(rules).forEach(id => {
        const el = $('#' + id);
        el.addEventListener('blur', () => setError(el, rules[id](el.value)));
        el.addEventListener('input', () => { if (el.closest('.field').classList.contains('invalid')) setError(el, rules[id](el.value)); });
      });
      const msg = $('#cMsg'), counter = $('#msgCount');
      msg.addEventListener('input', () => counter.textContent = msg.value.length + ' karakter');
      form.addEventListener('submit', e => {
        e.preventDefault();
        let ok = true;
        Object.keys(rules).forEach(id => { const el = $('#' + id); ok = setError(el, rules[id](el.value)) && ok; });
        if (!ok) { toast('Periksa kembali isian yang berwarna merah'); return; }
        const msgs = load('ovena-messages', []);
        msgs.push({ name: $('#cName').value.trim(), email: $('#cEmail').value.trim(), topic: $('#cTopic').value, message: msg.value.trim(), date: new Date().toLocaleString('id-ID') });
        save('ovena-messages', msgs);
        openModal(`<h2>Pesan Terkirim!</h2><p style="margin-top:8px">Terima kasih, ${esc($('#cName').value.trim())}. Tim Ovena akan membalas secepatnya.</p>`);
        form.reset(); counter.textContent = '0 karakter';
      });
    }

    // Kalkulator kue custom
    const calc = $('#calcForm');
    if (calc) {
      const dateEl = $('#kDate');
      const min = new Date(); min.setDate(min.getDate() + 1); dateEl.min = min.toISOString().slice(0, 10);
      const update = () => {
        const base = +$('#kSize').value, flavor = +$('#kFlavor').value;
        const tops = $$('input[name="top"]:checked').reduce((s, c) => s + +c.value, 0);
        const text = $('#kText').checked ? 15000 : 0, qty = Math.max(1, +$('#kQty').value || 1);
        let per = base + flavor + tops + text, rush = 0, note = '';
        if (dateEl.value) {
          const days = Math.ceil((new Date(dateEl.value) - new Date()) / 86400000);
          if (days < 3) { rush = per * qty * 0.25; note = `Pesanan kurang dari 3 hari: biaya kilat 25% (${rp(rush)}).`; }
          else note = 'Waktu pengerjaan cukup, tanpa biaya kilat. ✓';
        } else note = 'Pilih tanggal ambil untuk menghitung biaya kilat.';
        $('#kPer').textContent = rp(per);
        $('#kRush').textContent = rp(rush);
        $('#kTotal').textContent = rp(per * qty + rush);
        $('#kNote').textContent = note;
      };
      calc.addEventListener('input', update); calc.addEventListener('change', update);
      update();
    }
  }

  /* =========================================================
     AKUN: registrasi, login, logout, riwayat pesanan
     ========================================================= */
  function initAccount() {
    const box = $('#accountBox'); if (!box) return;
    const render = () => {
      const user = getUser();
      $('#authView').style.display = user ? 'none' : 'block';
      $('#profileView').style.display = user ? 'block' : 'none';
      if (!user) return;
      $('#welcome').textContent = 'Halo, ' + user.name + '!';
      $('#profileEmail').textContent = user.email;
      const orders = load('ovena-orders', []).filter(o => o.email === user.email).reverse();
      $('#orders').innerHTML = orders.length ? orders.map(o => `
        <div class="review"><b>#${o.id}</b> <small class="hint">· ${esc(o.date)}</small>
          <p>${o.items.map(i => `${esc(i.name)} ×${i.qty}`).join(', ')}</p><b>${rp(o.total)}</b></div>`).join('')
        : '<p class="empty">Belum ada pesanan. <a href="#menu" style="color:var(--primary);font-weight:600">Pesan sekarang →</a></p>';
    };
    // pindah tab login/register
    $$('.tab-btn', box).forEach(b => b.addEventListener('click', () => {
      $$('.tab-btn', box).forEach(x => x.classList.toggle('active', x === b));
      $$('.tab-panel', box).forEach(p => p.classList.toggle('active', p.id === b.dataset.tab));
    }));

    $('#registerForm').addEventListener('submit', e => {
      e.preventDefault();
      const n = $('#rName'), em = $('#rEmail'), pw = $('#rPass'), pw2 = $('#rPass2');
      const exists = getUsers().some(u => u.email === em.value.trim().toLowerCase());
      let ok = true;
      ok = setError(n, n.value.trim().length < 3 ? 'Nama minimal 3 karakter.' : '') && ok;
      ok = setError(em, !emailOk(em.value.trim()) ? 'Format email tidak valid.' : (exists ? 'Email sudah terdaftar.' : '')) && ok;
      ok = setError(pw, pw.value.length < 6 || !/\d/.test(pw.value) ? 'Password minimal 6 karakter dan mengandung angka.' : '') && ok;
      ok = setError(pw2, pw2.value !== pw.value ? 'Konfirmasi password tidak sama.' : '') && ok;
      if (!ok) return;
      const users = getUsers();
      users.push({ name: n.value.trim(), email: em.value.trim().toLowerCase(), pass: btoa(pw.value) });
      save('ovena-users', users); save('ovena-session', em.value.trim().toLowerCase());
      toast('Registrasi berhasil, selamat datang!'); setTimeout(() => location.reload(), 900);
    });

    $('#loginForm').addEventListener('submit', e => {
      e.preventDefault();
      const em = $('#lEmail'), pw = $('#lPass');
      const u = getUsers().find(x => x.email === em.value.trim().toLowerCase());
      let ok = true;
      ok = setError(em, !emailOk(em.value.trim()) ? 'Format email tidak valid.' : (!u ? 'Email belum terdaftar.' : '')) && ok;
      if (u) ok = setError(pw, u.pass !== btoa(pw.value) ? 'Password salah.' : '') && ok;
      else ok = setError(pw, !pw.value ? 'Password wajib diisi.' : '') && ok;
      if (!ok) return;
      save('ovena-session', u.email); toast('Berhasil masuk'); setTimeout(() => location.reload(), 700);
    });

    $('#logoutBtn').addEventListener('click', () => { localStorage.removeItem('ovena-session'); toast('Anda telah keluar'); setTimeout(() => location.reload(), 700); });
    render();
  }

  /* ---------- Event global ---------- */
  document.addEventListener('click', e => {
    const add = e.target.closest('[data-add]'); if (add) { addToCart(add.dataset.add); return; }
    const det = e.target.closest('[data-detail]'); if (det) { showDetail(det.dataset.detail); return; }
    if (e.target.id === 'modal' || e.target.id === 'modalClose') closeModal();
  });
  document.addEventListener('keydown', e => { if (e.key === 'Escape') closeModal(); });

  /* ---------- Start ---------- */
  document.addEventListener('DOMContentLoaded', () => {
    renderLayout(); initTheme(); updateBadge();
    initHome(); initMenu(); initCart(); initAbout(); initReviews(); initContact(); initAccount();
    initReveal();
    const ROUTES = ['index', 'menu', 'keranjang', 'tentang', 'ulasan', 'kontak', 'akun'];
    const route = () => {
      const h = (location.hash || '#index').slice(1), id = ROUTES.includes(h) ? h : 'index';
      $$('.page').forEach(p => p.classList.toggle('active', p.id === 'page-' + id));
      $$('#nav a').forEach(a => a.classList.toggle('active', a.getAttribute('href') === '#' + id));
      $('#nav').classList.remove('open'); closeModal(); window.scrollTo(0, 0);
      setTimeout(initReveal, 50);
    };
    window.addEventListener('hashchange', route); route();
  });
})();

</script>
</body>
</html>

// Kelompok 1 Ovena Toko Roti:
1. Nur Ramanda Purnama_2606866110
2. ⁠Siti Jihan Naila Wiguna_2606891825
3. Khalika gendis.f_2606890601
4. Neva Zefanya Putri_2606891314
5. ⁠Nadine Rachma Putri Elponso_2606865556
6. Raisya Kayla Dizara_2606866451

Tema yang dipilih
Toko roti dan kue bakery bernama Ovena.

Gambaran project
Ovena adalah website toko roti dengan 7 halaman yang saling terhubung dari; Beranda, Menu, Keranjang, Tentang, Ulasan, Kontak, dan Akun. Pengunjung bisa:
- melihat dan mencari menu,
- memasukkan produk ke keranjang dan checkout,
- mendaftar dan masuk akun,
- memberi ulasan dengan rating bintang,
- menghubungi toko,
- menghitung estimasi harga kue custom.

Alasan memilih tema
Tema toko roti ini bisa dekat dengan kehidupan sehari-hari. Selain itu, tema ini cocok untuk fitur interaktif seperti katalog produk, keranjang belanja, dan kalkulator harga, serta tampilannya mudah dibuat konsisten dengan warna cokelat hangat dan foto produk.

Masalah yang ingin diselesaikan
- Pelanggan sulit melihat menu dan harga tanpa datang ke toko.
- Pemesanan kue custom sering membingungkan karena harganya tidak jelas di awal. Kalkulator di website membantu memberi estimasi.
- Toko kecil membutuhkan etalase online sederhana yang menampilkan menu, jam buka, promo, dan ulasan pelanggan.

Cara pembuatan project
1. Menentukan tema, nama toko, dan palet warna cokelat–oranye.
2. Merancang 7 halaman dan alur navigasinya.
3. Membuat struktur HTML tiap halaman.
4. Menata tampilan dengan CSS (CSS variables, grid, flexbox, responsif untuk HP).
5. Menulis JavaScript murni: data produk di `data.js` dan seluruh logika interaktif di `main.js`.
6. Menyiapkan foto produk di folder `images/`.
7. Menguji semua fitur di browser, lalu mengunggah ke akun GitHub.

Fitur dan tools yang digunakan;
1. Fitur:
- Dark/light mode yang tersimpan
- Carousel otomatis
- Modal detail produk
- Tabs dan accordion FAQ
- Animasi saat scroll
- Search, filter kategori, dan sort produk
- Keranjang (tambah/kurang/hapus, hitung total), voucher, dan pilihan ongkir
- Kalkulator harga kue custom
- Validasi form dengan pesan error yang jelas
- Registrasi, login, logout, dan riwayat pesanan (disimpan di localStorage)
- Countdown promo dan jam real-time dengan status buka/tutup
- Rating bintang, form ulasan, dan grafik distribusi rating
2. Tools:** HTML5, CSS3, JavaScript murni (vanilla JS), localStorage, Google Fonts (Playfair Display dan Poppins), Visual Studio Code, serta Git dan GitHub.

Cara menjalankan website
1. Unduh atau clone repository ini.
2. Buka file `index.html` langsung di browser (Chrome, Edge, atau Firefox). Tidak perlu server atau instalasi.
3. Link demo (kalau di-deploy): isi dengan link GitHub Pages kelompok.

Kode voucher yang bisa dicoba: `OVENA10`, `HEMAT20` (minimal belanja Rp100.000), dan `GRATISONGKIR` (minimal belanja Rp50.000). //
