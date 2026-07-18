<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>IntelliCart | AI Luxury Shopping</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{
background:#050505;
color:white;
overflow-x:hidden;
}


/* Background Glow */

body::before{
content:"";
position:fixed;
width:600px;
height:600px;
background:#7c3aed;
filter:blur(180px);
opacity:.25;
top:-200px;
left:-200px;
z-index:-1;
}


/* NAVBAR */

.navbar{

position:fixed;
top:0;
left:0;
width:100%;
padding:20px 7%;

display:flex;
justify-content:space-between;
align-items:center;

background:rgba(0,0,0,.45);
backdrop-filter:blur(20px);

border-bottom:1px solid rgba(255,255,255,.1);

z-index:999;

}


.logo{

font-size:32px;
font-weight:800;

background:linear-gradient(
90deg,
#fff,
#8b5cf6,
#00ffff
);

-webkit-background-clip:text;
color:transparent;

}


.search{

width:35%;
position:relative;

}


.search input{

width:100%;
padding:15px 25px;

border-radius:50px;

background:#111;

border:1px solid #333;

color:white;

outline:none;

font-size:15px;

}


.nav-links a{

color:white;
text-decoration:none;

margin-left:25px;

font-size:15px;

transition:.3s;

}


.nav-links a:hover{

color:#00ffff;

}



/* HERO */

.hero{

min-height:100vh;

display:flex;

align-items:center;

justify-content:space-between;

padding:150px 8% 80px;

}



.hero-text{

width:50%;

}



.hero-text h1{

font-size:75px;

line-height:1.1;

font-weight:800;

}



.gradient-text{

background:linear-gradient(
90deg,
#ffffff,
#8b5cf6,
#00ffff
);

-webkit-background-clip:text;

color:transparent;

}



.hero-text p{

margin-top:25px;

font-size:20px;

color:#aaa;

max-width:550px;

}



.primary-btn{

margin-top:35px;

padding:16px 40px;

border-radius:50px;

border:none;

background:white;

font-weight:700;

font-size:16px;

cursor:pointer;

transition:.4s;

}


.primary-btn:hover{

transform:scale(1.08);

box-shadow:0 0 40px white;

}



/* HERO IMAGE */

.hero-image{

position:relative;

}


.hero-image img{

width:450px;

height:550px;

object-fit:cover;

border-radius:35px;

box-shadow:

0 0 80px rgba(139,92,246,.5);

}



/* Floating Cards */


.float-card{

position:absolute;

background:

rgba(255,255,255,.12);

backdrop-filter:blur(20px);

padding:20px;

border-radius:20px;

border:1px solid rgba(255,255,255,.2);

animation:float 4s infinite ease-in-out;

}



.card-one{

right:-40px;

top:80px;

}


.card-two{

left:-80px;

bottom:80px;

}



@keyframes float{

0%,100%{

transform:translateY(0);

}

50%{

transform:translateY(-20px);

}

}



/* SECTION */

section{

padding:90px 8%;

}



.section-title{

text-align:center;

font-size:45px;

margin-bottom:50px;

font-weight:700;

}



.grid{

display:grid;

grid-template-columns:
repeat(auto-fit,minmax(220px,1fr));

gap:25px;

}



/* Glass Cards */


.glass-card{

background:

rgba(255,255,255,.08);

border:

1px solid rgba(255,255,255,.15);

border-radius:25px;

padding:30px;

backdrop-filter:blur(20px);

transition:.4s;

}



.glass-card:hover{

transform:
translateY(-15px);

box-shadow:

0 20px 50px rgba(139,92,246,.25);

}



/* CATEGORY */

.category{

text-align:center;

font-size:20px;

}


.category span{

font-size:45px;

display:block;

margin-bottom:15px;

}



/* Product Images */

.product-img{

width:100%;

height:250px;

object-fit:cover;

border-radius:20px;

}



/* Responsive */

@media(max-width:900px){

.hero{

flex-direction:column;

text-align:center;

}


.hero-text{

width:100%;

}


.hero-text h1{

font-size:45px;

}


.hero-image img{

width:330px;

height:430px;

margin-top:50px;

}


.search{

display:none;

}

.nav-links{

display:none;

}

}


</style>

</head>


<body>


<!-- NAVBAR -->

<nav class="navbar">


<div class="logo">

IntelliCart

</div>


<div class="search">

<input placeholder="Search anything with AI...">

</div>



<div class="nav-links">

<a href="#">Home</a>

<a href="#">Shop</a>

<a href="#">AI Assistant</a>

<a href="#">Contact</a>

</div>


</nav>



<!-- HERO -->

<div class="hero">


<div class="hero-text">


<h1>

The Future Of

<br>

<span class="gradient-text">

Smart Shopping

</span>

</h1>


<p>

An AI powered luxury shopping experience that understands your style, budget and preferences.

</p>


<button class="primary-btn">

Explore Collection

</button>


</div>



<div class="hero-image">


<img src="https://images.unsplash.com/photo-1483985988355-763728e1935b?w=900">


<div class="float-card card-one">

🔥 Flash Deal

<br>

40% OFF Today

</div>



<div class="float-card card-two">

