<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Palpites CLC</title>

<style>
body{
font-family: Arial;
background:#111;
color:white;
text-align:center;
}

h1{
color:#00ff88;
}

table{
margin:auto;
border-collapse:collapse;
width:90%;
margin-top:20px;
}

th,td{
border:1px solid #444;
padding:8px;
}

th{
background:#222;
}

input{
width:60px;
}

button{
background:#00ff88;
border:none;
padding:6px 10px;
cursor:pointer;
}

.pontuacao{
margin-top:30px;
font-size:20px;
}
</style>
</head>

<body>

<h1>Site de Palpites</h1>

<h2>Adicionar Jogo</h2>

<input id="time1" placeholder="Time 1">
<input id="time2" placeholder="Time 2">
<button onclick="adicionarJogo()">Adicionar</button>

<h2>Jogos</h2>

<table id="tabelaJogos">
<tr>
<th>Jogo</th>
<th>Endrick</th>
<th>Vinicius</th>
<th>Resultado</th>
<th>Salvar</th>
</tr>
</table>

<div class="pontuacao">

<h2>Pontuação</h2>

<p>Endrick: <span id="pEndrick">0</span></p>
<p>Vinicius: <span id="pVinicius">0</span></p>

</div>

<script>

let jogos=[]

function adicionarJogo(){

let t1=document.getElementById("time1").value
let t2=document.getElementById("time2").value

let tabela=document.getElementById("tabelaJogos")

let linha=tabela.insertRow()

linha.insertCell(0).innerHTML=t1+" x "+t2

linha.insertCell(1).innerHTML=
`<input id="e${jogos.length}1"> -
<input id="e${jogos.length}2">`

linha.insertCell(2).innerHTML=
`<input id="v${jogos.length}1"> -
<input id="v${jogos.length}2">`

linha.insertCell(3).innerHTML=
`<input id="r${jogos.length}1"> -
<input id="r${jogos.length}2">`

linha.insertCell(4).innerHTML=
`<button onclick="calcular(${jogos.length})">OK</button>`

jogos.push({})
}

function calcular(id){

let e1=document.getElementById("e"+id+"1").value
let e2=document.getElementById("e"+id+"2").value

let v1=document.getElementById("v"+id+"1").value
let v2=document.getElementById("v"+id+"2").value

let r1=document.getElementById("r"+id+"1").value
let r2=document.getElementById("r"+id+"2").value

let pE=parseInt(document.getElementById("pEndrick").innerText)
let pV=parseInt(document.getElementById("pVinicius").innerText)

if(e1==r1 && e2==r2){
pE++
}

if(v1==r1 && v2==r2){
pV++
}

document.getElementById("pEndrick").innerText=pE
document.getElementById("pVinicius").innerText=pV

}

</script>

</body>
</html>
