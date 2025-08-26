<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Sample Clothing Shop</title>
<meta name="description" content="Demo shopping site with products, cart, login (frontend only)">
<style>
  :root{
    --bg:#0f172a;         /* slate-900 */
    --card:#111827;       /* gray-900 */
    --muted:#94a3b8;      /* slate-400 */
    --text:#e5e7eb;       /* gray-200 */
    --brand:#22c55e;      /* green-500 */
    --brand-dark:#16a34a; /* green-600 */
    --danger:#ef4444;     /* red-500 */
    --ring: rgba(34,197,94,.35);
  }
  *{box-sizing:border-box}
  body{margin:0;background:linear-gradient(180deg,#0b1222 0%,#0f172a 100%);color:var(--text);font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,"Helvetica Neue",Arial,sans-serif}
  a{color:inherit;text-decoration:none}
  .container{max-width:1100px;margin:0 auto;padding:20px}
  header{position:sticky;top:0;z-index:40;background:rgba(15,23,42,.7);backdrop-filter:blur(10px);border-bottom:1px solid #1f2937}
  .nav{display:flex;align-items:center;justify-content:space-between;padding:12px 0}
  .brand{display:flex;align-items:center;gap:10px;font-weight:800;letter-spacing:.5px}
  .brand .logo{width:36px;height:36px;border-radius:12px;background:radial-gradient(120% 120% at 20% 20%,#34d399 0%,#22c55e 40%,#06b6d4 100%);box-shadow:0 6px 20px rgba(34,197,94,.35)}
  .nav-actions{display:flex;align-items:center;gap:10px}
  .btn,.chip{border:1px solid #263042;background:#0b1222;color:var(--text);padding:10px 14px;border-radius:12px;cursor:pointer;font-weight:600}
  .btn:hover{border-color:#334155}
  .btn.brand{background:var(--brand);border-color:var(--brand);color:#052e16;box-shadow:0 8px 30px var(--ring)}
  .btn.brand:hover{background:var(--brand-dark);border-color:var(--brand-dark)}
  .chip{padding:6px 10px;font-weight:700}
  .hero{display:grid;grid-template-columns:1.2fr .8fr;gap:16px;align-items:center;padding:22px 0}
  .hero-card{background:linear-gradient(160deg,#0b1222 0%,#0f172a 70%);border:1px solid #1f2937;border-radius:22px;padding:22px}
  .hero h1{margin:0 0 8px;font-size:28px}
  .muted{color:var(--muted)}
  .searchbar{display:flex;gap:10px;margin-top:14px}
  .input{flex:1;padding:12px 14px;border-radius:12px;border:1px solid #223049;background:#0b1222;color:var(--text);outline:none}
  .input:focus{border-color:var(--brand);box-shadow:0 0 0 4px var(--ring)}
  .grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:16px}
  @media (max-width:900px){.grid{grid-template-columns:repeat(2,1fr)}.hero{grid-template-columns:1fr}}
  @media (max-width:520px){.grid{grid-template-columns:1fr}}
  .card{background:linear-gradient(180deg,#0b1222 0%,#0f172a 100%);border:1px solid #1f2937;border-radius:18px;overflow:hidden;display:flex;flex-direction:column}
  .thumb{aspect-ratio:1/1;width:100%;object-fit:cover;background:#0b1222}
  .card-body{padding:12px 14px;display:flex;flex-direction:column;gap:8px}
  .title{font-weight:700}
  .price{font-weight:800}
  .row{display:flex;align-items:center;justify-content:space-between;gap:10px}
  .badge{font-size:12px;padding:4px 8px;border-radius:999px;border:1px dashed #334155;color:#a3e635}
  footer{opacity:.7;padding:30px 0;text-align:center;font-size:13px}
  /* Cart Drawer */
  .drawer{position:fixed;inset:0;display:none}
  .drawer.open{display:block}
  .backdrop{position:absolute;inset:0;background:rgba(2,6,23,.65)}
  .panel{position:absolute;right:0;top:0;height:100%;width:min(520px,96%);background:#0b1222;border-left:1px solid #1f2937;display:flex;flex-direction:column}
  .panel header{position:static;background:transparent;border:0;padding:16px}
  .panel .list{flex:1;overflow:auto;padding:0 16px 16px}
  .item{display:grid;grid-template-columns:72px 1fr auto;gap:12px;align-items:center;padding:12px 0;border-bottom:1px solid #1f293720}
  .qty{display:flex;align-items:center;gap:8px}
  .iconbtn{border:1px solid #334155;background:#0f172a;color:var(--text);width:28px;height:28px;border-radius:8px;font-weight:900;cursor:pointer}
  .total{padding:16px;border-top:1px solid #1f2937;display:flex;align-items:center;justify-content:space-between}
  .empty{padding:30px;text-align:center;color:var(--muted)}
  /* Modal (Login) */
  .modal{position:fixed;inset:0;display:none}
  .modal.open{display:block}
  .modal .sheet{position:absolute;inset:0;display:grid;place-items:center;background:rgba(2,6,23,.65)}
  .modal .card{width:min(480px,94%);padding:18px;border-radius:18px;border:1px solid #1f2937}
  .help{font-size:12px;color:var(--muted)}
  .link{color:#93c5fd;text-decoration:underline;cursor:pointer}
  .pill{padding:6px 10px;border:1px solid #334155;border-radius:999px}
</style>
</head>
<body>
  <header>
    <div class="container nav">
      <div class="brand">
        <div class="logo" aria-hidden="true"></div>
        <div>Sample Clothing <span class="pill">Demo</span></div>
      </div>
      <div class="nav-actions">
        <span id="userArea" class="chip" title="Login status">Guest</span>
        <button class="btn" id="loginBtn">Login</button>
        <button class="btn brand" id="openCartBtn">🛒 Cart <span id="cartCount" class="pill" style="margin-left:6px">0</span></button>
      </div>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <div class="hero-card">
        <h1>Clothing that clicks ✨</h1>
        <p class="muted">Below is a fully working **demo shop**: browse products, add to cart, change quantity, see totals, “login” (frontend only), and try a mock checkout.</p>
        <div class="searchbar">
          <input id="q" class="input" placeholder="Search tees, hoodies, jeans…" />
          <select id="cat" class="input" style="max-width:180px">
            <option value="all">All Categories</option>
            <option value="T-Shirts">T-Shirts</option>
            <option value="Hoodies">Hoodies</option>
            <option value="Jeans">Jeans</option>
            <option value="Shoes">Shoes</option>
          </select>
          <button class="btn" id="filterBtn">Search</button>
        </div>
        <p class="help" style="margin-top:8px">This is a static demo. For real payments/login, we’ll add Firebase/Stripe later.</p>
      </div>
      <div class="hero-card">
        <img alt="Fashion collage" class="thumb" src="https://picsum.photos/seed/fashion-hero/800/800">
      </div>
    </section>

    <section style="margin-top:6px">
      <div class="row" style="margin:14px 2px">
        <h2 style="margin:0">Products</h2>
        <span class="help">Prices in ₹ (demo)</span>
      </div>
      <div id="grid" class="grid"></div>
    </section>
  </main>

  <footer>
    © <span id="yr"></span> Sample Clothing • Demo only • Built with vanilla HTML/CSS/JS
  </footer>

  <!-- Cart Drawer -->
  <div class="drawer" id="cartDrawer" aria-hidden="true">
    <div class="backdrop" id="closeCart"></div>
    <div class="panel">
      <header class="nav">
        <div style="font-weight:800">Your Cart</div>
        <button class="btn" id="closeCart2">Close ✕</button>
      </header>
      <div class="list" id="cartList"></div>
      <div class="total">
        <div><strong>Total:</strong> ₹ <span id="grandTotal">0</span></div>
        <button class="btn brand" id="checkoutBtn">Checkout</button>
      </div>
    </div>
  </div>

  <!-- Login Modal -->
  <div class="modal" id="loginModal" aria-hidden="true">
    <div class="sheet" id="closeLogin">
      <div class="card" role="dialog" aria-modal="true" aria-labelledby="loginTitle" onclick="event.stopPropagation()">
        <h3 id="loginTitle" style="margin:0 0 8px">Login (demo)</h3>
        <p class="help" style="margin:0 0 10px">No password needed. This stores your email in your browser only.</p>
        <input id="email" class="input" placeholder="you@example.com" type="email" />
        <div style="display:flex;gap:10px;margin-top:12px">
          <button class="btn brand" id="doLogin">Continue</button>
          <button class="btn" id="cancelLogin">Cancel</button>
        </div>
      </div>
    </div>
  </div>

<script>
/* ---------- Data ---------- */
const PRODUCTS = [
  {id:"ts-01", name:"Classic Tee - Black", price:499, cat:"T-Shirts", img:"https://picsum.photos/seed/tee-black/600/600"},
  {id:"ts-02", name:"Classic Tee - White", price:499, cat:"T-Shirts", img:"https://picsum.photos/seed/tee-white/600/600"},
  {id:"ts-03", name:"Graphic Tee - Neon", price:699, cat:"T-Shirts", img:"https://picsum.photos/seed/tee-neon/600/600"},
  {id:"hd-01", name:"Hoodie - Charcoal", price:1199, cat:"Hoodies", img:"https://picsum.photos/seed/hoodie-char/600/600"},
  {id:"hd-02", name:"Zip Hoodie - Olive", price:1299, cat:"Hoodies", img:"https://picsum.photos/seed/hoodie-olive/600/600"},
  {id:"jn-01", name:"Slim Jeans - Indigo", price:1499, cat:"Jeans", img:"https://picsum.photos/seed/jeans-indigo/600/600"},
  {id:"jn-02", name:"Relaxed Jeans - Light", price:1399, cat:"Jeans", img:"https://picsum.photos/seed/jeans-light/600/600"},
  {id:"sh-01", name:"Retro Sneakers", price:1799, cat:"Shoes", img:"https://picsum.photos/seed/shoes-retro/600/600"},
];

/* ---------- Helpers ---------- */
const $ = sel => document.querySelector(sel);
const grid = $('#grid');
const cartCount = $('#cartCount');
const cartDrawer = $('#cartDrawer');
const cartList = $('#cartList');
const grandTotal = $('#grandTotal');
const loginModal = $('#loginModal');
const userArea = $('#userArea');
const emailInput = $('#email');
document.getElementById('yr').textContent = new Date().getFullYear();

function getCart(){ return JSON.parse(localStorage.getItem('cart') || '[]'); }
function setCart(c){ localStorage.setItem('cart', JSON.stringify(c)); updateCartCount(); }
function updateCartCount(){
  const c = getCart();
  cartCount.textContent = c.reduce((s,i)=>s+i.qty,0);
}

function money(n){ return (n||0).toLocaleString('en-IN'); }

/* ---------- Render Products ---------- */
function renderProducts(list=PRODUCTS){
  grid.innerHTML = '';
  list.forEach(p=>{
    const card = document.createElement('div');
    card.className = 'card';
    card.innerHTML = `
      <img class="thumb" src="${p.img}" alt="${p.name}">
      <div class="card-body">
        <div class="row">
          <div class="title">${p.name}</div>
          <div class="badge">${p.cat}</div>
        </div>
        <div class="row">
          <div class="price">₹ ${money(p.price)}</div>
          <button class="btn brand" data-id="${p.id}">Add to Cart</button>
        </div>
      </div>
    `;
    grid.appendChild(card);
  });
  // attach events
  grid.querySelectorAll('[data-id]').forEach(btn=>{
    btn.addEventListener('click', e=>{
      const id = e.currentTarget.getAttribute('data-id');
      addToCart(id);
    });
  });
}

function addToCart(id){
  const p = PRODUCTS.find(x=>x.id===id);
  if(!p) return;
  let c = getCart();
  const found = c.find(x=>x.id===id);
  if(found){ found.qty += 1; }
  else { c.push({id:p.id, name:p.name, price:p.price, img:p.img, qty:1}); }
  setCart(c);
  openCart();
}

/* ---------- Cart Drawer ---------- */
function openCart(){ cartDrawer.classList.add('open'); renderCart(); }
function closeCart(){ cartDrawer.classList.remove('open'); }
$('#openCartBtn').addEventListener('click', openCart);
$('#closeCart').addEventListener('click', closeCart);
$('#closeCart2').addEventListener('click', closeCart);

function renderCart(){
  const c = getCart();
  if(!c.length){
    cartList.innerHTML = `<div class="empty">Your cart is empty. Add some products ✨</div>`;
    grandTotal.textContent = '0';
    return;
  }
  cartList.innerHTML = '';
  let total = 0;
  c.forEach(item=>{
    total += item.price * item.qty;
    const row = document.createElement('div');
    row.className = 'item';
    row.innerHTML = `
      <img class="thumb" style="border-radius:10px" src="${item.img}" alt="${item.name}">
      <div>
        <div style="font-weight:700">${item.name}</div>
        <div class="muted">₹ ${money(item.price)} each</div>
        <div class="qty" style="margin-top:8px">
          <button class="iconbtn" data-act="dec" data-id="${item.id}">−</button>
          <span><strong>${item.qty}</strong></span>
          <button class="iconbtn" data-act="inc" data-id="${item.id}">+</button>
          <button class="iconbtn" data-act="rm" data-id="${item.id}" title="Remove">✕</button>
        </div>
      </div>
      <div style="font-weight:800">₹ ${money(item.price*item.qty)}</div>
    `;
    cartList.appendChild(row);
  });
  grandTotal.textContent = money(total);

  cartList.querySelectorAll('.iconbtn').forEach(btn=>{
    btn.addEventListener('click', e=>{
      const id = e.currentTarget.getAttribute('data-id');
      const act = e.currentTarget.getAttribute('data-act');
      let c = getCart();
      const it = c.find(x=>x.id===id);
      if(!it) return;
      if(act==='inc') it.qty++;
      if(act==='dec') it.qty = Math.max(1, it.qty-1);
      if(act==='rm')  c = c.filter(x=>x.id!==id);
      setCart(c); renderCart();
    });
  });
}

$('#checkoutBtn').addEventListener('click', ()=>{
  const user = localStorage.getItem('userEmail');
  if(!user){ openLogin(true); return; }
  const total = grandTotal.textContent;
  alert(`✅ Demo checkout successful!\n\nUser: ${user}\nTotal: ₹ ${total}\n\n(This is a demo — no payment processed.)`);
  setCart([]); renderCart();
});

/* ---------- Search & Filters ---------- */
$('#filterBtn').addEventListener('click', ()=>{
  const q = ($('#q').value || '').toLowerCase().trim();
  const cat = $('#cat').value;
  const list = PRODUCTS.filter(p=>{
    const matchQ = !q || p.name.toLowerCase().includes(q);
    const matchC = (cat==='all') || (p.cat===cat);
    return matchQ && matchC;
  });
  renderProducts(list);
});

/* ---------- Login (frontend only) ---------- */
function openLogin(fromCheckout=false){
  loginModal.classList.add('open');
  emailInput.focus();
  emailInput.setAttribute('data-next', fromCheckout ? 'checkout' : '');
}
function closeLogin(){ loginModal.classList.remove('open'); }
$('#loginBtn').addEventListener('click', ()=>openLogin(false));
$('#closeLogin').addEventListener('click', closeLogin);
$('#cancelLogin').addEventListener('click', closeLogin);
$('#doLogin').addEventListener('click', ()=>{
  const email = (emailInput.value||'').trim();
  if(!email || !email.includes('@')){ alert('Please enter a valid email'); return; }
  localStorage.setItem('userEmail', email);
  userArea.textContent = email;
  closeLogin();
  if(emailInput.getAttribute('data-next')==='checkout'){
    document.getElementById('checkoutBtn').click();
  }
});

/* ---------- Init ---------- */
(function init(){
  renderProducts(PRODUCTS);
  updateCartCount();
  const user = localStorage.getItem('userEmail');
  if(user) userArea.textContent = user;
})();
</script>
</body>
</html>
