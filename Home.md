Welcome to the mali-.worthit wiki!
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>maliá. | Detalles para momentos especiales</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=Playfair+Display:wght@500;600&display=swap');

:root{
    --brown:#5b4637;
    --light-brown:#bca28b;
    --cream:#f7f2ec;
    --beige:#e9ddd0;
    --white:#fffdfb;
    --text:#443a33;
}

*{
    box-sizing:border-box;
    margin:0;
    padding:0;
}

body{
    font-family:'DM Sans',sans-serif;
    background:var(--white);
    color:var(--text);
}

header{
    height:85px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 6%;
    background:white;
    position:sticky;
    top:0;
    z-index:100;
    border-bottom:1px solid #eee6df;
}

.logo{
    width:145px;
}

nav{
    display:flex;
    gap:30px;
}

nav a{
    text-decoration:none;
    color:var(--brown);
    font-size:14px;
}

.cart-button{
    border:none;
    background:var(--brown);
    color:white;
    padding:11px 17px;
    border-radius:30px;
    cursor:pointer;
}

.hero{
    min-height:650px;
    display:grid;
    grid-template-columns:1fr 1fr;
    background:var(--cream);
}

.hero-text{
    display:flex;
    flex-direction:column;
    justify-content:center;
    padding:8%;
}

.hero-text small{
    letter-spacing:3px;
    color:var(--light-brown);
    font-weight:bold;
}

.hero h1{
    font-family:'Playfair Display',serif;
    font-size:65px;
    line-height:1.05;
    color:var(--brown);
    margin:20px 0;
}

.hero p{
    max-width:480px;
    line-height:1.8;
    margin-bottom:30px;
}

.btn{
    display:inline-block;
    background:var(--brown);
    color:white;
    padding:15px 27px;
    border-radius:30px;
    text-decoration:none;
    border:none;
    cursor:pointer;
    width:max-content;
}

.hero-image{
    background-image:url("https://images.unsplash.com/photo-1519225421980-715cb0215aed?auto=format&fit=crop&w=1200&q=85");
    background-size:cover;
    background-position:center;
}

section{
    padding:80px 7%;
}

.section-title{
    text-align:center;
    margin-bottom:45px;
}

.section-title small{
    color:var(--light-brown);
    letter-spacing:3px;
}

.section-title h2{
    font-family:'Playfair Display',serif;
    font-size:42px;
    color:var(--brown);
    margin-top:10px;
}

.categories{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:18px;
}

.category{
    height:220px;
    display:flex;
    align-items:end;
    padding:25px;
    border-radius:5px;
    color:white;
    font-family:'Playfair Display',serif;
    font-size:25px;
    background-size:cover;
    background-position:center;
    position:relative;
    overflow:hidden;
}

.category:after{
    content:"";
    position:absolute;
    inset:0;
    background:linear-gradient(transparent,rgba(60,40,25,.65));
}

.category span{
    z-index:2;
}

.products{
    background:var(--cream);
}

.grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:25px;
}

.card{
    background:white;
    border-radius:10px;
    overflow:hidden;
    transition:.3s;
    border:1px solid #eee4db;
}

.card:hover{
    transform:translateY(-5px);
}

.card img{
    width:100%;
    height:270px;
    object-fit:cover;
}

.card-info{
    padding:22px;
}

.collection{
    color:var(--light-brown);
    font-size:11px;
    letter-spacing:2px;
}

.card h3{
    font-family:'Playfair Display',serif;
    color:var(--brown);
    font-size:23px;
    margin:8px 0;
}

.card p{
    font-size:13px;
    line-height:1.6;
    margin-bottom:15px;
}

.price{
    font-weight:bold;
    color:var(--brown);
    margin-bottom:15px;
}

.add{
    width:100%;
    padding:12px;
    border:1px solid var(--brown);
    background:white;
    color:var(--brown);
    border-radius:25px;
    cursor:pointer;
}

.add:hover{
    background:var(--brown);
    color:white;
}

.about{
    text-align:center;
    max-width:750px;
    margin:auto;
}

.about h2{
    font-family:'Playfair Display',serif;
    color:var(--brown);
    font-size:40px;
    margin-bottom:20px;
}

.about p{
    line-height:1.9;
}

footer{
    background:var(--brown);
    color:white;
    padding:50px 7%;
    text-align:center;
}

footer img{
    width:130px;
    filter:brightness(0) invert(1);
    margin-bottom:20px;
}

/* CARRITO */

.cart{
    position:fixed;
    right:-430px;
    top:0;
    width:400px;
    height:100vh;
    background:white;
    z-index:500;
    box-shadow:-5px 0 25px #0002;
    padding:30px;
    transition:.4s;
    overflow-y:auto;
}

