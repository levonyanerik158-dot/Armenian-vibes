<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#173d35">
<title>ARMENIA VIBES</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#faf9f5;color:#24352f}
header{padding:18px 6%;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;background:white}
.logo{font-size:22px;font-weight:bold;color:#174b3d}
nav{display:flex;gap:12px;align-items:center;flex-wrap:wrap}
nav a{text-decoration:none;color:#33443c;font-size:14px}
select,button{cursor:pointer}
#language{padding:9px;border:1px solid #ddd;border-radius:8px;background:white}
.hero{padding:65px 7%;background:linear-gradient(90deg,#102e28dd,#102e2840),url('https://images.unsplash.com/photo-1605649487212-47bdab064df7?w=1500') center/cover;color:white}
.hero h1{font-size:40px;max-width:550px}
.hero p{font-size:17px}
section{padding:40px 6%}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:22px}
.card{background:white;border-radius:14px;overflow:hidden;box-shadow:0 4px 18px #0001}
.card img{width:100%;height:190px;object-fit:cover}
.info{padding:17px}
.info h3{margin:12px 0}
.location{color:#78837b;font-size:14px}
.price{font-size:19px;font-weight:bold;margin:14px 0}
button{background:#1c5847;color:white;border:0;border-radius:8px;padding:13px 18px;font-weight:bold}
.card button{width:100%}
.about{background:#edf1e9}
.owner{background:#173d35;color:white;text-align:center;padding:40px 20px}
footer{text-align:center;padding:25px;color:#777}
.modal{display:none;position:fixed;inset:0;background:#0009;z-index:5;align-items:center;justify-content:center;padding:15px}
.modal-box{background:white;border-radius:15px;padding:24px;width:100%;max-width:420px;max-height:90vh;overflow:auto}
.modal-box input,.modal-box select{width:100%;padding:13px;margin:8px 0 15px;border:1px solid #ddd;border-radius:8px}
.modal-box label{font-size:14px;font-weight:bold}
.close{float:right;background:#eee;color:#333}
.submit{width:100%;background:#16834a}
@media(max-width:600px){.hero h1{font-size:31px}nav a{font-size:12px}}
</style>
</head>
<body>
<header>
<div class="logo">ARMENIA VIBES</div>
<nav>
<a href="#homes" data-t="navHomes">Жильё</a>
<a href="#about" data-t="navAbout">О нас</a>
<a href="#owner" data-t="navOwners">Владельцам</a>
<select id="language" onchange="changeLanguage(this.value)">
<option value="ru">Русский</option>
<option value="hy">Հայերեն</option>
<option value="en">English</option>
</select>
</nav>
</header>

<div class="hero">
<h1 data-t="heroTitle">Открой Армению. Почувствуй атмосферу.</h1>
<p data-t="heroText">Найди место для своего идеального отдыха.</p>
<button onclick="document.getElementById('homes').scrollIntoView({behavior:'smooth'})" data-t="find">Найти жильё</button>
</div>

<section id="homes">
<h2 data-t="popular">Популярное жильё</h2>
<p data-t="demo">Примеры жилья для демонстрации сайта.</p>
<div class="cards">
<div class="card">
<img src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?w=800" alt="Apartment">
<div class="info"><h3 data-t="house1">Уютная квартира</h3><p class="location" data-t="city1">Ереван, Армения</p><div class="price">15 000 ֏ / ночь</div><button onclick="book(0)" data-t="book">Забронировать</button></div>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1449158743715-0a90ebb6d2d8?w=800" alt="House">
<div class="info"><h3 data-t="house2">Дом среди природы</h3><p class="location" data-t="city2">Дилижан, Армения</p><div class="price">25 000 ֏ / ночь</div><button onclick="book(1)" data-t="book">Забронировать</button></div>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1613490493576-7fde63acd811?w=800" alt="Villa">
<div class="info"><h3 data-t="house3">Вилла для отдыха</h3><p class="location" data-t="city3">Севан, Армения</p><div class="price">45 000 ֏ / ночь</div><button onclick="book(2)" data-t="book">Забронировать</button></div>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1510798831971-661eb04b3739?w=800" alt="Mountain house">
<div class="info"><h3 data-t="house4">Горный уют</h3><p class="location" data-t="city4">Цахкадзор, Армения</p><div class="price">30 000 ֏ / ночь</div><button onclick="book(3)" data-t="book">Забронировать</button></div>
</div>
</div>
</section>

<section class="about" id="about">
<h2 data-t="why">Почему Armenia Vibes?</h2>
<p data-t="aboutText">Находи уютные квартиры, дома и виллы для отдыха по всей Армении.</p>
</section>

<section class="owner" id="owner">
<h2 data-t="ownerTitle">У вас есть жильё?</h2>
<p data-t="ownerText">Станьте партнёром Armenia Vibes!</p>
<p data-t="contact">Свяжитесь с нами через WhatsApp.</p>
<a id="partnerLink" href="https://wa.me/37498198987" target="_blank" rel="noopener"><button data-t="partner">Стать партнёром</button></a>
</section>

<footer>© 2026 ARMENIA VIBES · Discover Armenia</footer>

<div class="modal" id="booking">
<div class="modal-box">
<button class="close" onclick="closeBooking()" data-t="close">Закрыть ✕</button>
<h2 data-t="bookingTitle">Заявка на бронирование</h2>
<p id="property"></p>
<form onsubmit="sendBooking(event)">
<label for="name" data-t="yourName">Ваше имя</label>
<input id="name" required placeholder="Введите имя">
<label for="arrival" data-t="arrival">Дата заезда</label>
<input id="arrival" type="date" required>
<label for="departure" data-t="departure">Дата выезда</label>
<input id="departure" type="date" required>
<label for="guests" data-t="guests">Количество гостей</label>
<select id="guests"><option>1</option><option selected>2</option><option>3</option><option>4</option><option>5</option><option>6</option></select>
<button class="submit" type="submit" data-t="send">Отправить в WhatsApp</button>
</form>
</div>
</div>

<script>
const translations={
ru:{
navHomes:"Жильё",navAbout:"О нас",navOwners:"Владельцам",
heroTitle:"Открой Армению. Почувствуй атмосферу.",
heroText:"Найди место для своего идеального отдыха.",
find:"Найти жильё",popular:"Популярное жильё",
demo:"Примеры жилья для демонстрации сайта.",
house1:"Уютная квартира",house2:"Дом среди природы",
house3:"Вилла для отдыха",house4:"Горный уют",
city1:"Ереван, Армения",city2:"Дилижан, Армения",
city3:"Севан, Армения",city4:"Цахкадзор, Армения",
book:"Забронировать",why:"Почему Armenia Vibes?",
aboutText:"Находи уютные квартиры, дома и виллы для отдыха по всей Армении.",
ownerTitle:"У вас есть жильё?",ownerText:"Станьте партнёром Armenia Vibes!",
contact:"Свяжитесь с нами через WhatsApp.",
partner:"Стать партнёром",close:"Закрыть ✕",
bookingTitle:"Заявка на бронирование",yourName:"Ваше имя",
arrival:"Дата заезда",departure:"Дата выезда",guests:"Количество гостей",
send:"Отправить в WhatsApp",placeholder:"Введите имя",
error:"Проверьте имя и даты. Выезд должен быть позже заезда.",
message:"Здравствуйте! Хочу оставить заявку на бронирование через Armenia Vibes.",
property:"Жильё",name:"Имя",in:"Заезд",out:"Выезд",count:"Гостей"
},
hy:{
navHomes:"Կացարաններ",navAbout:"Մեր մասին",navOwners:"Սեփականատերերին",
heroTitle:"Բացահայտեք Հայաստանը։ Զգացեք մթնոլորտը։",
heroText:"Գտեք ձեր կատարյալ հանգստի վայրը։",
find:"Գտնել կացարան",popular:"Հանրաճանաչ կացարաններ",
demo:"Կացարանների ցուցադրական օրինակներ։",
house1:"Հարմարավետ բնակարան",house2:"Տուն բնության գրկում",
house3:"Հանգստի վիլլա",house4:"Լեռնային հարմարավետություն",
city1:"Երևան, Հայաստան",city2:"Դիլիջան, Հայաստան",
city3:"Սևան, Հայաստան",city4:"Ծաղկաձոր, Հայաստան",
book:"Ամրագրել",why:"Ինչո՞ւ Armenia Vibes",
aboutText:"Գտեք հարմարավետ բնակարաններ, տներ և վիլլաներ Հայաստանում։",
ownerTitle:"Ունե՞ք կացարան",ownerText:"Դարձեք Armenia Vibes-ի գործընկեր։",
contact:"Կապ հաստատեք մեզ հետ WhatsApp-ով։",
partner:"Դառնալ գործընկեր",close:"Փակել ✕",
bookingTitle:"Ամրագրման հայտ",yourName:"Ձեր անունը",
arrival:"Ժամանման ամսաթիվ",departure:"Մեկնման ամսաթիվ",guests:"Հյուրերի քանակը",
send:"Ուղարկել WhatsApp-ով",placeholder:"Մուտքագրեք անունը",
error:"Ստուգեք անունն ու ամսաթվերը։ Մեկնման օրը պետք է ուշ լինի ժամանումից։",
message:"Բարև ձեզ։ Ցանկանում եմ ամրագրման հայտ ուղարկել Armenia Vibes-ի միջոցով։",
property:"Կացարան",name:"Անուն",in:"Ժամանում",out:"Մեկնում",count:"Հյուրեր"
},
en:{
navHomes:"Stays",navAbout:"About us",navOwners:"For owners",
heroTitle:"Discover Armenia. Feel the atmosphere.",
heroText:"Find a place for your perfect getaway.",
find:"Find a stay",popular:"Popular stays",
demo:"Sample properties for website demonstration.",
house1:"Cozy apartment",house2:"House in nature",
house3:"Holiday villa",house4:"Mountain retreat",
city1:"Yerevan, Armenia",city2:"Dilijan, Armenia",
city3:"Sevan, Armenia",city4:"Tsaghkadzor, Armenia",
book:"Book now",why:"Why Armenia Vibes?",
aboutText:"Find cozy apartments, houses and villas for your stay across Armenia.",
ownerTitle:"Do you have a property?",ownerText:"Become an Armenia Vibes partner!",
contact:"Contact us through WhatsApp.",
partner:"Become a partner",close:"Close ✕",
bookingTitle:"Booking request",yourName:"Your name",
arrival:"Check-in date",departure:"Check-out date",guests:"Number of guests",
send:"Send via WhatsApp",placeholder:"Enter your name",
error:"Please check your name and dates. Check-out must be after check-in.",
message:"Hello! I would like to send a booking request through Armenia Vibes.",
property:"Property",name:"Name",in:"Check-in",out:"Check-out",count:"Guests"
}
};
const properties=[
["Уютная квартира — Ереван","Cozy apartment — Yerevan","Հարմարավետ բնակարան — Երևան"],
["Дом среди природы — Дилижан","House in nature — Dilijan","Տուն բնության գրկում — Դիլիջան"],
["Вилла для отдыха — Севан","Holiday villa — Sevan","Հանգստի վիլլա — Սևան"],
["Горный уют — Цахкадзор","Mountain retreat — Tsaghkadzor","Լեռնային հանգստավայր — Ծաղկաձոր"]
];
let lang="ru",selectedProperty=0;
function changeLanguage(value){
lang=value;
document.documentElement.lang=value;
document.querySelectorAll("[data-t]").forEach(el=>{
const key=el.getAttribute("data-t");
el.textContent=translations[value][key];
});
document.getElementById("name").placeholder=translations[value].placeholder;
if(document.getElementById("booking").style.display==="flex"){
document.getElementById("property").textContent=properties[selectedProperty][["ru","en","hy"].indexOf(value)];
}
}
function book(index){
selectedProperty=index;
document.getElementById("property").textContent=properties[index][["ru","en","hy"].indexOf(lang)];
document.getElementById("booking").style.display="flex";
}
function closeBooking(){document.getElementById("booking").style.display="none";}
function sendBooking(event){
event.preventDefault();
const t=translations[lang];
const name=document.getElementById("name").value.trim();
const arrival=document.getElementById("arrival").value;
const departure=document.getElementById("departure").value;
const guests=document.getElementById("guests").value;
if(!name||!arrival||!departure||arrival>=departure){alert(t.error);return;}
const property=properties[selectedProperty][["ru","en","hy"].indexOf(lang)];
const message=t.message+"\n"+t.property+": "+property+"\n"+t.name+": "+name+"\n"+t.in+": "+arrival+"\n"+t.out+": "+departure+"\n"+t.count+": "+guests;
window.open("https://wa.me/37498198987?text="+encodeURIComponent(message),"_blank");
}
</script>
</body>
</html>
