<!DOCTYPE html>
<html>
<head>

<title>Purple Desk Operations Portal</title>

<style>

body{
font-family: Arial;
background:#f4f6fb;
margin:0;
}

header{
background:#5c2d91;
color:white;
padding:20px;
text-align:center;
}

nav{
background:white;
padding:10px;
display:flex;
gap:15px;
justify-content:center;
box-shadow:0 2px 6px rgba(0,0,0,0.1);
}

nav button{
padding:10px 15px;
border:none;
background:#eee;
cursor:pointer;
border-radius:5px;
}

nav button:hover{
background:#5c2d91;
color:white;
}

.container{
padding:20px;
}

.card{
background:white;
padding:20px;
border-radius:10px;
margin-bottom:20px;
box-shadow:0 2px 8px rgba(0,0,0,0.1);
}

input,textarea,select{
width:100%;
padding:8px;
margin-top:5px;
margin-bottom:10px;
}

button.primary{
background:#5c2d91;
color:white;
padding:10px;
border:none;
cursor:pointer;
}

.kb-item{
border-bottom:1px solid #eee;
padding:10px 0;
}

</style>

</head>

<body>

<header>

<h1>Purple Desk Command Center</h1>

<input id="search" placeholder="Search Knowledge Base..." onkeyup="searchKB()">

</header>

<nav>

<button onclick="showPage('kb')">Knowledge Base</button>
<button onclick="showPage('callbacks')">Callbacks</button>
<button onclick="showPage('promotions')">Promotions</button>
<button onclick="showPage('scripts')">Agent Scripts</button>

</nav>

<div class="container">

<div id="kb" class="card">

<h2>Knowledge Base</h2>

<div id="kbList"></div>

<h3>Add Article</h3>

<input id="title" placeholder="Title">
<select id="category">
<option>Booking</option>
<option>Membership</option>
<option>Promotion</option>
<option>Policy</option>
</select>

<textarea id="content" placeholder="Process / Notes"></textarea>

<button class="primary" onclick="addArticle()">Add Article</button>

</div>

<div id="callbacks" class="card" style="display:none">

<h2>Callback Tracker</h2>

<input id="customer" placeholder="Customer Name">
<input id="phone" placeholder="Phone">

<button class="primary" onclick="addCallback()">Add Callback</button>

<div id="callbackList"></div>

</div>

<div id="promotions" class="card" style="display:none">

<h2>Active Promotions</h2>

<input id="promoTitle" placeholder="Promo Name">
<textarea id="promoDesc" placeholder="Promo Details"></textarea>

<button class="primary" onclick="addPromo()">Add Promotion</button>

<div id="promoList"></div>

</div>

<div id="scripts" class="card" style="display:none">

<h2>Agent Scripts</h2>

<input id="scriptTitle" placeholder="Situation">
<textarea id="scriptText" placeholder="Script"></textarea>

<button class="primary" onclick="addScript()">Add Script</button>

<div id="scriptList"></div>

</div>

</div>

<script>

let kb=[]
let callbacks=[]
let promos=[]
let scripts=[]

function showPage(page){

document.getElementById("kb").style.display="none"
document.getElementById("callbacks").style.display="none"
document.getElementById("promotions").style.display="none"
document.getElementById("scripts").style.display="none"

document.getElementById(page).style.display="block"

}

function addArticle(){

let title=document.getElementById("title").value
let category=document.getElementById("category").value
let content=document.getElementById("content").value

kb.push({title,category,content})

renderKB()

}

function renderKB(){

let list=document.getElementById("kbList")
list.innerHTML=""

kb.forEach(a=>{

let div=document.createElement("div")
div.className="kb-item"

div.innerHTML="<b>"+a.title+"</b> ("+a.category+")<br>"+a.content

list.appendChild(div)

})

}

function searchKB(){

let value=document.getElementById("search").value.toLowerCase()

let list=document.getElementById("kbList")
list.innerHTML=""

kb.filter(a=>a.title.toLowerCase().includes(value))
.forEach(a=>{

let div=document.createElement("div")
div.className="kb-item"

div.innerHTML="<b>"+a.title+"</b> ("+a.category+")<br>"+a.content

list.appendChild(div)

})

}

function addCallback(){

let name=document.getElementById("customer").value
let phone=document.getElementById("phone").value

callbacks.push({name,phone})

let list=document.getElementById("callbackList")

let div=document.createElement("div")
div.innerHTML=name+" - "+phone

list.appendChild(div)

}

function addPromo(){

let title=document.getElementById("promoTitle").value
let desc=document.getElementById("promoDesc").value

promos.push({title,desc})

let list=document.getElementById("promoList")

let div=document.createElement("div")
div.innerHTML="<b>"+title+"</b><br>"+desc

list.appendChild(div)

}

function addScript(){

let title=document.getElementById("scriptTitle").value
let text=document.getElementById("scriptText").value

scripts.push({title,text})

let list=document.getElementById("scriptList")

let div=document.createElement("div")
div.innerHTML="<b>"+title+"</b><br>"+text

list.appendChild(div)

}

</script>

</body>
</html>