.cart.open{
    right:0;
}

.cart h2{
    font-family:'Playfair Display',serif;
    color:var(--brown);
}

.close{
    float:right;
    border:none;
    background:none;
    font-size:25px;
    cursor:pointer;
}

.cart-item{
    padding:15px 0;
    border-bottom:1px solid #eee;
}

.cart-item button{
    border:none;
    background:none;
    color:#a00;
    cursor:pointer;
}

.total{
    font-size:20px;
    font-weight:bold;
    color:var(--brown);
    margin:25px 0;
}

.checkout{
    width:100%;
    padding:15px;
    border:none;
    background:var(--brown);
    color:white;
    border-radius:30px;
    cursor:pointer;
}

/* MODAL */

.modal{
    display:none;
    position:fixed;
    inset:0;
    background:#0008;
    z-index:600;
    align-items:center;
    justify-content:center;
    padding:20px;
}

.modal.show{
    display:flex;
}

.modal-box{
    background:white;
    width:500px;
    max-width:100%;
    padding:35px;
    border-radius:12px;
}

.modal-box h2{
    font-family:'Playfair Display',serif;
    color:var(--brown);
    margin-bottom:20px;
}

input, textarea, select{
    width:100%;
    padding:13px;
    margin-bottom:12px;
    border:1px solid #ddd2c8;
    border-radius:6px;
    font-family:inherit;
}

textarea{
    min-height:90px;
}

@media(max-width:800px){

    nav{
        display:none;
    }

    .hero{
        grid-template-columns:1fr;
    }

    .hero-image{
        height:400px;
    }

    .hero h1{
        font-size:45px;
    }

    .categories,
    .grid{
        grid-template-columns:1fr 1fr;
    }

    .cart{
        width:100%;
        right:-100%;
    }
}

@media(max-width:500px){

    .categories,
    .grid{
        grid-template-columns:1fr;
    }

    section{
        padding:60px 5%;
    }
}
</style>
</head>

<body>

<header>

    <img src="logo.png" class="logo" alt="maliá.">

    <nav>
        <a href="#inicio">Inicio</a>
        <a href="#kits">Kits</a>
        <a href="#productos">Productos</a>
        <a href="#sobre">Sobre maliá.</a>
        <a href="#contacto">Contacto</a>
    </nav>

    <button class="cart-button" onclick="openCart()">
        🛒 Carrito (<span id="count">0</span>)
    </button>

</header>


<!-- HERO -->

<section class="hero" id="inicio">

    <div class="hero-text">

        <small>MOMENTS WORTH CELEBRATING</small>

        <h1>
            Detalles que hacen
            especial cada momento.
        </h1>

        <p>
            Kits y productos personalizados creados para
            celebrar, regalar y convertir momentos especiales
            en recuerdos inolvidables.
        </p>

        <a href="#kits" class="btn">
            Ver colección
        </a>

    </div>

    <div class="hero-image"></div>

</section>


<!-- CATEGORÍAS -->

<section>

    <div class="section-title">
        <small>DESCUBRE MALIÁ.</small>
        <h2>Encuentra tu momento</h2>
    </div>

    <div class="categories">

        <div class="category"
        style="background-image:url('https://images.unsplash.com/photo-1519225421980-715cb0215aed?auto=format&fit=crop&w=800&q=80')">
            <span>Wedding</span>
        </div>

        <div class="category"
        style="background-image:url('https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=800&q=80')">
            <span>Bachelorette</span>
        </div>

        <div class="category"
        style="background-image:url('https://images.unsplash.com/photo-1530103862676-de8c9debad1d?auto=format&fit=crop&w=800&q=80')">
            <span>Party</span>
        </div>

        <div class="category"
        style="background-image:url('https://images.unsplash.com/photo-1549465220-1a8b9238cd48?auto=format&fit=crop&w=800&q=80')">
            <span>Special Moments</span>
        </div>

    </div>

</section>


<!-- KITS -->

<section class="products" id="kits">

<div class="section-title">

    <small>OUR COLLECTION</small>

    <h2>Kits & detalles</h2>

</div>

<div class="grid" id="productGrid"></div>

</section>


<!-- SOBRE -->

<section id="sobre">

<div class="about">

    <small>ABOUT MALIÁ.</small>

    <h2>Tú lo imaginas,<br>maliá. lo crea.</h2>

    <p>
        maliá. nace de la idea de convertir momentos especiales
        en detalles que se quedan contigo. Creamos productos
        personalizados pensados para celebrar, regalar y hacer
        de cada ocasión algo único.
    </p>

