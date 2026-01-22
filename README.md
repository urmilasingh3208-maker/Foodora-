# Foodora-
“Foodora: Online Veg &amp; Non-Veg Food Ordering Website with Cart, Checkout, Admin Panel, OTP Login &amp; Carousel Ads”
<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Foodora | Online Food Ordering</title>
<style>
body{margin:0;font-family:'Segoe UI',sans-serif;background:#fff7f0;}
header{padding:15px;text-align:center;background:#ff4d00;color:white;}
header h1{font-size:4em;margin:0;font-weight:bold;letter-spacing:2px;background:linear-gradient(90deg,#ff9a9e,#fad0c4,#fad0c4,#ff9a9e);-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
header p{margin:5px 0 0;font-size:1em;}
.carousel{width:100%;height:250px;overflow:hidden;position:relative;margin:10px 0;}
.carousel img{width:100%;height:250px;object-fit:cover;position:absolute;opacity:0;transition:opacity 1s;}
.carousel img.active{opacity:1;}
.filter-bar{display:flex;overflow-x:auto;padding:10px;margin:0 10px;gap:8px;}
.filter-bar button{padding:8px 14px;border:none;border-radius:20px;background:#ff4d00;color:white;cursor:pointer;white-space:nowrap;}
.filter-bar button:hover{opacity:.85;}
.container{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;padding:10px;}
.card{background:#fff;border-radius:12px;overflow:hidden;box-shadow:0 4px 12px rgba(0,0,0,0.1);cursor:pointer;transition:transform .2s;}
.card:hover{transform:translateY(-5px);}
.card img{width:100%;height:140px;object-fit:cover;}
.card .info{padding:8px;}
.card h3{margin:0 0 4px;font-size:16px;color:#222;}
.card .rating{font-size:14px;color:#555;}
.card .price{font-weight:bold;color:green;font-size:14px;}
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.6);justify-content:center;align-items:center;z-index:1000;}
.modal-content{background:#fff;border-radius:12px;width:90%;max-width:400px;overflow:hidden;position:relative;}
.modal-content img{width:100%;height:180px;object-fit:cover;}
.modal-body{padding:12px;}
.modal-body h3{margin:5px 0;}
.modal-body p{margin:4px 0;font-size:14px;color:#555;}
.modal-body .quantity{display:flex;justify-content:center;align-items:center;margin:10px 0;}
.modal-body .quantity button{width:35px;background:#ff4d00;color:white;border:none;border-radius:6px;font-size:16px;cursor:pointer;}
.modal-body .btns{display:flex;gap:10px;}
.modal-body .btns button{flex:1;padding:10px;border:none;border-radius:8px;color:white;cursor:pointer;font-weight:bold;}
.modal-body .buy{background:#ff4d00;}
.modal-body .cart{background:#333;}
.close{position:absolute;top:10px;right:12px;font-size:20px;cursor:pointer;color:red;font-weight:bold;}
.cartbar{position:fixed;bottom:0;width:100%;background:#ff4d00;color:white;padding:12px;text-align:center;font-weight:bold;z-index:999;}
.login-container, .checkout-container, .admin-panel{display:none;padding:10px;}
.login-container.active, .checkout-container.active, .admin-panel.active{display:block;}
input,textarea{width:100%;padding:8px;margin:6px 0;border-radius:6px;border:1px solid #ccc;}
button{padding:10px 12px;border:none;border-radius:8px;cursor:pointer;}
button:hover{opacity:.9;}
.admin-panel{margin-top:20px;background:#fff;padding:10px;border-radius:10px;box-shadow:0 2px 6px rgba(0,0,0,0.1);}
.admin-panel h2{color:#ff4d00;}
.admin-item{display:flex;justify-content:space-between;align-items:center;margin:8px 0;padding:6px;background:#f9f9f9;border-radius:6px;}
.admin-item input{width:60px;margin-left:6px;padding:4px;}
.admin-item button{padding:5px 8px;border:none;border-radius:5px;background:#ff4d00;color:white;cursor:pointer;}
.admin-item button:hover{opacity:.9;}
</style>
</head>
<body><header>
<h1>🍽️ FOODORA</h1>
<p>Delicious Veg & Non-Veg Food</p>
</header><div class="carousel" id="carousel">
  <img src="https://images.unsplash.com/photo-1555992336-03a23bffb9b5" class="active">
  <img src="https://images.unsplash.com/photo-1601050692532-bd57e081efb6">
  <img src="https://images.unsplash.com/photo-1625944525570-4c9c7f2c4c8d">
  <img src="https://images.unsplash.com/photo-1617191510500-7d77c4e0b6ce">
  <img src="https://images.unsplash.com/photo-1605475122306-64a0e6f02a54">
</div><div class="login-container active" id="login">
<h2>Login / Sign Up</h2>
<input type="text" id="loginMobile" placeholder="Enter Mobile Number">
<button onclick="sendOTP()">Send OTP</button>
<div id="otpDiv" style="display:none;margin-top:10px;">
<input type="text" id="otpInput" placeholder="Enter OTP">
<button onclick="verifyOTP()">Verify OTP</button>
</div>
</div><div class="filter-bar">
<button onclick="filterFood('all')">All</button>
<button onclick="filterFood('veg')">Veg</button>
<button onclick="filterFood('nonveg')">Non-Veg</button>
<button onclick="filterFood('top')">Top Sale</button>
</div><div class="container" id="foodList"></div><div class="modal" id="modal">
<div class="modal-content">
<span class="close" onclick="closeModal()">&times;</span>
<img id="mimg" src="">
<div class="modal-body">
<h3 id="mname"></h3>
<p id="mdesc"></p>
<p><strong>Customer Opinion:</strong> <span id="mop"></span></p>
<p><strong>Rating:</strong> <span id="mrate"></span> ⭐ | <strong>Quality:</strong> <span id="mquality"></span></p>
<p><strong>Price:</strong> ₹<span id="mprice"></span></p>
<div class="quantity">
<button onclick="changeQty(-1)">-</button>
<span id="mqty">1</span>
<button onclick="changeQty(1)">+</button>
</div>
<div class="btns">
<button class="buy" onclick="buyNow()">Buy Now</button>
<button class="cart" onclick="addCart()">Add to Cart</button>
</div>
</div>
</div><div class="checkout-container" id="checkout">
<h2>Checkout</h2>
<input type="text" id="custName" placeholder="Your Name">
<input type="text" id="custMobile" placeholder="Mobile Number">
<textarea id="custAddress" placeholder="Delivery Address"></textarea>
<label><input type="radio" name="orderType" value="delivery" checked> Delivery</label>
<label><input type="radio" name="orderType" value="dining"> Dining</label>
<h3>Pay via UPI</h3>
<img src="https://api.qrserver.com/v1/create-qr-code/?data=upi://pay?pa=foodora@upi&pn=Foodora&am=1" width="200">
<button onclick="confirmOrder()" style="background:#ff4d00;color:white;margin-top:10px;">Confirm Order</button>
</div><div class="cartbar">🛒 Cart Items: <span id="cartCount">0</span></div><div class="admin-panel" id="adminPanel">
<h2>Admin Panel</h2>
<div id="adminList"></div>
<button onclick="showAddItem()">Add New Item</button>
</div><script>
// Carousel
let carouselImages=document.querySelectorAll('#carousel img');
let cIndex=0;
setInterval(()=>{
carouselImages[cIndex].classList.remove('active');
cIndex=(cIndex+1)%carouselImages.length;
carouselImages[cIndex].classList.add('active');
},3000);

// Products array with 60+ items (demo small sample)
let products=JSON.parse(localStorage.getItem('products'))||[
{name:'Veg Cheese Pizza',type:'veg',price:300,rating:4.7,quality:'Fresh',desc:'Cheesy delight with veggies',opinion:'Kids love this!',img:'https://images.unsplash.com/photo-1603079603504-3d6309fbf3e1',top:true},
{name:'Paneer Tikka',type:'veg',price:220,rating:4.5,quality:'Tender',desc:'Spiced paneer cubes',opinion:'Great taste',img:'https://images.unsplash.com/photo-1601924572975-4d9cf01bb1fe',top:true},
{name:'Veg Momos',type:'veg',price:120,rating:4.6,quality:'Steamed',desc:'Hot veg momos',opinion:'Super soft',img:'https://images.unsplash.com/photo-1601050692532-bd57e081efb6',top:true},
{name:'Chicken Burger',type:'nonveg',price:180,rating:4.6,quality:'Juicy',desc:'Grilled chicken burger',opinion:'Super juicy',img:'https://images.unsplash.com/photo-1606755962773-d324e0a13086',top:true},
{name:'Chicken Momos',type:'nonveg',price:140,rating:4.3,quality:'Steamed',desc:'Hot chicken momos',opinion:'Loved by kids',img:'https://images.unsplash.com/photo-1599785209707-7f3d15a1b307',top:true}
];

function saveProducts(){localStorage.setItem('products',JSON.stringify(products));}
let container=document.getElementById('foodList');
function populateProducts(filter='all'){
container.innerHTML='';
products.forEach(p=>{
if(filter=='all'||p.type==filter||(filter=='top'&&p.top)){
let card=document.createElement('div');card.className='card';
card.innerHTML=`<img src="${p.img}" alt="${p.name}"><div class="info"><h3>${p.name}</h3><div class="rating">⭐ ${p.rating}</div><div class="price">₹${p.price}</div></div>`;
card.onclick=()=>openModal(p);
container.appendChild(card);
}
});
populateAdmin();
}
populateProducts();
function filterFood(type){populateProducts(type);}

// Modal functions
let currentQty=1;
function openModal(p){
document.getElementById('modal').style.display='flex';
document.getElementById('mimg').src=p.img;
document.getElementById('mname').innerText=p.name;
document.getElementById('mdesc').innerText=p.desc;
document.getElementById('mop').innerText=p.opinion;
document.getElementById('mrate').innerText=p.rating;
document.getElementById('mquality').innerText=p.quality;
document.getElementById('mprice').innerText=p.price;
currentQty=1;
document.getElementById('mqty').innerText=currentQty;
}
function closeModal(){document.getElementById('modal').style.display='none';}
function changeQty(val){currentQty=Math.max(1,currentQty+val);document.getElementById('mqty').innerText=currentQty;}
let cartCountVal=0;
function addCart(){cartCountVal+=currentQty;document.getElementById('cartCount').innerText=cartCountVal;alert('Added to cart');}
function buyNow(){document.getElementById('login').classList.remove('active');document.getElementById('checkout').classList.add('active');}

// OTP login simulation
function sendOTP(){document.getElementById('otpDiv').style.display='block';alert('OTP sent (demo code: 1234)');}
function verifyOTP(){let otp=document.getElementById('otpInput').value;if(otp==='1234'){alert('Login Successful');document.getElementById('login').classList.remove('active');}else{alert('Incorrect OTP');}}
function confirmOrder(){alert('Order Confirmed! Thank you');document.getElementById('checkout').classList.remove('active');}

// Admin panel
function populateAdmin(){let adminList=document.getElementById('adminList');adminList.innerHTML='';products.forEach((p,i)=>{
let div=document.createElement('div');div.className='admin-item';
div.innerHTML=`${p.name} <input type='number' value='${p.price}' onchange='updatePrice(${i},this.value)'> <button onclick='deleteItem(${i})'>Delete</button>`;
adminList.appendChild(div);
});}
function updatePrice(i,val){products[i].price=parseFloat(val);saveProducts();populateProducts();}
function deleteItem(i){products.splice(i,1);saveProducts();populateProducts();}
function showAddItem(){let name=prompt('Item Name');if(!name) return;
let type=prompt('Type (veg/nonveg)');if(!type) return;
let price=parseFloat(prompt('Price'));if(isNaN(price)) price=100;
let img=prompt('Image URL');if(!img) img='https://images.unsplash.com/photo-1603079603504-3d6309fbf3e1';
products.push({name,type,price,rating:4.5,quality:'Fresh',desc:'Description',opinion:'Good',img,top:false});saveProducts();populateProducts();}
</script></body>
</html>
