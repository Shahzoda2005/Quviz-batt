# Quviz-batt
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Quiz Battle — Axborot tizimlari</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{--bg:#0b1020;--panel:#151e32;--panel2:#202d47;--blue:#5685ff;--green:#20bd8b;--red:#ed5c73;--text:#f4f6ff;--muted:#a5b1c9}
body{font-family:Arial,sans-serif;background:var(--bg);color:var(--text);min-height:100vh}
header{background:#111a2d;padding:15px 5%;display:flex;justify-content:space-between;align-items:center;gap:10px;position:sticky;top:0;z-index:5;border-bottom:1px solid #2c3851}
.logo{font-size:20px;font-weight:bold}.logo span{color:#78a0ff}
.container{max-width:1150px;margin:auto;padding:20px 15px}
nav{display:flex;gap:7px;overflow-x:auto;padding:5px 0 17px}
nav button{white-space:nowrap;background:var(--panel);color:var(--muted);padding:11px 13px;border-radius:9px}
nav button.active,nav button:hover{background:var(--blue);color:white}
h1{font-size:25px;margin:10px 0 15px}h2{font-size:20px;margin-bottom:13px}h3{font-size:16px;margin-bottom:8px}
p{color:var(--muted);line-height:1.5}
button,input,select,textarea{font:inherit}
button{cursor:pointer;border:0}
.btn{background:var(--blue);color:white;padding:11px 15px;border-radius:9px;margin-top:10px;font-weight:bold}
.btn.green{background:#159b73}.btn.red{background:#c7445b}.btn.gray{background:#35435f}
.btn:disabled{opacity:.4;cursor:not-allowed}
input,select,textarea{width:100%;background:#0d1629;color:white;border:1px solid #35435f;border-radius:9px;padding:12px;margin:7px 0 13px}
label{font-size:13px;color:#c6d0e3}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px}
.card{background:var(--panel);border:1px solid #293650;border-radius:14px;padding:17px}
.hero{background:linear-gradient(120deg,#29488f,#653e9b);padding:25px;border-radius:16px;margin:10px 0 20px}
.hero p{color:#e3eaff}
.icon{font-size:27px;margin-bottom:10px}
.stat{font-size:27px;font-weight:bold;color:#82a8ff;margin-top:7px}
.badge{display:inline-block;background:#263d70;color:#c5d8ff;padding:5px 9px;border-radius:20px;font-size:11px;margin:5px 0}
.small{font-size:12px;color:var(--muted)}
.notice{padding:12px;background:#20365b;border-radius:9px;color:#d4e2ff;margin:13px 0;font-size:13px}
.hidden{display:none!important}
.login{max-width:430px;margin:50px auto;padding:25px;background:var(--panel);border-radius:16px}
.question{background:var(--panel);padding:20px;border-radius:14px;margin:15px 0}
.option{display:block;width:100%;text-align:left;background:var(--panel2);color:white;padding:13px;border-radius:9px;margin:9px 0;border:1px solid #35435f}
.option.selected{background:#294c91;border-color:#82a8ff}
.option.correct{background:#145b49;border-color:var(--green)}
.option.wrong{background:#692d40;border-color:var(--red)}
.progress{height:8px;background:#293650;border-radius:10px;overflow:hidden;margin:12px 0}
.progress div{height:100%;background:var(--green)}
.timer{color:#ffce78;font-weight:bold;font-size:18px}
table{width:100%;border-collapse:collapse;font-size:13px}
td,th{padding:11px;border-bottom:1px solid #303c55;text-align:left}
canvas{width:100%;max-height:300px;background:#101a2e;border-radius:12px;margin:12px 0}
footer{text-align:center;color:var(--muted);padding:25px;font-size:12px}
.row{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
.empty{text-align:center;padding:25px;color:var(--muted)}
@media(max-width:550px){header{padding:12px}.container{padding:13px 11px}h1{font-size:22px}}
</style>
</head>
<body>

<header>
 <div class="logo">⚔ QUIZ <span>BATTLE</span></div>
 <div id="headerUser" class="small">Axborot tizimlari</div>
</header>

<div id="loginScreen" class="login">
 <div class="logo">⚔ QUIZ <span>BATTLE</span></div>
 <h2 style="margin-top:20px">Platformaga kirish</h2>
 <p>Axborot tizimlari yo‘nalishi bo‘yicha bilimlar bellashuvi.</p>
 <label>Ism va familiya</label>
 <input id="loginName" placeholder="Ism Familiya">
 <label>Guruh</label>
 <input id="loginGroup" placeholder="Masalan: ATT-21">
 <label>Rol</label>
 <select id="loginRole">
  <option value="student">Talaba</option>
  <option value="teacher">O‘qituvchi</option>
 </select>
 <button class="btn" style="width:100%" onclick="login()">Kirish</button>
 <p class="small" style="margin-top:12px">Onlayn server sozlanmagan bo‘lsa, mahalliy demo rejimi ishlaydi.</p>
</div>

<div id="app" class="hidden">
 <div class="container">
  <nav id="nav">
   <button class="active" onclick="page('home',this)">🏠 Bosh sahifa</button>
   <button onclick="page('profile',this)">👤 Kabinetim</button>
   <button onclick="page('subjects',this)">📚 Fanlar</button>
   <button onclick="page('games',this)">🎮 O‘yinlar</button>
   <button onclick="page('rating',this)">🏆 Reyting</button>
   <button onclick="page('stats',this)">📈 Statistika</button>
   <button onclick="page('history',this)">📊 Natijalar</button>
   <button id="teacherTab" onclick="page('teacher',this)">👨‍🏫 O‘qituvchi</button>
  </nav>
  <main id="content"></main>
 </div>
</div>
<footer>QUIZ BATTLE © 2026 | Axborot tizimlari va texnologiyalari</footer>

<script>
/* SUPABASE SOZLAMALARI:
   Supabase -> Project Settings -> API bo‘limidan oling.
*/
const SUPABASE_URL="SUPABASE_PROJECT_URL";
const SUPABASE_KEY="SUPABASE_ANON_PUBLIC_KEY";

let sb=null,online=false;
if(window.supabase && SUPABASE_URL.startsWith("https://") &&
   SUPABASE_KEY!=="SUPABASE_ANON_PUBLIC_KEY"){
 try{
  sb=window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
  online=true;
 }catch(e){console.log(e)}
}

const subjects=[
 ["Dasturlash asoslari","💻","Algoritmlar va dasturlash tillari"],
 ["Web dasturlash","🌐","HTML, CSS va JavaScript"],
 ["Ma’lumotlar bazasi","🗄️","SQL, MySQL va jadvallar"],
 ["Kompyuter tarmoqlari","🌍","IP, TCP/IP, router va server"],
 ["Axborot xavfsizligi","🔐","Shifrlash va autentifikatsiya"],
 ["Bulutli texnologiyalar","☁️","IaaS, PaaS, SaaS va data center"],
 ["Operatsion tizimlar","🖥️","Windows, Linux va tizim boshqaruvi"],
 ["Axborot tizimlarini loyihalash","📐","UML va tizim tahlili"],
 ["Kompyuter arxitekturasi","⚙️","CPU, RAM va qurilmalar"],
 ["Diskret tuzilmalar","🔢","To‘plamlar, graf va mantiq"],
 ["Ehtimollik nazariyasi","🎲","Ehtimollik va statistika"],
 ["Sun’iy intellekt","🤖","AI va Machine Learning"],
 ["REST API va HTTP","🔗","Server va mijoz so‘rovlari"],
 ["Mobil ilovalar yaratish","📱","Android va React Native"],
 ["Dasturiy injiniring","🧩","Dastur yaratish va testlash"]
];

const sample={
"Dasturlash asoslari":[
 ["Algoritm nima?",["Masalani yechish ketma-ketligi","Kompyuter qurilmasi","Dasturlash tili","Operatsion tizim"],0],
 ["JavaScriptda o‘zgaruvchi e’lon qilish uchun qaysi kalit so‘z ishlatiladi?",["let","style","html","body"],0]
],
"Web dasturlash":[
 ["HTML nima uchun ishlatiladi?",["Veb sahifa tuzilishini yaratish","Ma’lumotlar bazasini boshqarish","Tarmoqni sozlash","Antivirus yaratish"],0],
 ["CSS vazifasi nima?",["Sahifani bezash","Serverni yoqish","Ma’lumotni shifrlash","Faylni siqish"],0]
],
"Ma’lumotlar bazasi":[
 ["SQL nima?",["Ma’lumotlar bazasi bilan ishlash tili","Rasm muharriri","Operatsion tizim","Brauzer"],0],
 ["SELECT operatori nima qiladi?",["Ma’lumotlarni tanlaydi","Jadvalni o‘chiradi","Kompyuterni yoqadi","Rangni o‘zgartiradi"],0]
],
"Kompyuter tarmoqlari":[
 ["IP manzil nima?",["Tarmoqdagi qurilma manzili","Kompyuter nomi","Fayl kengaytmasi","Dastur kodi"],0],
 ["Router vazifasi nima?",["Tarmoqlar orasida ma’lumot uzatish","Matn yozish","Rasm chizish","Faylni arxivlash"],0]
],
"Axborot xavfsizligi":[
 ["Autentifikatsiya nima?",["Foydalanuvchini tekshirish","Faylni nusxalash","Rasmni siqish","Tarmoqni o‘chirish"],0],
 ["Shifrlash nima?",["Ma’lumotni maxfiy ko‘rinishga o‘tkazish","Matnni chop etish","Faylni ochish","Rangni almashtirish"],0]
],
"Bulutli texnologiyalar":[
 ["IaaS nimani anglatadi?",["Infratuzilma xizmat sifatida","Internet dasturi","Axborot xavfsizligi","Ilova algoritmi"],0],
 ["SaaS nima?",["Dasturiy ta’minot xizmat sifatida","Server xotirasi","Tarmoq kabeli","Dasturlash tili"],0]
],
"Operatsion tizimlar":[
 ["Operatsion tizim vazifasi nima?",["Kompyuter resurslarini boshqarish","Faqat rasm chizish","Internet sotish","Matn tarjima qilish"],0],
 ["Linux qanday tizim?",["Operatsion tizim","Ma’lumotlar bazasi","Dasturlash muharriri","Router modeli"],0]
],
"Axborot tizimlarini loyihalash":[
 ["UML nima?",["Modellashtirish tili","Ma’lumotlar bazasi","Operatsion tizim","Antivirus"],0],
 ["Tizim tahlili nimani o‘rganadi?",["Tizim talablari va jarayonlarini","Monitor rangini","Klaviatura tugmalarini","Internet narxini"],0]
],
"Kompyuter arxitekturasi":[
 ["CPU nima?",["Markaziy protsessor","Tezkor xotira","Monitor","Sichqoncha"],0],
 ["RAM qanday xotira?",["Tezkor xotira","Optik disk","Doimiy arxiv","Tashqi monitor"],0]
],
"Diskret tuzilmalar":[
 ["Bo‘sh to‘plam qanday belgilanadi?",["∅","∞","∑","√"],0],
 ["Graf nimadan tashkil topadi?",["Uchlar va qirralardan","Faqat sonlardan","Faqat matnlardan","Ranglardan"],0]
],
"Ehtimollik nazariyasi":[
 ["Ehtimollik qiymati qaysi oraliqda bo‘ladi?",["0 dan 1 gacha","1 dan 10 gacha","-10 dan 10 gacha","Faqat 2"],0],
 ["Ishonchli hodisa ehtimoli nechaga teng?",["1","0","0.5","10"],0]
],
"Sun’iy intellekt":[
 ["AI nimani anglatadi?",["Sun’iy intellekt","Internet manzili","Kompyuter xotirasi","Tarmoq kabeli"],0],
 ["Machine Learning nima?",["Mashinali o‘rganish","Matn muharriri","Kompyuter qurilmasi","Operatsion tizim"],0]
],
"REST API va HTTP":[
 ["GET so‘rovi nima uchun ishlatiladi?",["Ma’lumot olish","Ma’lumotni o‘chirish","Serverni o‘chirish","Faylni siqish"],0],
 ["HTTP 404 kodi nimani bildiradi?",["Sahifa topilmadi","Muvaffaqiyatli bajarildi","Server ishga tushdi","Ruxsat berildi"],0]
],
"Mobil ilovalar yaratish":[
 ["React Native nima?",["Mobil ilova yaratish texnologiyasi","Ma’lumotlar bazasi","Antivirus","Tarmoq protokoli"],0],
 ["useState nima?",["Reactda holatni boshqarish hooki","CSS xususiyati","HTML tegi","Server manzili"],0]
],
"Dasturiy injiniring":[
 ["Dasturiy injiniring nimani o‘rganadi?",["Dasturiy ta’minotni tizimli yaratish","Faqat rasm chizish","Faqat kompyuter yig‘ish","Internet qidiruvi"],0],
 ["Testlashdan maqsad nima?",["Xatolarni aniqlash","Rang tanlash","Monitorni sozlash","Fayl nomini o‘zgartirish"],0]
]
};

let db={questions:{},profiles:[],results:[]};
let current=null,activeQuestions=[],qIndex=0,score=0,chosen=null,timer=null,timeLeft=15;
let gameTimer=null,gamePool=[],gameIndex=0,gameScore=0;
let memoryHandler=null;

const $=id=>document.getElementById(id);
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const allSubjects=()=>[...subjects];

async function initDB(){
 if(!online){
  db=JSON.parse(localStorage.getItem("quiz_battle_local")||"null")||db;
  if(!Object.keys(db.questions).length)db.questions=structuredClone(sample);
  localSave();return;
 }
 try{
  let [q,p,r]=await Promise.all([
   sb.from("questions").select("*").order("id"),
   sb.from("profiles").select("*"),
   sb.from("results").select("*").order("created_at",{ascending:false})
  ]);
  if(q.error)throw q.error;if(p.error)throw p.error;if(r.error)throw r.error;
  db.questions={};
  q.data.forEach(x=>{
   if(!db.questions[x.subject])db.questions[x.subject]=[];
   db.questions[x.subject].push({id:x.id,prompt:x.prompt,options:x.options,correct:x.correct_index});
  });
  if(!q.data.length){
   let rows=[];
   Object.entries(sample).forEach(([subject,arr])=>arr.forEach(q=>rows.push({
    subject,prompt:q[0],options:q[1],correct_index:q[2],created_by:"Tizim"
   })));
   const ins=await sb.from("questions").insert(rows).select();
   if(ins.error)throw ins.error;
   ins.data.forEach(x=>{
    if(!db.questions[x.subject])db.questions[x.subject]=[];
    db.questions[x.subject].push({id:x.id,prompt:x.prompt,options:x.options,correct:x.correct_index});
   });
  }
  db.profiles=p.data;db.results=r.data;
 }catch(e){
  console.error(e);
  alert("Serverga ulanishda xatolik. Mahalliy rejimga o‘tiladi.");
  online=false;
  db=JSON.parse(localStorage.getItem("quiz_battle_local")||"null")||{questions:structuredClone(sample),profiles:[],results:[]};
 }
 localSave();
}
function localSave(){localStorage.setItem("quiz_battle_local",JSON.stringify(db))}
async function refreshDB(){
 if(!online)return;
 try{
  const [q,p,r]=await Promise.all([
   sb.from("questions").select("*").order("id"),
   sb.from("profiles").select("*"),
   sb.from("results").select("*").order("created_at",{ascending:false})
  ]);
  if(q.error||p.error||r.error)throw q.error||p.error||r.error;
  db.questions={};
  q.data.forEach(x=>{
   if(!db.questions[x.subject])db.questions[x.subject]=[];
   db.questions[x.subject].push({id:x.id,prompt:x.prompt,options:x.options,correct:x.correct_index});
  });
  db.profiles=p.data;db.results=r.data;localSave();
 }catch(e){console.error(e)}
}
async function login(){
 let name=$("loginName").value.trim(),group=$("loginGroup").value.trim()||"Guruh ko‘rsatilmagan";
 let role=$("loginRole").value;
 if(!name){alert("Ism va familiyangizni kiriting!");return}
 current={name,group,role,id:name.toLowerCase().replace(/\s+/g,"_")};
 await initDB();
 let profile={id:current.id,display_name:name,group_name:group,role};
 if(online){
  const {error}=await sb.from("profiles").upsert(profile);
  if(error)alert("Profil saqlanmadi: "+error.message);
 }
 let old=db.profiles.find(x=>x.id===current.id);
 if(old){old.display_name=name;old.group_name=group;old.role=role}
 else db.profiles.push(profile);
 localSave();
 $("loginScreen").classList.add("hidden");
 $("app").classList.remove("hidden");
 $("headerUser").textContent=name+" · "+(online?"☁ Onlayn":"● Demo");
 $("teacherTab").classList.toggle("hidden",role!=="teacher");
 page("home");
}
function logout(){
 clearInterval(timer);clearInterval(gameTimer);
 current=null;$("app").classList.add("hidden");$("loginScreen").classList.remove("hidden");
}
function page(name,btn){
 clearInterval(timer);clearInterval(gameTimer);
 document.querySelectorAll("nav button").forEach(x=>x.classList.remove("active"));
 if(btn)btn.classList.add("active");
 else $("nav").querySelector("button").classList.add("active");
 const c=$("content");
 if(name==="home")home(c);
 if(name==="profile")profile(c);
 if(name==="subjects")showSubjects(c);
 if(name==="games")games(c);
 if(name==="rating")rating(c);
 if(name==="stats")stats(c);
 if(name==="history")history(c);
 if(name==="teacher")teacher(c);
}
function resultsFor(name){return db.results.filter(x=>x.user_name===name)}
function pointsFor(name){return resultsFor(name).reduce((a,x)=>a+Number(x.points||0),0)}
function home(c){
 let mine=resultsFor(current.name),total=Object.values(db.questions).reduce((a,b)=>a+b.length,0);
 c.innerHTML=`<div class="hero"><h1>Xush kelibsiz, ${esc(current.name)}! 👋</h1>
 <p>Axborot tizimlari va texnologiyalari bo‘yicha bilimlaringizni sinab ko‘ring.</p>
 <button class="btn" onclick="page('subjects')">Test boshlash →</button></div>
 <div class="grid">
 <div class="card"><p>📚 Fanlar</p><div class="stat">${Object.keys(db.questions).length}</div></div>
 <div class="card"><p>📝 Savollar</p><div class="stat">${total}</div></div>
 <div class="card"><p>🏆 Jami ballim</p><div class="stat">${pointsFor(current.name)}</div></div>
 <div class="card"><p>📊 Urinishlarim</p><div class="stat">${mine.length}</div></div>
 </div><div class="notice">${online?"☁ Serverga ulangan. Natijalar umumiy bazada saqlanadi.":"● Mahalliy demo rejimi. Boshqa qurilmalar bilan ma’lumot almashilmaydi."}</div>
 <h2>Yo‘nalish fanlari</h2><div class="grid">${subjects.slice(0,4).map(s=>`<div class="card"><div class="icon">${s[1]}</div><h3>${s[0]}</h3><p>${s[2]}</p></div>`).join("")}</div>`;
}
function profile(c){
 let mine=resultsFor(current.name),best=mine.reduce((a,x)=>Math.max(a,Number(x.percent||0)),0);
 c.innerHTML=`<h1>👤 Talaba shaxsiy kabineti</h1><div class="grid">
 <div class="card"><div class="icon">👤</div><h3>${esc(current.name)}</h3><p>Guruh: ${esc(current.group)}</p><span class="badge">Talaba profili</span></div>
 <div class="card"><p>Umumiy ball</p><div class="stat">${pointsFor(current.name)}</div></div>
 <div class="card"><p>Testlar soni</p><div class="stat">${mine.filter(x=>x.activity_type==="Test").length}</div></div>
 <div class="card"><p>Eng yaxshi natija</p><div class="stat">${best}%</div></div>
 </div><h2 style="margin-top:22px">So‘nggi natijalar</h2>${resultTable(mine.slice().reverse().slice(0,5))}`;
}
function showSubjects(c){
 c.innerHTML=`<h1>📚 Axborot tizimlari fanlari</h1><p>Test topshirish uchun fanni tanlang.</p><div class="grid" style="margin-top:16px">
 ${Object.keys(db.questions).map((s,i)=>`<div class="card"><div class="icon">${subjects.find(x=>x[0]===s)?.[1]||"📘"}</div><h3>${esc(s)}</h3><p>${(db.questions[s]||[]).length} ta savol</p><button class="btn" onclick="startTest(${i})">Testni boshlash</button></div>`).join("")}</div>`;
 window.subjectList=Object.keys(db.questions);
}
async function startTest(i){
 let subject=window.subjectList?.[i]||Object.keys(db.questions)[i];
 if(online)await refreshDB();
 activeQuestions=(db.questions[subject]||[]).slice().sort(()=>Math.random()-.5);
 if(!activeQuestions.length){alert("Bu fanda savol yo‘q.");return}
 currentSubject=subject;qIndex=0;score=0;showQuestion();
}
let currentSubject="";
function showQuestion(){
 clearInterval(timer);
 if(qIndex>=activeQuestions.length){finishTest();return}
 chosen=null;timeLeft=15;
 let q=activeQuestions[qIndex],c=$("content");
 c.innerHTML=`<div class="row"><h2>${esc(currentSubject)}</h2><span class="timer" id="timer">⏱ 15</span></div>
 <div class="progress"><div style="width:${qIndex/activeQuestions.length*100}%;height:100%"></div></div>
 <p>Savol ${qIndex+1}/${activeQuestions.length} · Ball ${score}</p>
 <div class="question"><h2>${esc(q.prompt)}</h2>
 ${q.options.map((x,i)=>`<button class="option" id="op${i}" onclick="choose(${i})">${"ABCD"[i]}. ${esc(x)}</button>`).join("")}
 <button class="btn" id="next" disabled onclick="nextQuestion()">Keyingi savol →</button></div>`;
 timer=setInterval(()=>{timeLeft--;$("timer").textContent="⏱ "+timeLeft;if(timeLeft<=0)nextQuestion()},1000);
}
function choose(i){
 if(chosen!==null)return;
 chosen=i;
 document.querySelectorAll(".option").forEach((x,n)=>x.classList.toggle("selected",n===i));
 $("next").disabled=false;
}
function nextQuestion(){
 clearInterval(timer);
 if(qIndex>=activeQuestions.length)return;
 let q=activeQuestions[qIndex];
 if(chosen===q.correct)score+=10;
 qIndex++;showQuestion();
}
async function saveResult(subject,type,points,total){
 let row={user_name:current.name,group_name:current.group,subject,activity_type:type,points,total,percent:total?Math.round(points/total*100):0};
 if(online){
  const {error}=await sb.from("results").insert(row);
  if(error){alert("Natija serverga yozilmadi: "+error.message);return}
 }
 db.results.unshift({...row,created_at:new Date().toISOString()});
 let p=db.profiles.find(x=>x.id===current.id);
 if(p){p.display_name=current.name;p.group_name=current.group}
 localSave();
}
async function finishTest(){
 let total=activeQuestions.length*10,percent=Math.round(score/total*100);
 await saveResult(currentSubject,"Test",score,total);
 $("content").innerHTML=`<div class="card" style="text-align:center;padding:30px"><div style="font-size:55px">🏆</div>
 <h1>Test yakunlandi!</h1><h2>${esc(currentSubject)}</h2><div class="stat">${score} ball</div>
 <p>Natija: ${percent}% · To‘g‘ri javob: ${score/10}/${activeQuestions.length}</p>
 <button class="btn" onclick="page('subjects')">Boshqa fan</button>
 <button class="btn gray" onclick="page('history')">Natijalarim</button></div>`;
}
function teacher(c){
 if(current.role!=="teacher"){c.innerHTML="<h2>Bu bo‘lim o‘qituvchilar uchun.</h2>";return}
 let qs=Object.entries(db.questions).flatMap(([s,arr])=>arr.map(q=>({subject:s,q})));
 c.innerHTML=`<h1>👨‍🏫 O‘qituvchi kabineti</h1>
 <div class="grid">
 <div class="card"><p>Fanlar</p><div class="stat">${Object.keys(db.questions).length}</div></div>
 <div class="card"><p>Savollar</p><div class="stat">${qs.length}</div></div>
 <div class="card"><p>Talabalar</p><div class="stat">${db.profiles.filter(x=>x.role==="student").length}</div></div>
 <div class="card"><p>Topshirilgan ishlar</p><div class="stat">${db.results.length}</div></div></div>
 <div class="card" style="margin-top:16px"><h2>➕ Test savoli yaratish</h2>
 <label>Fan</label><select id="subjectChoice">${Object.keys(db.questions).map(s=>`<option>${esc(s)}</option>`).join("")}<option value="__new">+ Yangi fan</option></select>
 <div id="newSubjectBox" class="hidden"><label>Yangi fan nomi</label><input id="newSubject" placeholder="Fan nomi"></div>
 <label>Savol</label><textarea id="questionText" rows="2" placeholder="Savol matni"></textarea>
 ${["A","B","C","D"].map((x,i)=>`<label>${x} javob</label><input id="answer${i}" placeholder="${x} javob">`).join("")}
 <label>To‘g‘ri javob</label><select id="correctAnswer"><option value="0">A</option><option value="1">B</option><option value="2">C</option><option value="3">D</option></select>
 <button class="btn green" onclick="addQuestion()">Savolni saqlash</button></div>
 <h2 style="margin-top:22px">Savollarni boshqarish</h2>
 <div class="card"><table><tr><th>Fan</th><th>Savol</th><th>Amal</th></tr>
 ${qs.map((x,i)=>`<tr><td>${esc(x.subject)}</td><td>${esc(x.q.prompt)}</td><td><button class="btn red" style="margin:0" onclick="deleteQuestion(${i})">O‘chirish</button></td></tr>`).join("")}</table></div>
 <h2 style="margin-top:22px">Talabalar natijalari</h2><div class="card">${resultTable(db.results)}</div>`;
 $("subjectChoice").onchange=e=>$("newSubjectBox").classList.toggle("hidden",e.target.value!=="__new");
 window.teacherQuestionList=qs;
}
async function addQuestion(){
 let subject=$("subjectChoice").value;
 if(subject==="__new"){
  subject=$("newSubject").value.trim();
  if(!subject){alert("Fan nomini yozing.");return}
 }
 let prompt=$("questionText").value.trim();
 let options=[0,1,2,3].map(i=>$("answer"+i).value.trim());
 let correct=Number($("correctAnswer").value);
 if(!prompt||options.some(x=>!x)){alert("Barcha maydonlarni to‘ldiring.");return}
 let row={subject,prompt,options,correct_index:correct,created_by:current.name};
 if(online){
  const {data,error}=await sb.from("questions").insert(row).select().single();
  if(error){alert("Saqlash xatosi: "+error.message);return}
  row.id=data.id;
 }
 if(!db.questions[subject])db.questions[subject]=[];
 db.questions[subject].push({id:row.id,prompt,options,correct});
 subjects.push(...(!subjects.some(x=>x[0]===subject)?[[subject,"📘","O‘qituvchi yaratgan fan"]]:[]));
 localSave();alert("Savol saqlandi!");page("teacher");
}
async function deleteQuestion(i){
 let x=window.teacherQuestionList[i];
 if(!confirm("Ushbu savolni o‘chirasizmi?"))return;
 if(online&&x.q.id){
  const {error}=await sb.from("questions").delete().eq("id",x.q.id);
  if(error){alert(error.message);return}
 }
 db.questions[x.subject]=db.questions[x.subject].filter(q=>q!==x.q);
 localSave();page("teacher");
}
function resultTable(arr){
 if(!arr.length)return '<div class="empty">Hozircha natijalar mavjud emas.</div>';
 return `<table><tr><th>Talaba</th><th>Fan</th><th>Ball</th><th>Natija</th></tr>${arr.map(x=>`<tr><td>${esc(x.user_name)}</td><td>${esc(x.subject)}</td><td>${x.points}</td><td>${Math.round(x.percent||0)}%</td></tr>`).join("")}</table>`;
}
function rating(c){
 let users={};
 db.results.forEach(x=>{
  if(!users[x.user_name])users[x.user_name]={name:x.user_name,group:x.group_name||"-",points:0};
  users[x.user_name].points+=Number(x.points||0);
 });
 let list=Object.values(users).sort((a,b)=>b.points-a.points);
 let groups={};
 list.forEach(x=>groups[x.group]=(groups[x.group]||0)+x.points);
 c.innerHTML=`<h1>🏆 Jonli reyting</h1><div class="notice">${online?"Onlayn bazadagi natijalar":"Mahalliy qurilmadagi natijalar"}</div>
 <div class="card"><h2>Talabalar reytingi</h2><table><tr><th>O‘rin</th><th>Talaba</th><th>Guruh</th><th>Ball</th></tr>
 ${list.map((x,i)=>`<tr><td>${["🥇","🥈","🥉"][i]||i+1}</td><td>${esc(x.name)}</td><td>${esc(x.group)}</td><td><b>${x.points}</b></td></tr>`).join("")}</table></div>
 <div class="card" style="margin-top:15px"><h2>Guruhlar reytingi</h2><table><tr><th>Guruh</th><th>Umumiy ball</th></tr>
 ${Object.entries(groups).sort((a,b)=>b[1]-a[1]).map(x=>`<tr><td>${esc(x[0])}</td><td>${x[1]}</td></tr>`).join("")}</table></div>`;
}
function stats(c){
 let total=db.results.length,avg=total?Math.round(db.results.reduce((a,x)=>a+Number(x.percent||0),0)/total):0;
 let subjectsData=Object.keys(db.questions).map(s=>({name:s,count:db.results.filter(x=>x.subject===s).length}));
 let max=Math.max(1,...subjectsData.map(x=>x.count));
 c.innerHTML=`<h1>📈 Statistika va diagrammalar</h1>
 <div class="grid"><div class="card"><p>Topshirilgan testlar</p><div class="stat">${total}</div></div>
 <div class="card"><p>O‘rtacha natija</p><div class="stat">${avg}%</div></div>
 <div class="card"><p>Faol talabalar</p><div class="stat">${new Set(db.results.map(x=>x.user_name)).size}</div></div></div>
 <div class="card" style="margin-top:15px"><h2>Fanlar bo‘yicha topshiriqlar</h2><canvas id="chart" width="900" height="330"></canvas></div>
 <div class="card" style="margin-top:15px"><h2>Fanlar jadvali</h2><table><tr><th>Fan</th><th>Testlar soni</th></tr>
 ${subjectsData.map(x=>`<tr><td>${esc(x.name)}</td><td>${x.count}</td></tr>`).join("")}</table></div>`;
 drawChart(subjectsData,max);
}
function drawChart(data,max){
 let canvas=$("chart"),ctx=canvas.getContext("2d");
 ctx.clearRect(0,0,canvas.width,canvas.height);
 let pad=35,w=canvas.width-pad*2,h=canvas.height-pad*2;
 ctx.strokeStyle="#52617b";ctx.beginPath();ctx.moveTo(pad,pad);ctx.lineTo(pad,pad+h);ctx.lineTo(pad+w,pad+h);ctx.stroke();
 let bw=Math.min(35,w/Math.max(data.length,1)*.55),step=w/Math.max(data.length,1);
 data.forEach((x,i)=>{
  let bh=x.count/max*(h-30),xx=pad+i*step+(step-bw)/2,yy=pad+h-bh;
  ctx.fillStyle="#5685ff";ctx.fillRect(xx,yy,bw,bh);
  ctx.fillStyle="#ffffff";ctx.font="12px Arial";ctx.textAlign="center";ctx.fillText(x.count,xx+bw/2,yy-6);
  ctx.save();ctx.translate(xx+bw/2,pad+h+8);ctx.rotate(-Math.PI/4);ctx.textAlign="right";ctx.fillStyle="#c4cde0";ctx.font="10px Arial";ctx.fillText(x.name,0,0);ctx.restore();
 });
}
function history(c){
 let mine=resultsFor(current.name).slice().reverse();
 c.innerHTML=`<h1>📊 Natijalar tarixi</h1><div class="card">${resultTable(mine)}</div>`;
}
function games(c){
 c.innerHTML=`<h1>🎮 Bilimlar o‘yinlari</h1><div class="grid">
 <div class="card"><div class="icon">⚡</div><h3>Tezkor savol</h3><p>5 ta savolga 10 soniyadan javob bering.</p><button class="btn" onclick="quickGame()">O‘ynash</button></div>
 <div class="card"><div class="icon">🧠</div><h3>Xotira o‘yini</h3><p>IT atamalari va izohlarini moslashtiring.</p><button class="btn" onclick="memoryGame()">O‘ynash</button></div>
 <div class="card"><div class="icon">🔤</div><h3>So‘zni top</h3><p>Aralash harflardan IT atamasini toping.</p><button class="btn" onclick="wordGame()">O‘ynash</button></div>
 </div>`;
}
function allQuestions(){return Object.entries(db.questions).flatMap(([subject,arr])=>arr.map(q=>({subject,q})))}
function quickGame(){
 gamePool=allQuestions().sort(()=>Math.random()-.5).slice(0,5);
 if(gamePool.length<5){alert("O‘yin uchun kamida 5 ta savol kerak.");return}
 gameIndex=0;gameScore=0;quickQuestion();
}
function quickQuestion(){
 clearInterval(gameTimer);
 if(gameIndex>=gamePool.length){saveGame("Tezkor savol",gameScore,50);return}
 let item=gamePool[gameIndex],q=item.q,sec=10;
 $("content").innerHTML=`<div class="question"><div class="row"><h2>⚡ Tezkor savol</h2><span id="gameTimer" class="timer">10</span></div>
 <p>${gameIndex+1}/5 · ${esc(item.subject)}</p><h2>${esc(q.prompt)}</h2>
 ${q.options.map((x,i)=>`<button class="option" onclick="quickAnswer(${i})">${"ABCD"[i]}. ${esc(x)}</button>`).join("")}</div>`;
 gameTimer=setInterval(()=>{sec--;$("gameTimer").textContent=sec;if(sec<=0){clearInterval(gameTimer);gameIndex++;quickQuestion()}},1000);
}
function quickAnswer(i){
 clearInterval(gameTimer);
 if(i===gamePool[gameIndex].q.correct)gameScore+=10;
 gameIndex++;quickQuestion();
}
async function saveGame(title,points,total){
 await saveResult(title,"O‘yin",points,total);
 $("content").innerHTML=`<div class="card" style="text-align:center;padding:30px"><h1>🎉 O‘yin tugadi!</h1><div class="stat">${points} ball</div><button class="btn" onclick="page('games')">O‘yinlarga qaytish</button></div>`;
}
function memoryGame(){
 let pairs=[["HTML","Veb sahifa tuzilishi"],["SQL","Ma’lumotlar bazasi tili"],["CPU","Protsessor"],["RAM","Tezkor xotira"]];
 let cards=pairs.flatMap((p,i)=>[{id:i,text:p[0]},{id:i,text:p[1]}]).sort(()=>Math.random()-.5);
 let open=[],matched=[],moves=0;
 $("content").innerHTML=`<h1>🧠 Xotira o‘yini</h1><p>Atama va ma’nosini moslashtiring.</p><p id="moves">Urinishlar: 0</p><div class="grid" id="memoryGrid">${cards.map((x,i)=>`<button class="option" id="mem${i}" style="min-height:75px;text-align:center" onclick="flipMemory(${i})">❔</button>`).join("")}</div>`;
 window.flipMemory=i=>{
  if(open.includes(i)||matched.includes(i)||open.length===2)return;
  open.push(i);$("mem"+i).textContent=cards[i].text;
  if(open.length===2){
   moves++;$("moves").textContent="Urinishlar: "+moves;
   let [a,b]=open;
   if(cards[a].id===cards[b].id){
    matched.push(a,b);open=[];
    if(matched.length===8)saveGame("Xotira o‘yini",40,40);
   }else setTimeout(()=>{open.forEach(n=>$("mem"+n).textContent="❔");open=[]},800);
  }
 };
}
function wordGame(){
 let words=[["ALGORITM","Masalani yechish ketma-ketligi"],["SERVER","Xizmat ko‘rsatuvchi kompyuter"],["BRAUZER","Veb sahifani ochuvchi dastur"],["DATABASE","Ma’lumotlar bazasi"],["NETWORK","Kompyuterlar tarmog‘i"]];
 let item=words[Math.floor(Math.random()*words.length)];
 let letters=item[0].split("").sort(()=>Math.random()-.5).join("");
 $("content").innerHTML=`<div class="card"><h1>🔤 So‘zni top</h1><p>${item[1]}</p><h1 style="text-align:center;letter-spacing:7px;margin:25px">${letters}</h1><input id="wordAnswer" placeholder="Javobni yozing"><button class="btn" onclick="checkWord('${item[0]}')">Tekshirish</button><p id="wordResult"></p></div>`;
}
async function checkWord(answer){
 let value=$("wordAnswer").value.trim().toUpperCase();
 if(value===answer){
  $("wordResult").textContent="🎉 To‘g‘ri! 10 ball";
  $("wordResult").style.color="#20bd8b";
  await saveResult("So‘zni top","O‘yin",10,10);
 }else{
  $("wordResult").textContent="Yana urinib ko‘ring!";
  $("wordResult").style.color="#ff8293";
 }
}
</script>
</body>
</html>