⭐ AI Pick

<br>

Best Match Found

</div>


</div>


</div>





<!-- CATEGORY SECTION -->


<section>


<h2 class="section-title">

Explore Categories

</h2>



<div class="grid">


<div class="glass-card category">

<span>👗</span>

Fashion

</div>


<div class="glass-card category">

<span>💻</span>

Electronics

</div>



<div class="glass-card category">

<span>💄</span>

Beauty

</div>



<div class="glass-card category">

<span>🏠</span>

Home

</div>



<div class="glass-card category">

<span>⚽</span>

Sports

</div>



</div>


</section>
<!-- FLASH DEALS SECTION -->

<section>

<h2 class="section-title">
🔥 Flash Deals
</h2>


<div class="grid">


<div class="glass-card">

<h3>Nike Air Collection</h3>

<p>
Limited edition sneakers with premium comfort.
</p>

<h2 style="color:#00ffff">
₹6,999
</h2>

<button class="primary-btn">
Grab Deal
</button>

</div>



<div class="glass-card">

<h3>Apple Smart Watch</h3>

<p>
AI recommended wearable technology.
</p>

<h2 style="color:#00ffff">
₹29,999
</h2>

<button class="primary-btn">
Buy Now
</button>

</div>



<div class="glass-card">

<h3>Luxury Fashion Kit</h3>

<p>
AI curated fashion bundle.
</p>

<h2 style="color:#00ffff">
₹4,999
</h2>

<button class="primary-btn">
Explore
</button>

</div>



</div>

</section>





<!-- TRENDING PRODUCTS -->


<section>


<h2 class="section-title">

⭐ Trending Products

</h2>



<div class="grid">



<div class="glass-card">


<img class="product-img"

src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=700">


<h3>

Premium Sneakers

</h3>


<p>

Nike inspired sports footwear

</p>


<h2 style="color:#00ffff">

₹7,499

</h2>


<button class="primary-btn">

Add To Cart

</button>


</div>





<div class="glass-card">


<img class="product-img"

src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=700">


<h3>

Smart Watch

</h3>


<p>

AI health tracking technology

</p>


<h2 style="color:#00ffff">

₹12,999

</h2>


<button class="primary-btn">

Add To Cart

</button>


</div>







<div class="glass-card">


<img class="product-img"

src="https://images.unsplash.com/photo-1445205170230-053b83016050?w=700">


<h3>

Luxury Fashion

</h3>


<p>

Latest premium trends

</p>


<h2 style="color:#00ffff">

₹3,999

</h2>


<button class="primary-btn">

Add To Cart

</button>


</div>








<div class="glass-card">


<img class="product-img"

src="https://images.unsplash.com/photo-1525507119028-ed4c629a60a3?w=700">


<h3>

Designer Collection

</h3>


<p>

Personalized AI styling

</p>


<h2 style="color:#00ffff">

₹8,999

</h2>


<button class="primary-btn">

Shop Now

</button>


</div>




</div>



</section>







<!-- AI SHOPPING ASSISTANT -->


<section>


<div class="glass-card"

