<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IDHUB STORE 🎮</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
 font-family:Arial,sans-serif;
 background:#0b0812;
 color:white;
}
header{
 background:#171020;
 padding:18px 6%;
 display:flex;
 justify-content:space-between;
 align-items:center;
 flex-wrap:wrap;
 gap:15px;
 border-bottom:1px solid #663c91;
 position:sticky;
 top:0;
 z-index:10;
}
.logo{font-size:23px;font-weight:bold}
.logo span{color:#b66aff}
nav{display:flex;gap:20px}
nav a{color:white;text-decoration:none;font-size:14px}
nav a:hover{color:#c58aff}
button{
 border:0;
 background:#923ee5;
 color:white;
 padding:11px 17px;
 border-radius:8px;
 cursor:pointer;
 transition:.25s;
}
button:hover{background:#b66aff;transform:scale(1.03)}
button:disabled{
 opacity:.45;
 cursor:not-allowed;
 transform:none;
}
.hero{
 padding:65px 8%;
 min-height:370px;
 display:flex;
 align-items:center;
 justify-content:space-between;
 gap:24px;
 background:linear-gradient(120deg,#180d27,#3a1557);
}
.hero h1{font-size:45px;line-height:1.3}
.hero h1 span{color:#c58aff}
.hero p{color:#c8b7d6;margin:15px 0 22px;line-height:1.8}
.hero-art{
 font-size:130px;
 animation:float 3s ease-in-out infinite;
}
@keyframes float{
 0%,100%{transform:translateY(0)}
 50%{transform:translateY(-18px)}
}
section{
 padding:45px 7%;
 scroll-margin-top:88px;
}
h2{margin-bottom:22px}
.categories{
 display:grid;
 grid-template-columns:repeat(4,1fr);
 gap:15px;
}
.cat{
 background:#21152e;
 border:1px solid #50306b;
 padding:23px 10px;
 text-align:center;
 border-radius:12px;
 cursor:pointer;
 transition:.3s;
}
.cat:hover,.cat.active{
 border-color:#c17aff;
 background:#2b193d;
 transform:translateY(-5px);
}
.search{
 width:100%;
 padding:14px;
 background:#1c1426;
 border:1px solid #623b82;
 border-radius:9px;
 color:white;
 margin-bottom:25px;
 outline:none;
}
.search:focus{border-color:#c58aff}
.products{
 display:grid;
 grid-template-columns:repeat(4,1fr);
 gap:18px;
}
.card{
 background:#1b1326;
 border:1px solid #42275a;
 border-radius:13px;
 overflow:hidden;
 display:flex;
 flex-direction:column;
 transition:.3s;
}
.card:hover{
 transform:translateY(-7px);
 border-color:#b66aff;
 box-shadow:0 10px 30px #9d4de533;
}
.img{
 height:150px;
 display:grid;
 place-items:center;
 font-size:65px;
 background:linear-gradient(135deg,#482267,#191021);
}
.info{
 padding:15px;
 display:flex;
 flex-direction:column;
 flex:1;
}
.info h3{font-size:16px;margin-bottom:8px}
.info p{color:#aaa;font-size:13px;margin-bottom:10px}
.price{color:#c58aff;font-size:20px;margin-top:auto;margin-bottom:12px}
footer{
 background:#171020;
 padding:35px;
 text-align:center;
 color:#a99ab7;
}
footer a{color:#c58aff}
.modal{
 display:none;
 position:fixed;
 inset:0;
 background:#000b;
 align-items:center;
 justify-content:center;
 padding:20px;
 z-index:20;
}
.modal.open{display:flex}
.modal-box{
 background:#21152e;
 padding:25px;
 width:440px;
 max-width:100%;
 max-height:85vh;
 overflow-y:auto;
 border:1px solid #75469a;
 border-radius:15px;
}
.modal-head{
 display:flex;
 justify-content:space-between;
 align-items:center;
 margin-bottom:15px;
}
.modal-head h2{margin:0}
.close{background:#4a2c61;padding:8px 12px}
.cart-row{
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:10px;
 padding:10px 0;
 border-bottom:1px solid #39234d;
}
.cart-actions{display:flex;align-items:center;gap:6px}
.qty-btn{padding:5px 10px;font-size:13px}
.remove-btn{background:#7a2648;padding:6px 10px;font-size:12px}
.modal-footer{
 display:flex;
 flex-direction:column;
 gap:10px;
 margin-top:16px;
}
.copy-btn{
 width:100%;
 background:#6d28d9;
 border:1px solid #a855f7;
 font-weight:bold;
}
.fb-link{
 display:block;
 text-align:center;
 background:#1877f2;
 color:white;
 text-decoration:none;
 padding:11px 17px;
 border-radius:8px;
 font-size:14px;
 transition:.25s;
}
.fb-link:hover{background:#3b82f6}
.empty{
 text-align:center;
 padding:30px;
 color:#aaa;
 grid-column:1/-1;
}
.toast{
 position:fixed;
 bottom:24px;
 right:24px;
 background:#2d1842;
 border:1px solid #b66aff;
 color:white;
 padding:12px 18px;
 border-radius:10px;
 opacity:0;
 pointer-events:none;
 transform:translateY(10px);
 transition:.25s;
 z-index:30;
}
.toast.show{opacity:1;transform:translateY(0)}
@media(max-width:750px){
 .products{grid-template-columns:repeat(2,1fr)}
 .categories{grid-template-columns:repeat(2,1fr)}
 .hero{flex-direction:column;text-align:center}
 .hero h1{font-size:34px}
 .hero-art{font-size:75px}
 nav{width:100%;justify-content:center}
}
@media(max-width:400px){
 .products{grid-template-columns:1fr}
}
</style>
</head>

<body>

<header>
 <div class="logo">🎮 IDHUB <span>STORE</span></div>
 <nav>
  <a href="#home">หน้าแรก</a>
  <a href="#categories">หมวดหมู่</a>
  <a href="#products">สินค้า</a>
 </nav>
 <button type="button" onclick="showCart()">
  🛒 ตะกร้า <span id="count">0</span>
 </button>
</header>

<div class="hero" id="home">
 <div>
  <h1>ตลาดไอดีเกม<br><span>ครบ จบ ในที่เดียว</span></h1>
  <p>เลือกซื้อไอดีเกมที่คุณชื่นชอบ<br>ราคาคุ้มค่า สะดวก รวดเร็ว</p>
  <button type="button" onclick="document.getElementById('products').scrollIntoView({behavior:'smooth'})">
   เลือกซื้อสินค้า ↗
  </button>
 </div>
 <div class="hero-art">🎮</div>
</div>

<section id="categories">
 <h2>หมวดหมู่เกม</h2>
 <div class="categories">
  <div class="cat" data-game="Free Fire" onclick="filterGame('Free Fire')">🔥<br>FREE FIRE</div>
  <div class="cat" data-game="Roblox" onclick="filterGame('Roblox')">🟥<br>ROBLOX</div>
  <div class="cat" data-game="Blox Fruits" onclick="filterGame('Blox Fruits')">🍍<br>BLOX FRUITS</div>
  <div class="cat active" data-game="all" onclick="filterGame('all')">🎮<br>ทั้งหมด</div>
 </div>
</section>

<section id="products">
 <h2>สินค้าแนะนำ</h2>
 <input class="search" id="search" placeholder="🔍 ค้นหาชื่อไอดีหรือเกม..." oninput="render()">
 <div class="products" id="productList"></div>
</section>

<footer>
 <h2>IDHUB STORE 🎮</h2>
 <p>GAME ACCOUNT MARKET</p>
 <br>
 <a href="https://www.facebook.com/share/1GYkXZcb3u/" target="_blank" rel="noopener noreferrer">
  ติดต่อ Facebook ↗
 </a>
 <p style="margin-top:15px">© 2026 IDHUB STORE</p>
</footer>

<div class="modal" id="cartModal" onclick="if(event.target===this)closeCart()">
 <div class="modal-box">
  <div class="modal-head">
   <h2>🛒 ตะกร้าสินค้า</h2>
   <button type="button" class="close" onclick="closeCart()">✖</button>
  </div>
  <div id="cartItems"></div>
  <h3 id="total" style="margin-top:16px">รวม 0 บาท</h3>
  <div class="modal-footer">
   <button type="button" class="copy-btn" id="copyOrderBtn" onclick="copyOrderSummary()">
    📋 คัดลอกสรุปคำสั่งซื้อสำหรับแชท
   </button>
   <a class="fb-link" href="https://www.facebook.com/share/1GYkXZcb3u/" target="_blank" rel="noopener noreferrer">
    เปิด Facebook เพื่อส่งคำสั่งซื้อ ↗
   </a>
  </div>
 </div>
</div>

<div class="toast" id="toast"></div>

<script>
const STORAGE_KEY = "idhub_cart_v1";
const products = [
 {id:1,name:"ไอดี Free Fire แรร์",game:"Free Fire",price:250,icon:"🔥"},
 {id:2,name:"ไอดี Free Fire VIP",game:"Free Fire",price:500,icon:"👑"},
 {id:3,name:"ไอดี Free Fire สกินสวย",game:"Free Fire",price:199,icon:"💎"},
 {id:4,name:"ไอดี Roblox",game:"Roblox",price:150,icon:"🟥"},
 {id:5,name:"ไอดี Blox Fruits",game:"Blox Fruits",price:350,icon:"🍍"},
 {id:6,name:"ไอดี Blox Fruits VIP",game:"Blox Fruits",price:450,icon:"⚔️"},
 {id:7,name:"ไอดี Free Fire พิเศษ",game:"Free Fire",price:399,icon:"✨"},
 {id:8,name:"ไอดี Roblox VIP",game:"Roblox",price:299,icon:"⭐"}
];

let cart = loadCart();
let currentGame = "all";

function loadCart(){
 try{
  const raw = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
  return Array.isArray(raw) ? raw : [];
 }catch{
  return [];
 }
}

function saveCart(){
 localStorage.setItem(STORAGE_KEY, JSON.stringify(cart));
}

function showToast(msg){
 const el = document.getElementById("toast");
 el.textContent = msg;
 el.classList.add("show");
 clearTimeout(showToast._t);
 showToast._t = setTimeout(() => el.classList.remove("show"), 2000);
}

function render(){
 const q = document.getElementById("search").value.trim().toLowerCase();
 const list = products.filter(p =>
  (currentGame === "all" || p.game === currentGame) &&
  (p.name.toLowerCase().includes(q) || p.game.toLowerCase().includes(q))
 );

 document.getElementById("productList").innerHTML = list.length
  ? list.map(p => `
   <div class="card">
    <div class="img">${p.icon}</div>
    <div class="info">
     <h3>${p.name}</h3>
     <p>${p.game}</p>
     <div class="price">${p.price.toLocaleString()} บาท</div>
     <button type="button" onclick="addCart(${p.id})">เพิ่มลงตะกร้า</button>
    </div>
   </div>
  `).join("")
  : '<div class="empty">ไม่พบสินค้า</div>';
}

function filterGame(game){
 currentGame = game;
 document.querySelectorAll(".cat").forEach(el => {
  el.classList.toggle("active", el.dataset.game === game);
 });
 render();
 document.getElementById("products").scrollIntoView({behavior:"smooth"});
}

function addCart(id){
 const p = products.find(x => x.id === id);
 if(!p) return;
 const existing = cart.find(x => x.id === id);
 if(existing){
  existing.qty += 1;
 }else{
  cart.push({id:p.id,name:p.name,price:p.price,icon:p.icon,qty:1});
 }
 saveCart();
 updateCount();
 showToast("เพิ่มสินค้าในตะกร้าแล้ว!");
}

function changeQty(id, delta){
 const item = cart.find(x => x.id === id);
 if(!item) return;
 item.qty += delta;
 if(item.qty <= 0){
  cart = cart.filter(x => x.id !== id);
 }
 saveCart();
 updateCount();
 renderCart();
}

function removeCart(id){
 cart = cart.filter(x => x.id !== id);
 saveCart();
 updateCount();
 renderCart();
}

function updateCount(){
 const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
 document.getElementById("count").textContent = totalQty;
}

function renderCart(){
 const total = cart.reduce