</div>

</section>


<!-- CONTACTO -->

<section id="contacto" style="background:var(--cream);text-align:center;">

    <div class="section-title">

        <small>LET'S CREATE SOMETHING SPECIAL</small>

        <h2>¿Tienes una idea?</h2>

    </div>

    <button class="btn" onclick="openCheckout()">
        Crear mi kit ✨
    </button>

</section>


<footer>

    <img src="logo.png">

    <p>
        Detalles que hacen especial cada momento.
    </p>

    <br>

    <p>
        Instagram · WhatsApp · Email
    </p>

</footer>


<!-- CARRITO -->

<div class="cart" id="cart">

    <button class="close" onclick="closeCart()">×</button>

    <h2>Tu carrito</h2>

    <br>

    <div id="cartItems"></div>

    <div class="total">
        Total: $<span id="total">0</span> MXN
    </div>

    <button class="checkout" onclick="openCheckout()">
        Continuar con mi pedido
    </button>

</div>


<!-- CHECKOUT -->

<div class="modal" id="modal">

<div class="modal-box">

    <button class="close" onclick="closeCheckout()">×</button>

    <h2>Completa tu pedido</h2>

    <input id="name" placeholder="Nombre completo">

    <input id="email" type="email" placeholder="Correo electrónico">

    <input id="phone" placeholder="WhatsApp / teléfono">

    <input id="date" type="date">

    <input id="event" placeholder="Tipo de evento">

    <textarea id="comments"
    placeholder="Cuéntanos cómo quieres personalizar tu pedido..."></textarea>

    <button class="checkout" onclick="sendOrder()">
        Enviar pedido ✨
    </button>

</div>

</div>


<script>

const products = [

{
name:"¿Quieres ser mi madrina?",
collection:"WEDDING COLLECTION",
price:480,
image:"https://images.unsplash.com/photo-1519225421980-715cb0215aed?auto=format&fit=crop&w=900&q=85",
description:"Kit especial para pedirle a alguien que sea madrina de tu boda."
},

{
name:"¿Quieres ser mi dama de honor?",
collection:"WEDDING COLLECTION",
price:450,
image:"https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=900&q=85",
description:"Un detalle especial para hacer la propuesta a tus damas."
},

{
name:"Team Bride",
collection:"WEDDING COLLECTION",
price:320,
image:"https://images.unsplash.com/photo-1511285560929-80b456fea0bc?auto=format&fit=crop&w=900&q=85",
description:"Kits personalizados para todas las integrantes de tu despedida."
},

{
name:"Bride to Be",
collection:"WEDDING COLLECTION",
price:680,
image:"https://images.unsplash.com/photo-1523438885200-e635ba2c371e?auto=format&fit=crop&w=900&q=85",
description:"Un kit especial para consentir a la novia."
},

{
name:"Bachelorette Party",
collection:"BACHELORETTE",
price:280,
image:"https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=900&q=85",
description:"Recuerditos personalizados para las invitadas."
},

{
name:"Bachelorette Survival Kit",
collection:"BACHELORETTE",
price:350,
image:"https://images.unsplash.com/photo-1549465220-1a8b9238cd48?auto=format&fit=crop&w=900&q=85",
description:"Un kit divertido para disfrutar al máximo."
},

{
name:"Bride Squad",
collection:"BACHELORETTE",
price:320,
image:"https://images.unsplash.com/photo-1511285560929-80b456fea0bc?auto=format&fit=crop&w=900&q=85",
description:"Kits personalizados para el grupo de amigas."
},

{
name:"Birthday Girl",
collection:"PARTY COLLECTION",
price:420,
image:"https://images.unsplash.com/photo-1530103862676-de8c9debad1d?auto=format&fit=crop&w=900&q=85",
description:"Un kit especial para celebrar a la festejada."
},

{
name:"Birthday Party Favors",
collection:"PARTY COLLECTION",
price:180,
image:"https://images.unsplash.com/photo-1549465220-1a8b9238cd48?auto=format&fit=crop&w=900&q=85",
description:"Recuerditos personalizados para tus invitados."
},

{
name:"Baby Shower",
collection:"PARTY COLLECTION",
price:200,
image:"https://images.unsplash.com/photo-1515488042361-ee00e0ddd4e4?auto=format&fit=crop&w=900&q=85",
description:"Detalles dulces y personalizados para tus invitados."
},

{
name:"Bautizo",
collection:"PARTY COLLECTION",
price:190,
image:"https://images.unsplash.com/photo-1549465220-1a8b9238cd48?auto=format&fit=crop&w=900&q=85",
description:"Recuerditos elegantes para un momento inolvidable."
},

{
name:"XV Collection",
collection:"PARTY COLLECTION",
price:320,
image:"https://images.unsplash.com/photo-1530103862676-de8c9debad1d?auto=format&fit=crop&w=900&q=85",
description:"Kits personalizados para celebrar los XV."
},

{
name:"Just Because",
collection:"SPECIAL MOMENTS",
price:380,
image:"https://images.unsplash.com/photo-1549465220-1a8b9238cd48?auto=format&fit=crop&w=900&q=85",
description:"Un kit para regalar simplemente porque sí."
},

{
name:"Thank You",
collection:"SPECIAL MOMENTS",
price:300,
image:"https://images.unsplash.com/photo-1512909006721-3d6018887383?auto=format&fit=crop&w=900&q=85",
description:"Un detalle para agradecer a alguien especial."
},

{
name:"Custom Kit",
collection:"SPECIAL MOMENTS",
price:0,
image:"https://images.unsplash.com/photo-1512909006721-3d6018887383?auto=format&fit=crop&w=900&q=85",
description:"Tú lo imaginas, maliá. lo crea. Diseñamos un kit especialmente para ti."
}

];

