<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Bino ❤️ Thalia</title>

<style>

body{
background:black;
color:white;
font-family:Arial;
text-align:center;
overflow-x:hidden;
}

h1{
margin-top:20px;
font-size:45px;
}

#contador{
font-size:70px;
margin:40px;
color:red;
text-shadow:0 0 20px red;
}

button{
padding:15px 30px;
font-size:20px;
border:none;
border-radius:10px;
background:red;
color:white;
cursor:pointer;
transition:0.3s;
}

button:hover{
transform:scale(1.1);
}

.surpresa{
display:none;
font-size:25px;
margin-top:30px;
}

.slider{
width:90%;
max-width:400px;
margin:auto;
overflow:hidden;
border-radius:20px;
}

.slides{
display:flex;
width:500%;
animation:slide 20s infinite;
}

.slides img{
width:100%;
}

@keyframes slide{

0%{margin-left:0}
20%{margin-left:0}

25%{margin-left:-100%}
45%{margin-left:-100%}

50%{margin-left:-200%}
70%{margin-left:-200%}

75%{margin-left:-300%}
90%{margin-left:-300%}

100%{margin-left:-400%}

}

.heart{
position:fixed;
top:-10px;
font-size:20px;
animation:fall linear forwards;
}

@keyframes fall{
to{
transform:translateY(110vh);
}
}

</style>
</head>

<body>

<h1>Bino ❤️ Thalia</h1>

<div id="contador"></div>

<button onclick="mostrarSurpresa()">Clique aqui ❤️</button>

<div class="surpresa" id="surpresa">
Thalia... você é o amor da minha vida.  
Eu morreria por você. ❤️
</div>

<br><br>

<div class="slider">
<div class="slides">
<img src="foto1.jpg">
<img src="foto2.jpg">
<img src="foto3.jpg">
<img src="foto4.jpg">
<img src="foto5.jpg">
</div>
</div>

<audio autoplay loop>
<source src="musica.mp3" type="audio/mpeg">
</audio>

<script>

const dataInicio = new Date("2026-03-08")

function atualizarContador(){

const agora = new Date()
const diff = agora - dataInicio

const dias = Math.floor(diff/(1000*60*60*24))
const horas = Math.floor(diff/(1000*60*60))%24
const minutos = Math.floor(diff/(1000*60))%60
const segundos = Math.floor(diff/1000)%60

document.getElementById("contador").innerHTML =
`${dias}d ${horas}h ${minutos}m ${segundos}s`
}

setInterval(atualizarContador,1000)

function mostrarSurpresa(){
document.getElementById("surpresa").style.display="block"
}

function criarCoracao(){

const heart = document.createElement("div")
heart.classList.add("heart")

const hearts=["❤️","🖤"]

heart.innerHTML=hearts[Math.floor(Math.random()*2)]

heart.style.left=Math.random()*100+"vw"
heart.style.animationDuration=(3+Math.random()*5)+"s"

document.body.appendChild(heart)

setTimeout(()=>{
heart.remove()
},8000)

}

setInterval(criarCoracao,300)

</script>

</body>
</html>
index.html
foto1.jpg
foto2.jpg
foto3.jpg
foto4.jpg
foto5.jpg
musica.mp3
