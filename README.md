<!DOCTYPE html>
<html>
<head>
<title>Khud Ki Dukaan</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<header>

<h1>Khud Ki Dukaan</h1>

<a href="admin.html">Admin</a>

</header><!DOCTYPE html>
<html>
<head>
<title>Admin Panel</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<h2>Admin Panel</h2>

<form id="productForm">

<input type="text" id="name" placeholder="Product Name">

<input type="number" id="price" placeholder="Price">

<input type="text" id="image" placeholder="Image URL">

<button>Add Product</button>

</form>

<script>

let products = JSON.parse(localStorage.getItem("products")) || []

document.getElementById("productForm").addEventListener("submit",function(e){

e.preventDefault()

let name=document.getElementById("name").value
let price=document.getElementById("price").value
let image=document.getElementById("image").value

products.push({name,price,image})

localStorage.setItem("products",JSON.stringify(products))

alert("Product Added")

})

</script>

</body>
</html>

<h2>Our Products</h2>

<div id="products"></div>

<script src="script.js"></script>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
<title>Order</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<h2>Order Product</h2>

<form id="orderForm">

<input type="text" id="name" placeholder="Your Name">

<input type="tel" id="phone" placeholder="Phone">

<textarea id="address" placeholder="Address"></textarea>

<select id="product"></select>

<button>Order Now</button>

</form>

<script src="script.js"></script>

</body>
</html>
let products = JSON.parse(localStorage.getItem("products")) || []

let container = document.getElementById("products")
let select = document.getElementById("product")

products.forEach(p=>{

if(container){

container.innerHTML += 
<div class="card">

<img src="${p.image}">

<h3>${p.name}</h3>

<p>₹${p.price}</p>

<a href="order.html">Buy</a>

</div>


}

if(select){

select.innerHTML += 
<option>${p.name}</option>


}

})

let form=document.getElementById("orderForm")

if(form){

form.addEventListener("submit",function(e){

e.preventDefault()

let name=document.getElementById("name").value
let phone=document.getElementById("phone").value
let address=document.getElementById("address").value
let product=document.getElementById("product").value

let msg=Order:%0AName:${name}%0APhone:${phone}%0AAddress:${address}%0AProduct:${product}

window.open(https://wa.me/YOURNUMBER?text=${msg})

})

}
body{
font-family:Arial;
background:#f4f4f4;
margin:0;
}

header{
background:black;
color:white;
padding:20px;
display:flex;
justify-content:space-between;
}

#products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:20px;
padding:40px;
}

.card{
background:white;
padding:15px;
border-radius:10px;
text-align:center;
box-shadow:0 0 10px rgba(0,0,0,0.1);
}

.card img{
width:100%;
}

form{
max-width:400px;
margin:auto;
display:flex;
flex-direction:column;
gap:10px;
}

button{
background:black;
color:white;
padding:10px;
border:none;
}
