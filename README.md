# CHL-eSports-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CHL eSports</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#0d0d0d;
color:white;
}

header{
background:linear-gradient(90deg,#7b2ff7,#f107a3);
padding:20px;
text-align:center;
}

.logo{
font-size:40px;
font-weight:bold;
}

.tagline{
margin-top:10px;
font-size:18px;
}

.hero{
padding:80px 20px;
text-align:center;
}

.hero h1{
font-size:50px;
margin-bottom:20px;
}

.hero p{
font-size:20px;
color:#ccc;
}

.prizes{
display:flex;
justify-content:center;
gap:20px;
padding:30px;
flex-wrap:wrap;
}

.card{
background:#1a1a1a;
padding:20px;
border-radius:15px;
width:200px;
text-align:center;
border:1px solid #7b2ff7;
}

.form-section{
max-width:500px;
margin:auto;
padding:30px;
}

form{
background:#1a1a1a;
padding:25px;
border-radius:15px;
}

input{
width:100%;
padding:12px;
margin:10px 0;
border:none;
border-radius:8px;
}

button{
width:100%;
padding:12px;
background:#7b2ff7;
color:white;
border:none;
border-radius:8px;
font-size:18px;
cursor:pointer;
}

button:hover{
opacity:0.9;
}

footer{
text-align:center;
padding:20px;
margin-top:30px;
background:#111;
}
</style>
</head>

<body>

<header>
<div class="logo">CHL eSports</div>
<div class="tagline">Where Champions Rise</div>
</header>

<section class="hero">
<h1>FREE FIRE TOURNAMENT</h1>
<p>Register now and compete for cash prizes.</p>
</section>

<section class="prizes">

<div class="card">
<h2>🥇 1st</h2>
<h1>₹100</h1>
</div>

<div class="card">
<h2>🥈 2nd</h2>
<h1>₹50</h1>
</div>

<div class="card">
<h2>🥉 3rd</h2>
<h1>₹20</h1>
</div>

</section>

<section class="form-section">

<form>

<h2 style="text-align:center;margin-bottom:20px;">
Tournament Registration
</h2>

<input type="text" placeholder="Player Name" required>

<input type="text" placeholder="Free Fire UID" required>

<input type="tel" placeholder="Mobile Number" required>

<input type="file" required>

<button type="submit">
Register Now
</button>

</form>

</section>

<footer>
© 2026 CHL eSports | All Rights Reserved
</footer>

</body>
</html>