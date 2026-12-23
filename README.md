# FANY-TZ
<!DOCTYPE html>
<html lang="sw">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GEORGE APP - FANY TZ</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#020617;color:white;min-height:100vh}
header{padding:20px;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:24px;font-weight:bold;color:#38bdf8}
.btn{background:#2563eb;color:white;border:none;padding:12px 20px;border-radius:10px;cursor:pointer;font-weight:bold}
.btn2{background:transparent;border:1px solid #38bdf8;color:#38bdf8;padding:12px 20px;border-radius:10px;cursor:pointer}
.green{background:#16a34a;color:white;border:none;padding:14px;border-radius:10px;cursor:pointer;font-weight:bold;flex:1}
.red{background:#dc2626;color:white;border:none;padding:14px;border-radius:10px;cursor:pointer;font-weight:bold;flex:1}
.hero{text-align:center;padding:60px 20px}
.hero h1{font-size:42px;margin-bottom:15px}
.hero h1 span{color:#38bdf8}
.hero p{color:#94a3b8;margin-bottom:30px}
.card{background:#0f172a;border:1px solid #1e3a8a;max-width:400px;margin:30px auto;padding:25px;border-radius:15px;display:none}
.card h2{text-align:center;margin-bottom:20px}
input{width:100%;padding:13px;margin:8px 0;border-radius:10px;border:1px solid #334155;background:#020617;color:white}
.card .btn{width:100%;margin-top:10px}
.link{text-align:center;margin-top:15px;color:#38bdf8;cursor:pointer}
.features{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:15px;padding:20px;max-width:900px;margin:auto}
.box{background:#0f172a;padding:20px;border-radius:15px;text-align:center;border:1px solid #1e293b}
.row{display:flex;gap:10px;margin-top:10px}
#history{margin-top:15px;color:#94a3b8;font-size:14px}
#history div{padding:8px;border-bottom:1px solid #1e293b}
</style>
</head>
<body>
<header>
<div class="logo">FANY TZ</div>
<div>
<button class="btn2" onclick="show('login')">Login</button>
<button class="btn" onclick="show('register')">Register</button>
</div>
</header>

<div id="home">
<div class="hero">
<h1>Karibu <span>GEORGE APP</span></h1>
<p>Website ya kisasa ya FANY TZ. Jiunge sasa, ingia na uanze kutumia dashboard yako.</p>
<button class="btn" onclick="show('register')">Anza Sasa</button>
</div>
<div class="features">
<div class="box">🔐<h3>Salama</h3><p>Login na OTP</p></div>
<div class="box">⚡<h3>Haraka</h3><p>Inafanya kazi simuni</p></div>
<div class="box">📊<h3>Dashboard</h3><p>Angalia akaunti yako</p></div>
</div>
</div>

<div class="card" id="register">
<h2>Jisajili</h2>
<input id="rname" placeholder="Jina lako">
<input id="rphone" placeholder="Namba ya simu">
<input type="password" placeholder="Password">
<button class="btn" onclick="sendOTP()">Tuma OTP</button>
<div class="link" onclick="show('login')">Tayari una akaunti? Login</div>
</div>

<div class="card" id="otp">
<h2>Weka OTP</h2>
<p style="text-align:center;color:#94a3b8">Demo OTP ni: <b style="color:#38bdf8">1234</b></p>
<input id="otpcode" placeholder="Weka OTP">
<button class="btn" onclick="verifyOTP()">Thibitisha</button>
</div>

<div class="card" id="login">
<h2>Login</h2>
<input placeholder="Namba ya simu">
<input type="password" placeholder="Password">
<button class="btn" onclick="show('dashboard')">Ingia</button>
<div class="link" onclick="show('register')">Huna akaunti? Register</div>
</div>

<div class="card" id="dashboard">
<h2>Dashboard Yangu</h2>
<p>Karibu, <b id="username">George</b> 👋</p><br>
<div class="box">💰 Salio<br><h2 id="balance">TSh 0</h2></div>
<input id="amount" type="number" placeholder="Weka kiasi, mfano 10000">
<div class="row">
<button class="green" onclick="deposit()">➕ Weka Pesa</button>
<button class="red" onclick="withdraw()">➖ Toa Pesa</button>
</div>
<br>
<div class="box">📱 Akaunti<br>Active ✅</div>
<div id="history"><h3 style="color:white">Miamala</h3></div>
<br>
<button class="btn" onclick="show('home')">Logout</button>
</div>

<script>
let balance=0;
function show(id){
document.getElementById('home').style.display=id=='home'?'block':'none';
['register','login','otp','dashboard'].forEach(x=>{
document.getElementById(x).style.display=x==id?'block':'none';
});
window.scrollTo(0,0);
}
function sendOTP(){
let name=document.getElementById('rname').value;
if(name)document.getElementById('username').innerText=name;
alert('OTP imetumwa! Demo code: 1234');
show('otp');
}
function verifyOTP(){
if(document.getElementById('otpcode').value=='1234'){alert('Umefanikiwa!');show('dashboard');}
else{alert('OTP sio sahihi, jaribu 1234');}
}
function updateBalance(){
document.getElementById('balance').innerText='TSh '+balance.toLocaleString();
}
function addHistory(text){
let div=document.createElement('div');
div.innerText=text;
document.getElementById('history').appendChild(div);
}
function deposit(){
let amt=Number(document.getElementById('amount').value);
if(!amt||amt<=0){alert('Weka kiasi sahihi');return;}
balance+=amt;updateBalance();
addHistory('➕ Umeweka TSh '+amt.toLocaleString());
alert('Umeweka TSh '+amt.toLocaleString()+' kwa mafanikio!');
document.getElementById('amount').value='';
}
function withdraw(){
let amt=Number(document.getElementById('amount').value);
if(!amt||amt<=0){alert('Weka kiasi sahihi');return;}
if(amt>balance){alert('Salio halitoshi!');return;}
balance-=amt;updateBalance();
addHistory('➖ Umetoa TSh '+amt.toLocaleString());
alert('Umetoa TSh '+amt.toLocaleString()+' kwa mafanikio!');
document.getElementById('amount').value='';
}
</script>
</body>
</html>
