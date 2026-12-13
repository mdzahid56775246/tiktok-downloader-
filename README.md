<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#100923">
<title>My TikTok Downloader</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;padding:18px 12px 40px;
 font-family:Arial,sans-serif;color:white;
 background:linear-gradient(145deg,#100923,#241044,#100923);
 min-height:100vh
}
.container{max-width:850px;margin:auto}
header{text-align:center;padding:20px 5px}
h1{font-size:27px;color:#d7a7ff;margin:5px}
header p{color:#c7b5db}
.card{
 background:#ffffff0c;border:1px solid #ffffff20;
 border-radius:17px;padding:17px;margin-bottom:16px;
 box-shadow:0 8px 30px #0003
}
.userinfo{display:flex;flex-wrap:wrap;gap:10px}
.info{
 flex:1;min-width:145px;padding:13px;
 background:#8c42c52b;border-radius:11px;
 font-size:14px;overflow-wrap:anywhere
}
h3{margin:4px 0 15px;color:#dfbaff}
input{
 width:100%;padding:14px;border-radius:10px;
 border:1px solid #ffffff30;background:#160d28;
 color:white;font-size:14px;outline:none
}
input:focus{border-color:#c084fc}
button{
 border:0;border-radius:10px;padding:13px 17px;
 background:linear-gradient(100deg,#9333ea,#c026d3);
 color:white;font-weight:bold;cursor:pointer;
 font-size:14px
}
button:disabled{opacity:.5;cursor:not-allowed}
button.secondary{background:#45305f}
button.danger{background:#a52b58}
button.green{background:#168b64}
.controls{display:flex;gap:9px;margin-top:12px;flex-wrap:wrap}
.controls button{flex:1}
.linkrow{
 display:flex;gap:8px;align-items:center;margin:10px 0
}
.number{color:#cba4ef;min-width:22px;font-size:13px}
.linkrow input{min-width:0;flex:1}
.result{
 margin-top:12px;padding:13px;
 background:#ffffff0b;border:1px solid #ffffff18;
 border-radius:12px
}
.result img{
 width:100%;max-height:220px;object-fit:cover;
 border-radius:9px;margin:8px 0
}
.result button{width:100%;margin-top:10px}
.status{font-size:13px;color:#d6b8f4;margin-top:9px}
.small{font-size:12px;color:#b9a9ca;line-height:1.6}
.hidden{display:none!important}
.adminbox{border:1px solid #f0abfc}
.progress{
 height:9px;background:#ffffff20;border-radius:10px;
 overflow:hidden;margin:12px 0
}
.bar{height:100%;width:0;background:#c084fc}
footer{text-align:center;color:#9c8cac;font-size:12px;padding:20px}
</style>
</head>

<body>
<div class="container">

<header>
 <h1>💜 My TikTok Downloader</h1>
 <p>টিকটক ভিডিও ডাউনলোডার</p>
</header>

<div class="card">
 <div class="userinfo">
  <div class="info" id="userId">🆔 তোমার আইডি: তৈরি হচ্ছে...</div>
  <div class="info" id="balance">💰 তোমার ব্যালেন্স: 0 টাকা</div>
 </div>
</div>

<div class="card">
 <h3>📥 ভিডিও ডাউনলোড</h3>
 <p class="small">নিচের ৫০টি লাইনে TikTok ভিডিওর লিংক বসাও।</p>

 <div class="controls">
  <button class="secondary" onclick="fillExample()">উদাহরণ</button>
  <button class="secondary" onclick="clearLinks()">সব মুছুন</button>
  <button onclick="scanAll()">সব SCAN</button>
 </div>

 <div id="links"></div>

 <div class="controls">
  <button id="batchBtn" class="green" onclick="downloadAll()">
   ৫০টি ভিডিও ডাউনলোড
  </button>
 </div>

 <div class="progress"><div class="bar" id="bar"></div></div>
 <div class="status" id="batchStatus">প্রস্তুত</div>
</div>

<div class="card">
 <h3>📋 ডাউনলোডের ফলাফল</h3>
 <div id="results">
  <p class="small">এখনো কোনো ভিডিও SCAN করা হয়নি।</p>
 </div>
</div>

<div id="adminPanel" class="card adminbox hidden">
 <h3>👑 অ্যাডমিন প্যানেল</h3>
 <div class="info" id="totalUsers">মোট ইউজার: ০</div>
 <p class="small">ইউজার আইডি দিয়ে ব্যালেন্স পরিবর্তন করো।</p>
 <input id="targetId" placeholder="ইউজারের ৮ অক্ষরের আইডি">
 <br><br>
 <input id="amount" type="number" min="1" placeholder="টাকার পরিমাণ">
 <div class="controls">
  <button class="green" onclick="changeBalance(1)">Balance Add</button>
  <button class="danger" onclick="changeBalance(-1)">Balance Minus</button>
 </div>
 <p id="adminStatus" class="status"></p>
 <div id="userList" class="small"></div>
</div>

<footer>
 My TikTok Downloader © 2026<br>
 শুধু নিজের অথবা অনুমতি থাকা ভিডিও ডাউনলোড করো।
</footer>
</div>

<script>
const $ = id => document.getElementById(id);
const API = "https://www.tikwm.com/api/";

let videos = {};
let busy = false;

// Local storage data
async function downloadOne(i){
  const data = videos[i];
  if(!data) return;

  const status = document.getElementById("status"+i);
  status.textContent = "ডাউনলোড হচ্ছে...";

  try {
    const response = await fetch(data.video);

    if(!response.ok) {
      throw new Error("ভিডিও সার্ভার থেকে ফাইল পাওয়া যায়নি");
    }

    const blob = await response.blob();

    if(blob.size === 0) {
      throw new Error("ভিডিও ফাইল খালি");
    }

    const file = new File(
      [blob],
      "TikTok_"+i+".mp4",
      {type:"video/mp4"}
    );

    if(navigator.canShare && navigator.canShare({files:[file]})){
      await navigator.share({
        files:[file],
        title:"TikTok Video"
      });
    } else {
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");

      a.href = url;
      a.download = "TikTok_"+i+".mp4";
      document.body.appendChild(a);
      a.click();
      a.remove();

      setTimeout(()=>URL.revokeObjectURL(url),120000);
    }

    status.textContent =
      "ডাউনলোড বা সেভ করার প্রক্রিয়া সম্পন্ন হয়েছে।";

  } catch(error) {
    status.textContent =
      "সমস্যা: "+error.message;
  }
}
}
function saveUsers(data){
 localStorage.setItem("tt_users",JSON.stringify(data));
}

function getCurrentId(){
 let id=localStorage.getItem("tt_uid");
 if(id)return id;

 const chars="ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
 const users=getUsers();

 do{
  id="";
  for(let i=0;i<8;i++)
   id+=chars[Math.floor(Math.random()*chars.length)];
 }while(users[id]);

 users[id]={balance:0};
 saveUsers(users);
 localStorage.setItem("tt_uid",id);
 return id;
}

const uid=getCurrentId();

function updateUser(){
 const users=getUsers();
 const user=users[uid] || {balance:0};
 $("userId").textContent="🆔 তোমার আইডি: "+uid;
 $("balance").textContent="💰 তোমার ব্যালেন্স: "+(user.balance||0)+" টাকা";
}
updateUser();

// Create 50 input lines
function createLines(){
 let html="";
 for(let i=1;i<=50;i++){
  html+=`
  <div class="linkrow">
   <span class="number">${i}.</span>
   <input type="text" id="url${i}"
    placeholder="TikTok লিংক ${i}"
    autocomplete="off">
   <button class="secondary" onclick="scanOne(${i})">SCAN</button>
  </div>`;
 }
 $("links").innerHTML=html;
}
createLines();

function validLink(url){
 return url.includes("tiktok.com");
}

function clearLinks(){
 for(let i=1;i<=50;i++) $("url"+i).value="";
 videos={};
 $("results").innerHTML="<p class='small'>সব লিংক মুছে ফেলা হয়েছে।</p>";
}

function fillExample(){
 $("url1").value="https://www.tiktok.com/";
}

function escapeHTML(value){
 return String(value??"").replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",
 '"':"&quot;","'":"&#39;"
 }[c]));
}

async function fetchVideo(url){
 const endpoint=API+"?url="+encodeURIComponent(url)+"&hd=1";
 const controller=new AbortController();
 const timer=setTimeout(()=>controller.abort(),25000);

 try{
  const response=await fetch(endpoint,{
   method:"GET",
   signal:controller.signal,
   headers:{"Accept":"application/json"}
  });
  if(!response.ok)throw new Error("API সার্ভার সমস্যা: "+response.status);

  const json=await response.json();
  if(json.code!==0 || !json.data)
   throw new Error(json.msg||"ভিডিও পাওয়া যায়নি");

  const d=json.data;
  const video=d.hdplay||d.play;
  if(!video)throw new Error("ভিডিও লিংক পাওয়া যায়নি");

  return {
   title:d.title||"TikTok Video",
   cover:d.cover||d.origin_cover||"",
   author:d.author?.nickname||d.author?.unique_id||"অজানা",
   video:video
  };
 }finally{
  clearTimeout(timer);
 }
}

function renderResult(i,data){
 const old=$("result"+i);
 if(old)old.remove();

 const div=document.createElement("div");
 div.className="result";
 div.id="result"+i;

 const title=escapeHTML(data.title);
 const author=escapeHTML(data.author);

 div.innerHTML=`
  <b>ভিডিও ${i}: ${title}</b>
  <p class="small">👤 ${author}</p>
  ${data.cover?`<img src="${escapeHTML(data.cover)}" alt="Thumbnail">`:""}
  <button onclick="downloadOne(${i})">
   ⬇ No Watermark ডাউনলোড
  </button>
  <p class="small" id="status${i}">ভিডিও প্রস্তুত</p>
 `;

 $("results").prepend(div);
}

async function scanOne(i){
 const input=$("url"+i);
 const url=input.value.trim();

 if(!url){
  alert("আগে TikTok লিংক দাও!");
  return false;
 }

 if(!validLink(url)){
  alert("লিংকে tiktok.com থাকতে হবে!");
  return false;
 }

 const old=$("result"+i);
 if(old)old.remove();

 $("results").insertAdjacentHTML(
  "afterbegin",
  `<div class="result" id="result${i}">
   ভিডিও ${i}: লোড হচ্ছে...
  </div>`
 );

 try{
  const data=await fetchVideo(url);
  videos[i]=data;
  renderResult(i,data);
  return true;
 }catch(err){
  $("result"+i).innerHTML=
   "❌ ভিডিও আনা যায়নি: "+escapeHTML(err.message);
  return false;
 }
}

async function scanAll(){
 if(busy)return;
 busy=true;
 let count=0;

 try{
  for(let i=1;i<=50;i++){
   if(!$("url"+i).value.trim())continue;
   $("batchStatus").textContent="SCAN হচ্ছে: "+i+"/50";
   if(await scanOne(i))count++;
   await new Promise(r=>setTimeout(r,1100));
  }
  $("batchStatus").textContent=
   "SCAN সম্পন্ন: "+count+"টি ভিডিও পাওয়া গেছে।";
 }finally{
  busy=false;
 }
}

// Direct browser download
function downloadOne(i){
 const data=videos[i];
 if(!data)return;

 const a=document.createElement("a");
 a.href=data.video;
 a.target="_blank";
 a.rel="noopener";
 a.download="TikTok_"+i+".mp4";
 document.body.appendChild(a);
 a.click();
 a.remove();

 $("status"+i).textContent=
  "ডাউনলোড লিংক খোলা হয়েছে। ব্রাউজারের Download অপশন দেখো।";
}

async function downloadAll(){
 if(busy)return;

 const list=Object.keys(videos)
  .map(Number).sort((a,b)=>a-b);

 if(!list.length){
  alert("আগে ভিডিও SCAN করো!");
  return;
 }

 if(!confirm(list.length+"টি ভিডিও ডাউনলোড শুরু করবে?"))return;

 busy=true;
 $("batchBtn").disabled=true;
 let done=0;

 try{
  for(const i of list){
   $("batchStatus").textContent=
    "ডাউনলোড লিংক খোলা হচ্ছে: "+(done+1)+"/"+list.length;

   downloadOne(i);
   done++;

   $("bar").style.width=(done/list.length*100)+"%";

   // Browser-কে প্রতিটি download সামলানোর সময় দেওয়া
   await new Promise(r=>setTimeout(r,1500));
  }

  $("batchStatus").textContent=
   done+"টি ডাউনলোড লিংক খোলা হয়েছে।";
 }finally{
  busy=false;
  $("batchBtn").disabled=false;
 }
}

// Admin panel
if(new URLSearchParams(location.search).get("admin")==="1234"){
 $("adminPanel").classList.remove("hidden");
 updateAdmin();
}

function updateAdmin(){
 const users=getUsers();
 const ids=Object.keys(users);

 $("totalUsers").textContent="মোট ইউজার: "+ids.length;

 $("userList").innerHTML=ids.length?
  "<br><b>এই ব্রাউজারের ইউজার তালিকা:</b><br>"+
  ids.map(id=>escapeHTML(id)+" — "+
   Number(users[id].balance||0)+" টাকা").join("<br>"):
  "কোনো ইউজার নেই";
}

function changeBalance(type){
 const id=$("targetId").value.trim().toUpperCase();
 const amount=Number($("amount").value);

 if(!/^[A-Z0-9]{8}$/.test(id)){
  $("adminStatus").textContent="সঠিক ৮ অক্ষরের ID দাও।";
  return;
 }

 if(!Number.isFinite(amount)||amount<=0){
  $("adminStatus").textContent="সঠিক টাকার পরিমাণ দাও।";
  return;
 }

 const users=getUsers();

 if(!users[id]){
  $("adminStatus").textContent=
   "এই ব্রাউজারে এই ইউজার ID পাওয়া যায়নি।";
  return;
 }

 const current=Number(users[id].balance)||0;

 if(type<0 && current<amount){
  $("adminStatus").textContent="ব্যালেন্স যথেষ্ট নেই।";
  return;
 }

 users[id].balance=current+(amount*type);
 saveUsers(users);

 $("adminStatus").textContent=
  "ব্যালেন্স পরিবর্তন হয়েছে। নতুন ব্যালেন্স: "+
  users[id].balance+" টাকা";

 updateUser();
 updateAdmin();
}
</script>
</body>
</html>
