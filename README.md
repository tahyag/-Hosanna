# -Hosanna
Random Generator Website
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Random Generator Hub</title>

<style>
body{
    font-family: Arial, sans-serif;
    background:#f4f6f9;
    margin:0;
    padding:20px;
}

.container{
    max-width:800px;
    margin:auto;
}

h1{
    text-align:center;
    color:#333;
}

.card{
    background:white;
    padding:20px;
    margin:20px 0;
    border-radius:12px;
    box-shadow:0 2px 8px rgba(0,0,0,0.1);
}

button{
    background:#007bff;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:8px;
    cursor:pointer;
    font-size:16px;
}

button:hover{
    opacity:0.9;
}

.result{
    margin-top:15px;
    font-size:20px;
    font-weight:bold;
    color:#222;
}

input{
    padding:10px;
    width:100%;
    margin-bottom:10px;
    border:1px solid #ccc;
    border-radius:8px;
}
</style>
</head>

<body>

<div class="container">

<h1>🎲 Random Generator Hub</h1>

<div class="card">
<h2>Random Number Generator</h2>
<button onclick="randomNumber()">Generate Number</button>
<div id="numberResult" class="result"></div>
</div>

<div class="card">
<h2>Random Name Generator</h2>
<button onclick="randomName()">Generate Name</button>
<div id="nameResult" class="result"></div>
</div>

<div class="card">
<h2>Random Password Generator</h2>
<button onclick="randomPassword()">Generate Password</button>
<div id="passwordResult" class="result"></div>
</div>

<div class="card">
<h2>Random Quote Generator</h2>
<button onclick="randomQuote()">Generate Quote</button>
<div id="quoteResult" class="result"></div>
</div>

</div>

<script>

function randomNumber(){
    let num = Math.floor(Math.random() * 1000) + 1;
    document.getElementById("numberResult").innerText = num;
}

const names = [
"Alex","John","Mary","David","Sophia",
"Emma","Michael","Daniel","Grace","James"
];

function randomName(){
    let name = names[Math.floor(Math.random()*names.length)];
    document.getElementById("nameResult").innerText = name;
}

function randomPassword(){
    let chars =
    "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%";
    
    let password = "";

    for(let i=0;i<12;i++){
        password += chars.charAt(
            Math.floor(Math.random()*chars.length)
        );
    }

    document.getElementById("passwordResult").innerText = password;
}

const quotes = [
"Success starts with action.",
"Small steps every day create big results.",
"Believe in yourself.",
"Stay consistent and keep learning.",
"Opportunities are created by effort."
];

function randomQuote(){
    let quote = quotes[Math.floor(Math.random()*quotes.length)];
    document.getElementById("quoteResult").innerText = quote;
}

</script>

</body>
</html>