style="
text-align:center;
padding:70px;
background:
linear-gradient(135deg,#111,#28134d);
">


<h2 class="section-title">

🤖 IntelliCart AI Assistant

</h2>


<p style="
font-size:20px;
color:#ccc;
">


Your personal shopping expert.

Ask AI to find products,
compare prices,
analyze reviews and suggest the best choice.


</p>



<br><br>



<div id="watsonx-orchestrate">


<!-- 
=================================================

PASTE IBM watsonx Orchestrate widget script HERE

Example:

<script>
window.wxOConfiguration = {

orchestrationID:
"YOUR_ID"

}

</script>

=================================================
-->


<h3>

IBM watsonx Orchestrate Widget Area

</h3>


<p>

AI assistant will appear here

</p>


</div>



</div>



</section>







<!-- AI FEATURES -->


<section>


<h2 class="section-title">

Why IntelliCart?

</h2>



<div class="grid">



<div class="glass-card">

<h2>
🧠
</h2>

<h3>
AI Recommendations
</h3>

<p>

Understands your taste and suggests perfect products.

</p>

</div>





<div class="glass-card">

<h2>
💰
</h2>

<h3>
Smart Price Analysis
</h3>

<p>

Find the best deals and predict price drops.

</p>

</div>





<div class="glass-card">

<h2>
⚡
</h2>

<h3>
Instant Comparison
</h3>

<p>

Compare products based on value and quality.

</p>

</div>



</div>


</section>
<!-- PRODUCT COMPARISON -->

<section>

<h2 class="section-title">
⚖️ AI Product Comparison
</h2>


<div class="glass-card">

<table style="
width:100%;
border-collapse:collapse;
color:white;
text-align:center;
">


<tr>
<th>Feature</th>
<th>Product A</th>
<th>Product B</th>
<th>AI Winner</th>
</tr>


<tr>
<td>Price</td>
<td>₹15,999</td>
<td>₹18,999</td>
<td>Product A</td>
</tr>


<tr>
<td>Performance</td>
<td>⭐⭐⭐⭐</td>
<td>⭐⭐⭐⭐⭐</td>
<td>Product B</td>
</tr>


<tr>
<td>Value Score</td>
<td>89%</td>
<td>94%</td>
<td>Product B</td>
</tr>


</table>


</div>


</section>





<!-- SMART INSIGHTS -->


<section>


<h2 class="section-title">

📈 Smart Shopping Insights

</h2>



<div class="grid">


<div class="glass-card">

<h2>
📊
</h2>

<h3>
Price Prediction
</h3>

<p>
AI predicts whether you should buy now or wait.
</p>

</div>



<div class="glass-card">

<h2>
🎯
</h2>

<h3>
Personal Style
</h3>

<p>
AI learns your fashion preferences.
</p>

</div>




<div class="glass-card">

<h2>
🚀
</h2>

<h3>
Trending Analysis
</h3>

<p>
Discover products before they become popular.
</p>

</div>



</div>


</section>








<!-- TESTIMONIALS -->


<section>


<h2 class="section-title">

💬 Customer Experience

</h2>



<div class="grid">


<div class="glass-card">

⭐⭐⭐⭐⭐

<br><br>

"Feels like having a personal shopping expert."

<br><br>

- Rahul

</div>



<div class="glass-card">

⭐⭐⭐⭐⭐

<br><br>

"The AI recommendations are surprisingly accurate."

<br><br>

- Priya

</div>



<div class="glass-card">

⭐⭐⭐⭐⭐

<br><br>

"Premium design and smooth experience."

<br><br>

- Arjun

</div>


</div>


</section>








<!-- FAQ -->


<section>


<h2 class="section-title">

❓ Frequently Asked Questions

</h2>



<div class="glass-card faq">


<h3>
What is IntelliCart?
</h3>

<p>
IntelliCart is an AI powered shopping assistant that helps users find, compare and purchase products intelligently.
</p>


<br>


<h3>
How does AI help shopping?
</h3>

<p>
It analyses preferences, prices, reviews and trends to recommend better choices.
</p>


<br>


<h3>
Can I connect IBM watsonx Orchestrate?
</h3>

<p>
Yes. Paste your IBM widget script inside the AI Assistant section.
</p>


</div>


</section>







<!-- NEWSLETTER -->


<section>


<div class="glass-card"

style="
text-align:center;
">


<h2 class="section-title">

📞 Stay Updated

</h2>



<p>

Get AI shopping recommendations and exclusive deals.

</p>


<br>


<input

placeholder="Enter your email"

style="
padding:15px;
width:300px;
border-radius:30px;
border:none;
outline:none;
">


<button class="primary-btn">

Subscribe

</button>



</div>


</section>







<!-- FOOTER -->


<footer style="

padding:50px 8%;

background:#000;

text-align:center;

border-top:1px solid #222;

">


<h2 class="logo">

IntelliCart

</h2>


<br>


<p>

AI Powered Luxury Shopping Experience

</p>


<br>


<p style="color:#777">

© 2026 IntelliCart. All Rights Reserved.

</p>


</footer>









<!-- JAVASCRIPT ANIMATIONS -->


<script>


// Scroll reveal animation


const cards=document.querySelectorAll(
".glass-card,.hero-text,.hero-image"
);



const observer=new IntersectionObserver(entries=>{


entries.forEach(entry=>{


if(entry.isIntersecting){

entry.target.style.opacity="1";

entry.target.style.transform="translateY(0)";

}


});


},{

threshold:.15

});



cards.forEach(card=>{


card.style.opacity="0";

card.style.transform="translateY(50px)";

card.style.transition="1s";


observer.observe(card);


});






// Product hover glow


document.querySelectorAll(".glass-card")
.forEach(card=>{


card.addEventListener(
"mousemove",
e=>{


card.style.boxShadow=

`0 20px 60px rgba(139,92,246,.35)`;


});


card.addEventListener(
"mouseleave",
()=>{


card.style.boxShadow="";


});


});






// AI Search Demo


document.querySelector(".search input")
.addEventListener("keypress",
function(e){


if(e.key==="Enter"){


alert(
"🤖 AI is analysing your shopping request..."
);


}


});



</script>

<script>
  window.wxOConfiguration = {
    orchestrationID: "e8711d968d0041a19efce693a1e4364c_7feac89b-a118-4d94-b350-fc726f4b7a6b",
    hostURL: "https://au-syd.watson-orchestrate.cloud.ibm.com",
    rootElementID: "root",
    deploymentPlatform: "ibmcloud",
    crn: "crn:v1:bluemix:public:watsonx-orchestrate:au-syd:a/e8711d968d0041a19efce693a1e4364c:7feac89b-a118-4d94-b350-fc726f4b7a6b::",
    chatOptions: {
        agentId: "a00a1458-dd81-4085-8d36-f68cd79f8bad", 
    }
  };
  setTimeout(function () {
    const script = document.createElement('script');
    script.src = `${window.wxOConfiguration.hostURL}/wxochat/wxoLoader.js?embed=true`;
    script.addEventListener('load', function () {
        wxoLoader.init();
    });
    document.head.appendChild(script);
  }, 0);                     
</script>

</body>

</html>
