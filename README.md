<!DOCTYPE html>
<html>
<head>
    <title>Simple E-Commerce Store</title>
    <style>
        *{
            margin:0;
            padding:0;
            box-sizing:border-box;
            font-family:Arial;
        }

        body{
            background:#a73131;
            padding:20px;
        }

        h1{
            text-align:center;
            margin-bottom:20px;
        }

        .products{
            display:flex;
            gap:20px;
            flex-wrap:wrap;
            justify-content:center;
        }

        .card{
            background:rgb(109, 4, 4);
            width:250px;
            padding:15px;
            border-radius:10px;
            box-shadow:0 0 10px rgba(0,0,0,0.1);
        }

        .card img{
            width:100%;
            height:200px;
            object-fit:cover;
        }

        button{
            padding:10px;
            margin-top:10px;
            border:none;
            background:blue;
            color:rgb(128, 34, 34);
            cursor:pointer;
            border-radius:5px;
        }

        #cart{
            margin-top:30px;
            background:rgb(6, 5, 104);
            padding:20px;
            border-radius:10px;
        }

        #modal{
            display:none;
            position:fixed;
            top:0;
            left:0;
            width:100%;
            height:100%;
            background:rgba(0,0,0,0.6);
        }

        .modal-content{
            background:white;
            width:400px;
            margin:100px auto;
            padding:20px;
            border-radius:10px;
        }
    </style>
</head>
<body>

<h1>Simple E-Commerce Store</h1>

<div class="products" id="products"></div>

<div id="cart">
    <h2>Shopping Cart</h2>
    <ul id="cartItems"></ul>
    <h3>Total: ₹<span id="total">0</span></h3>
</div>

<div id="modal">
    <div class="modal-content">
        <h2 id="pname"></h2>
        <p id="pdesc"></p>
        <p><b>Price: ₹<span id="pprice"></span></b></p>
        <button onclick="closeModal()">Close</button>
    </div>
</div>

<script>

const products = [
{
id:1,
name:"Laptop",
price:50000,
description:"High Performance Laptop",
image:"https://via.placeholder.com/250"
},
{
id:2,
name:"Mobile",
price:20000,
description:"Latest Android Phone",
image:"https://via.placeholder.com/250"
},
{
id:3,
name:"Headphones",
price:3000,
description:"Wireless Headphones",
image:"https://via.placeholder.com/250"
}
];

let cart=[];

const productContainer=document.getElementById("products");

products.forEach(product=>{
productContainer.innerHTML += `
<div class="card">
<img src="${product.image}">
<h3>${product.name}</h3>
<p>₹${product.price}</p>
<button onclick="showDetails(${product.id})">
View Details
</button>
<button onclick="addToCart(${product.id})">
Add To Cart
</button>
</div>
`;
});

function showDetails(id){
let product=products.find(p=>p.id===id);

document.getElementById("pname").innerText=product.name;
document.getElementById("pdesc").innerText=product.description;
document.getElementById("pprice").innerText=product.price;

document.getElementById("modal").style.display="block";
}

function closeModal(){
document.getElementById("modal").style.display="none";
}

function addToCart(id){

let product=products.find(p=>p.id===id);

cart.push(product);

displayCart();
}

function displayCart(){

let cartItems=document.getElementById("cartItems");

cartItems.innerHTML="";

let total=0;

cart.forEach(item=>{
cartItems.innerHTML += `
<li>${item.name} - ₹${item.price}</li>
`;

total += item.price;
});

document.getElementById("total").innerText=total;
}



</script>

</body>
</html>