let cart=[];


/* CREAR PRODUCTOS */

const grid=document.getElementById("productGrid");

products.forEach((p,index)=>{

    const card=document.createElement("div");

    card.className="card";

    card.innerHTML=`

        <img src="${p.image}" alt="${p.name}">

        <div class="card-info">

            <div class="collection">
                ${p.collection}
            </div>

            <h3>${p.name}</h3>

            <p>${p.description}</p>

            <div class="price">
                ${p.price===0 ? "COTIZAR" : "DESDE $" + p.price + " MXN"}
            </div>

            <button class="add"
            onclick="addToCart(${index})">

                ${p.price===0 ? "Solicitar cotización" : "Agregar al carrito"}

            </button>

        </div>
    `;

    grid.appendChild(card);

});


/* CARRITO */

function addToCart(index){

    cart.push(products[index]);

    updateCart();

    openCart();
}

function removeItem(index){

    cart.splice(index,1);

    updateCart();
}

function updateCart(){

    const container=document.getElementById("cartItems");

    container.innerHTML="";

    let total=0;

    cart.forEach((item,index)=>{

        total+=item.price;

        const div=document.createElement("div");

        div.className="cart-item";

        div.innerHTML=`

            <strong>${item.name}</strong><br>

            ${item.price===0
            ? "Cotización"
            : "$"+item.price+" MXN"}

            <br>

            <button onclick="removeItem(${index})">
                Eliminar
            </button>

        `;

        container.appendChild(div);

    });

    document.getElementById("total").innerText=total;

    document.getElementById("count").innerText=cart.length;
}

function openCart(){
    document.getElementById("cart").classList.add("open");
}

function closeCart(){
    document.getElementById("cart").classList.remove("open");
}


/* CHECKOUT */

function openCheckout(){

    document.getElementById("modal").classList.add("show");

    closeCart();
}

function closeCheckout(){

    document.getElementById("modal").classList.remove("show");
}


/* ENVIAR PEDIDO */

function sendOrder(){

    const name=document.getElementById("name").value;
    const email=document.getElementById("email").value;
    const phone=document.getElementById("phone").value;
    const date=document.getElementById("date").value;
    const event=document.getElementById("event").value;
    const comments=document.getElementById("comments").value;

    if(!name || !email || !phone){

        alert("Por favor completa tu nombre, correo y teléfono.");

        return;
    }

    let order="";

    cart.forEach(item=>{
        order+=`• ${item.name} - $${item.price} MXN\n`;
    });

    /*
    IMPORTANTE:

    Esta parte abre el correo del cliente.
    Para recibir pedidos AUTOMÁTICAMENTE,
    conecta este formulario con EmailJS,
    Formspree o un backend propio.
    */

    const subject=encodeURIComponent(
        "Nuevo pedido - maliá."
    );

    const body=encodeURIComponent(`
NUEVO PEDIDO - MALIÁ.

Cliente:
${name}

Email:
${email}

Teléfono:
${phone}

Fecha del evento:
${date}

Tipo de evento:
${event}

PRODUCTOS:
${order}

TOTAL:
$${document.getElementById("total").innerText} MXN

Comentarios:
${comments}
    `);

    window.location.href=
        `mailto:TU-CORREO@EJEMPLO.COM?subject=${subject}&body=${body}`;

}

</script>

</body>
</html>