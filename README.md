<!doctype html>
<html lang="uz">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>TURANCOIN Mini App</title>
<style>
:root{--bg:#071426;--panel:#10233d;--panel2:#142d4b;--text:#edf5ff;--muted:#9bb0c9;--gold:#f4c65e;--blue:#53b8ff;--line:#24415f}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at top,#12345a 0,#071426 55%);font:15px system-ui,Arial;color:var(--text)}
.app{max-width:520px;margin:auto;min-height:100vh;padding:18px 15px 90px}
header{display:flex;justify-content:space-between;align-items:center;margin:4px 0 18px}
.brand{font-weight:900;letter-spacing:1px;font-size:22px}.brand span{color:var(--gold)}
select,button{font:inherit;border:0;border-radius:12px;padding:10px 12px}
select{background:var(--panel2);color:var(--text)}
.card{background:linear-gradient(145deg,var(--panel),#0d1d32);border:1px solid var(--line);border-radius:19px;padding:17px;margin:12px 0;box-shadow:0 10px 24px #0003}
.hero{text-align:center;padding:23px 16px}.coin{width:76px;height:76px;border-radius:50%;display:grid;place-items:center;margin:0 auto 10px;background:linear-gradient(145deg,#ffe49a,#b98222);color:#13243a;font-size:29px;font-weight:1000;border:4px solid #ffedb8;box-shadow:0 0 28px #e8b94c55}
h1{font-size:22px;margin:6px 0}h2{font-size:17px;margin:0 0 12px}p{color:var(--muted);margin:7px 0;line-height:1.45}
.balance{font-size:32px;font-weight:900;color:var(--gold);margin:8px 0}
.btn{background:linear-gradient(90deg,#2d9de8,#4dc4ff);color:#04182a;font-weight:800;cursor:pointer;width:100%;margin-top:9px}
.btn.gold{background:linear-gradient(90deg,#e9b84b,#ffe39a)}.btn.ghost{background:#203b59;color:var(--text);border:1px solid #355777}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.stat{background:#0b1a2d;border-radius:13px;padding:12px}.stat b{display:block;font-size:18px;color:var(--gold)}
.row{display:flex;justify-content:space-between;gap:10px;align-items:center;padding:11px 0;border-bottom:1px solid var(--line)}.row:last-child{border:0}
.tag{font-size:12px;color:#9bd8ff;background:#173b5d;padding:5px 8px;border-radius:20px}
nav{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:min(520px,100%);display:flex;justify-content:space-around;background:#08182aee;border-top:1px solid var(--line);padding:9px 4px calc(9px + env(safe-area-inset-bottom));backdrop-filter:blur(10px)}
nav button{background:transparent;color:var(--muted);font-size:12px;padding:7px 8px}nav button.active{color:var(--gold)}
section{display:none}section.active{display:block}.small{font-size:12px}.notice{border-left:3px solid var(--gold);padding:9px 12px;background:#182b40;border-radius:8px;color:#c9d7e8;font-size:12px}
input{width:100%;padding:12px;border-radius:10px;background:#08182a;border:1px solid var(--line);color:white;margin:6px 0}
</style></head>
<body><main class="app">
<header><div class="brand">TURAN<span>COIN ♾</span></div><select id="lang" aria-label="Language"><option value="uz">🇺🇿 O‘zbek</option><option value="ru">🇷🇺 Русский</option><option value="en">🇬🇧 English</option><option value="tr">🇹🇷 Türkçe</option><option value="fa">🇮🇷 فارسی</option><option value="hi">🇮🇳 हिन्दी</option></select></header>

<section id="home" class="active">
<div class="card hero"><div class="coin">T</div><h1>TURANCOIN</h1><p data-i="tagline">Hamjamiyatga qo‘shiling. Vazifalarni bajaring. Ball to‘plang.</p><div class="balance" id="balance">1,250 TURAN</div><span class="tag">TEST MODE • TON</span></div>
<div class="card"><h2 data-i="wallet">TON hamyon</h2><p id="walletStatus" data-i="notConnected">Hamyon ulanmagan</p><button class="btn" onclick="connectWallet()" data-i="connect">TON Wallet ulash</button><p class="small" data-i="walletNote">Demo: tugma haqiqiy hamyonni ulamaydi. TON Connect integratsiyasi keyingi texnik bosqichda qo‘shiladi.</p></div>
<div class="grid"><div class="stat"><span data-i="points">Ballar</span><b id="points">1,250</b></div><div class="stat"><span data-i="vip">VIP holati</span><b>VIP</b></div></div>
<div class="card"><h2 data-i="daily">Kunlik bonus</h2><p data-i="dailyDesc">Har kuni kirib demo ball oling.</p><button class="btn gold" onclick="claimDaily()" data-i="claim">Bonusni olish</button></div>
</section>

<section id="tasks"><div class="card"><h2 data-i="tasksTitle">Vazifalar</h2>
<div class="row"><div><b data-i="profileTask">Profilni ko‘rish</b><p class="small" data-i="profileDesc">Demo vazifa</p></div><button class="btn" style="width:auto" onclick="reward(50)" data-i="do">Bajarish +50</button></div>
<div class="row"><div><b>YouTube Quiz</b><p class="small" data-i="quizDesc">Videodan keyin savolga javob berish</p></div><button class="btn" style="width:auto" onclick="quiz()" data-i="answer">Javob berish</button></div>
<div class="row"><div><b data-i="hourly">Soatlik bonus</b><p class="small" data-i="hourlyDesc">Sinov bonusi</p></div><button class="btn" style="width:auto" onclick="reward(10)" data-i="get">Olish +10</button></div>
</div></section>

<section id="friends"><div class="card"><h2 data-i="refTitle">Do‘stlarni taklif qiling</h2><p data-i="refDesc">Sizning demo taklif kodingiz:</p><div class="balance" style="font-size:24px">TURAN-4821</div><button class="btn" onclick="copyCode()" data-i="copy">Kodni nusxalash</button><p class="small" id="copyStatus"></p></div></section>

<section id="vip"><div class="card"><h2 data-i="vipTitle">VIP a’zolik</h2><div class="coin" style="width:58px;height:58px;font-size:20px">★</div><h1 style="text-align:center;color:var(--gold)">TURAN VIP</h1><p data-i="vipDesc">Bitta VIP darajasi: qo‘shimcha vazifalar, hamjamiyat belgisi va bonus imkoniyatlari.</p><div class="notice" data-i="vipNote">Bu demo rejim. Pullik obuna va real mukofotlar yoqilmagan.</div><button class="btn ghost" onclick="alert('VIP demo status: active')" data-i="vipStatus">VIP holatini ko‘rish</button></div></section>

<section id="rank"><div class="card"><h2 data-i="rankTitle">Reyting jadvali</h2><div class="row"><b>🥇 TURAN_FAN</b><span>8,420</span></div><div class="row"><b>🥈 ALP_ER</b><span>6,900</span></div><div class="row"><b>🥉 YOU</b><span id="rankPoints">1,250</span></div><p class="small" data-i="rankNote">Namuna ma’lumotlar — server reytingi emas.</p></div></section>

<section id="profile"><div class="card"><h2 data-i="profileTitle">Profil</h2><div class="row"><span data-i="telegram">Telegram foydalanuvchisi</span><b id="user">Demo User</b></div><div class="row"><span data-i="referrals">Takliflar</span><b>0</b></div><div class="row"><span data-i="language">Til</span><b id="langName">O‘zbek</b></div></div><div class="card"><h2 data-i="admin">Admin paneli (demo)</h2><p data-i="adminDesc">Faqat sinov uchun. Haqiqiy token chiqarmaydi.</p><input id="mintAmount" type="number" min="1" placeholder="Demo ball miqdori"><button class="btn gold" onclick="mintDemo()" data-i="mint">Demo ball qo‘shish</button><p class="small" id="adminMsg"></p></div></section>

<div class="notice" style="margin-top:14px" data-i="disclaimer">DIQQAT: Bu faqat brauzer prototipi. Haqiqiy Telegram avtorizatsiyasi, TON Connect, server, token va admin xavfsizligi hali ulanmagan. Bu yerda ko‘rsatilgan ballar haqiqiy kriptoaktiv emas.</div>
</main>
<nav>
<button class="active" onclick="show('home',this)">🏠<br><span data-i="navHome">Bosh sahifa</span></button>
<button onclick="show('tasks',this)">📋<br><span data-i="navTasks">Vazifalar</span></button>
<button onclick="show('friends',this)">🤝<br><span data-i="navFriends">Do‘stlar</span></button>
<button onclick="show('vip',this)">💎<br>VIP</button>
<button onclick="show('rank',this)">🏆<br><span data-i="navRank">Reyting</span></button>
<button onclick="show('profile',this)">👤<br><span data-i="navProfile">Profil</span></button>
</nav>
<script>
let points=Number(localStorage.getItem('turan_points')||1250),daily=false;
const translations={
uz:{tagline:"Hamjamiyatga qo‘shiling. Vazifalarni bajaring. Ball to‘plang.",wallet:"TON hamyon",notConnected:"Hamyon ulanmagan",connect:"TON Wallet ulash",walletNote:"Demo: tugma haqiqiy hamyonni ulamaydi. TON Connect integratsiyasi keyingi texnik bosqichda qo‘shiladi.",points:"Ballar",vip:"VIP holati",daily:"Kunlik bonus",dailyDesc:"Har kuni kirib demo ball oling.",claim:"Bonusni olish",tasksTitle:"Vazifalar",profileTask:"Profilni ko‘rish",profileDesc:"Demo vazifa",do:"Bajarish +50",quizDesc:"Videodan keyin savolga javob berish",answer:"Javob berish",hourly:"Soatlik bonus",hourlyDesc:"Sinov bonusi",get:"Olish +10",refTitle:"Do‘stlarni taklif qiling",refDesc:"Sizning demo taklif kodingiz:",copy:"Kodni nusxalash",vipTitle:"VIP a’zolik",vipDesc:"Bitta VIP darajasi: qo‘shimcha vazifalar, hamjamiyat belgisi va bonus imkoniyatlari.",vipNote:"Bu demo rejim. Pullik obuna va real mukofotlar yoqilmagan.",vipStatus:"VIP holatini ko‘rish",rankTitle:"Reyting jadvali",rankNote:"Namuna ma’lumotlar — server reytingi emas.",profileTitle:"Profil",telegram:"Telegram foydalanuvchisi",referrals:"Takliflar",language:"Til",admin:"Admin paneli (demo)",adminDesc:"Faqat sinov uchun. Haqiqiy token chiqarmaydi.",mint:"Demo ball qo‘shish",disclaimer:"DIQQAT: Bu faqat brauzer prototipi. Haqiqiy Telegram avtorizatsiyasi, TON Connect, server, token va admin xavfsizligi hali ulanmagan. Bu yerda ko‘rsatilgan ballar haqiqiy kriptoaktiv emas.",navHome:"Bosh sahifa",navTasks:"Vazifalar",navFriends:"Do‘stlar",navRank:"Reyting",navProfile:"Profil"},
ru:{tagline:"Присоединяйтесь к сообществу, выполняйте задания и копите баллы.",wallet:"TON-кошелёк",notConnected:"Кошелёк не подключён",connect:"Подключить TON Wallet",walletNote:"Демо: кнопка не подключает настоящий кошелёк. TON Connect добавляется на следующем этапе.",points:"Баллы",vip:"Статус VIP",daily:"Ежедневный бонус",dailyDesc:"Получайте демо-баллы за ежедневный вход.",claim:"Получить бонус",tasksTitle:"Задания",profileTask:"Посмотреть профиль",profileDesc:"Демо-задание",do:"Выполнить +50",quizDesc:"Ответить на вопрос после видео",answer:"Ответить",hourly:"Почасовой бонус",hourlyDesc:"Тестовый бонус",get:"Получить +10",refTitle:"Пригласить друзей",refDesc:"Ваш демо-код:",copy:"Скопировать код",vipTitle:"VIP-подписка",vipDesc:"Один VIP-уровень: дополнительные задания, значок сообщества и бонусные возможности.",vipNote:"Демо-режим. Платная подписка и реальные награды отключены.",vipStatus:"Посмотреть VIP",rankTitle:"Таблица рейтинга",rankNote:"Пример данных, не серверный рейтинг.",profileTitle:"Профиль",telegram:"Пользователь Telegram",referrals:"Приглашения",language:"Язык",admin:"Панель администратора (демо)",adminDesc:"Только для теста. Не выпускает настоящий токен.",mint:"Добавить демо-баллы",disclaimer:"ВНИМАНИЕ: Это только браузерный прототип. Telegram-авторизация, TON Connect, сервер, токен и защита админ-панели ещё не подключены. Баллы не являются криптоактивом.",navHome:"Главная",navTasks:"Задания",navFriends:"Друзья",navRank:"Рейтинг",navProfile:"Профиль"},
en:{tagline:"Join the community. Complete tasks. Collect points.",wallet:"TON wallet",notConnected:"Wallet not connected",connect:"Connect TON Wallet",walletNote:"Demo: this button does not connect a real wallet. TON Connect will be integrated in a later step.",points:"Points",vip:"VIP status",daily:"Daily bonus",dailyDesc:"Claim demo points for checking in.",claim:"Claim bonus",tasksTitle:"Tasks",profileTask:"View profile",profileDesc:"Demo task",do:"Complete +50",quizDesc:"Answer a question after a video",answer:"Answer",hourly:"Hourly bonus",hourlyDesc:"Test bonus",get:"Get +10",refTitle:"Invite friends",refDesc:"Your demo invite code:",copy:"Copy code",vipTitle:"VIP membership",vipDesc:"One VIP tier: extra tasks, a community badge and bonus opportunities.",vipNote:"Demo mode. Paid subscription and real rewards are disabled.",vipStatus:"View VIP status",rankTitle:"Leaderboard",rankNote:"Sample data — not a server leaderboard.",profileTitle:"Profile",telegram:"Telegram user",referrals:"Referrals",language:"Language",admin:"Admin panel (demo)",adminDesc:"Testing only. Does not mint real tokens.",mint:"Add demo points",disclaimer:"NOTICE: Browser prototype only. Telegram authentication, TON Connect, backend, token and admin security are not connected. Points shown here are not crypto assets.",navHome:"Home",navTasks:"Tasks",navFriends:"Friends",navRank:"Rank",navProfile:"Profile"}
};
function update(){document.getElementById('balance').textContent=points.toLocaleString()+' TURAN';document.getElementById('points').textContent=points.toLocaleString();document.getElementById('rankPoints').textContent=points.toLocaleString();localStorage.setItem('turan_points',points)}
function reward(n){points+=n;update();alert('Demo: +'+n+' points')}
function claimDaily(){if(daily){alert('Daily demo bonus already claimed.');return}daily=true;reward(100)}
function quiz(){if(confirm('Demo quiz: TURANCOIN qaysi tarmoq uchun rejalashtirilgan?')){reward(25)}}
function connectWallet(){alert('TON Connect hali ulanmagan. Bu prototipda haqiqiy hamyon ulanishi yo‘q.')}
function copyCode(){navigator.clipboard?.writeText('TURAN-4821');document.getElementById('copyStatus').textContent='TURAN-4821'}
function mintDemo(){let n=Number(document.getElementById('mintAmount').value);if(!Number.isInteger(n)||n<1){alert('Enter a positive whole number');return}points+=n;update();document.getElementById('adminMsg').textContent='Demo points added: '+n}
function show(id,btn){document.querySelectorAll('main section').forEach(s=>s.classList.remove('active'));document.getElementById(id).classList.add('active');document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));btn.classList.add('active')}
document.getElementById('lang').addEventListener('change',e=>{let l=e.target.value,t=translations[l]||translations.en;document.querySelectorAll('[data-i]').forEach(el=>{let k=el.dataset.i;if(t[k])el.textContent=t[k]});document.getElementById('langName').textContent=e.target.options[e.target.selectedIndex].text});
update();
</script></body></html>
