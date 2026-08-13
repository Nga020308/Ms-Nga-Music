<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Khám Phá Đặc Sản & Di Tích 3 Miền</title>

<style>
*{box-sizing:border-box}
body{
  margin:0;
  font-family:"Trebuchet MS",Arial,sans-serif;
  background:linear-gradient(135deg,#fff7d6,#dff7ff,#e8ffe3);
  color:#263238;
  min-height:100vh;
  overflow-x:hidden;
}
.header{
  text-align:center;
  padding:24px 15px 18px;
  background:linear-gradient(135deg,#ff9f43,#ffcf56,#6dd5ed);
  color:#fff;
  box-shadow:0 5px 18px #0002;
}
.header h1{
  margin:0;
  font-size:clamp(25px,5vw,42px);
  text-shadow:2px 3px 0 #0002;
}
.header p{
  margin:8px 0 0;
  font-size:clamp(15px,2.5vw,20px);
  font-weight:bold;
}
.topbar{
  display:flex;
  justify-content:center;
  align-items:center;
  gap:12px;
  flex-wrap:wrap;
  padding:15px;
}
.info{
  background:#fff;
  padding:10px 18px;
  border-radius:30px;
  box-shadow:0 4px 12px #0002;
  font-weight:bold;
}
button{
  border:0;
  cursor:pointer;
  font-family:inherit;
  font-weight:bold;
  transition:.2s;
}
button:hover{transform:translateY(-2px) scale(1.02)}
.download{
  background:#1565c0;
  color:white;
  padding:12px 20px;
  border-radius:25px;
  box-shadow:0 4px 10px #0003;
}
.reset{
  background:#ff7043;
  color:white;
  padding:10px 18px;
  border-radius:22px;
}
.instruction{
  max-width:900px;
  margin:5px auto 20px;
  padding:14px 20px;
  background:#ffffffd9;
  border:3px dashed #ffb300;
  border-radius:20px;
  text-align:center;
  font-size:17px;
  line-height:1.5;
}
.game{
  max-width:1150px;
  margin:auto;
  padding:10px 15px 35px;
}
.boxes{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:18px;
  margin-bottom:28px;
}
.region{
  min-height:180px;
  border-radius:28px;
  padding:18px;
  text-align:center;
  position:relative;
  box-shadow:0 8px 18px #0002;
  border:5px solid white;
  transition:.25s;
}
.region h2{
  margin:0 0 8px;
  font-size:24px;
}
.region .regionIcon{
  font-size:48px;
}
.north{background:linear-gradient(135deg,#ffe0e0,#fff2a8);border-color:#ef5350}
.central{background:linear-gradient(135deg,#e1f5fe,#d1ffd6);border-color:#42a5f5}
.south{background:linear-gradient(135deg,#fff3cd,#d9fdd3);border-color:#66bb6a}
.region.selected{
  transform:scale(1.04);
  box-shadow:0 0 0 5px #ffd54f,0 10px 25px #0003;
}
.region.correctFlash{
  animation:correctBox .7s ease;
}
@keyframes correctBox{
  50%{transform:scale(1.08);filter:brightness(1.15)}
}
.cardsTitle{
  text-align:center;
  margin:10px 0 14px;
  font-size:25px;
}
.cards{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(170px,1fr));
  gap:15px;
}
.card{
  background:#fff;
  min-height:155px;
  border-radius:22px;
  padding:16px 10px;
  text-align:center;
  border:4px solid #fff;
  box-shadow:0 6px 15px #0002;
  cursor:pointer;
  user-select:none;
  position:relative;
  transition:.25s;
}
.card:hover{
  transform:translateY(-6px) rotate(-1deg);
  box-shadow:0 12px 22px #0003;
}
.card.selected{
  border-color:#ffca28;
  background:#fffde7;
  transform:translateY(-6px) scale(1.04);
  box-shadow:0 0 0 4px #ffca28,0 10px 20px #0003;
}
.cardIcon{font-size:54px;display:block;margin-bottom:7px}
.cardName{font-size:17px;font-weight:bold}
.cardPlace{font-size:13px;color:#607d8b;margin-top:5px}
.card.correct{
  animation:flyAway .8s forwards;
  pointer-events:none;
}
@keyframes flyAway{
  0%{opacity:1;transform:scale(1)}
  50%{transform:translateY(-80px) scale(1.15) rotate(8deg)}
  100%{opacity:0;transform:translateY(-180px) scale(.2)}
}
.card.wrong{animation:shake .55s}
@keyframes shake{
  0%,100%{transform:translateX(0)}
  20%{transform:translateX(-12px) rotate(-3deg)}
  40%{transform:translateX(12px) rotate(3deg)}
  60%{transform:translateX(-9px)}
  80%{transform:translateX(9px)}
}
.status{
  text-align:center;
  min-height:35px;
  font-size:20px;
  font-weight:bold;
  margin:10px;
}
.progressWrap{
  max-width:700px;
  margin:15px auto;
  background:#fff;
  border-radius:20px;
  padding:5px;
  box-shadow:inset 0 1px 5px #0002;
}
.progress{
  height:18px;
  width:0%;
  border-radius:15px;
  background:linear-gradient(90deg,#42a5f5,#66bb6a,#ffca28);
  transition:.5s;
}
.best{
  text-align:center;
  margin:15px auto;
  font-size:16px;
  background:#fff8;
  width:max-content;
  max-width:90%;
  padding:9px 16px;
  border-radius:20px;
}
.overlay{
  position:fixed;
  inset:0;
  background:#0007;
  display:none;
  align-items:center;
  justify-content:center;
  z-index:1000;
  padding:20px;
}
.overlay.show{display:flex}
.win{
  background:#fff;
  border-radius:30px;
  padding:35px;
  max-width:520px;
  width:100%;
  text-align:center;
  box-shadow:0 20px 60px #0005;
  animation:pop .5s ease;
}
@keyframes pop{
  from{transform:scale(.5);opacity:0}
  to{transform:scale(1);opacity:1}
}
.winEmoji{font-size:70px}
.win h2{color:#2e7d32;font-size:32px;margin:10px}
.win button{
  background:#43a047;
  color:#fff;
  padding:13px 25px;
  border-radius:25px;
  margin-top:12px;
}
.firework{
  position:fixed;
  width:8px;
  height:8px;
  border-radius:50%;
  pointer-events:none;
  z-index:2000;
  animation:explode 900ms ease-out forwards;
}
@keyframes explode{
  0%{transform:translate(0,0) scale(1);opacity:1}
  100%{
    transform:translate(var(--x),var(--y)) scale(.2);
    opacity:0;
  }
}
@media(max-width:700px){
  .boxes{grid-template-columns:1fr}
  .region{min-height:145px}
  .cards{grid-template-columns:repeat(2,1fr)}
  .card{min-height:145px}
}
</style>
</head>

<body>

<header class="header">
  <h1>🗺️ KHÁM PHÁ ĐẶC SẢN & DI TÍCH 3 MIỀN 🇻🇳</h1>
  <p>Trò chơi học tập dành cho những nhà thám hiểm nhí!</p>
</header>

<div class="topbar">
  <div class="info">⏱️ Thời gian: <span id="timer">0.0</span>s</div>
  <div class="info">⭐ Điểm: <span id="score">0</span></div>
  <div class="info">🎯 Tiến độ: <span id="done">0</span>/<span id="total">0</span></div>
  <button class="reset" onclick="resetGame()">🔄 Chơi lại</button>
  <button class="download" onclick="downloadGame()">💾 Tải Trò Chơi Về Máy (Học Offline)</button>
</div>

<div class="instruction">
  🎮 <b>Cách chơi:</b> Hãy chọn một thẻ Đặc sản/Di tích ở phía dưới,
  sau đó chọn <b>Miền Bắc, Miền Trung hoặc Miền Nam</b> mà em cho là đúng.
  <br>🌟 Đúng thì thẻ sẽ bay vào đúng miền! Sai thì thẻ sẽ lắc lư để báo hiệu.
</div>

<main class="game">

  <div class="boxes">
    <div class="region north" data-region="bac" onclick="chooseRegion('bac',this)">
      <div class="regionIcon">🏯</div>
      <h2>🇻🇳 MIỀN BẮC</h2>
      <div>Nhấn để chọn miền</div>
    </div>

    <div class="region central" data-region="trung" onclick="chooseRegion('trung',this)">
      <div class="regionIcon">🏰</div>
      <h2>🇻🇳 MIỀN TRUNG</h2>
      <div>Nhấn để chọn miền</div>
    </div>

    <div class="region south" data-region="nam" onclick="chooseRegion('nam',this)">
      <div class="regionIcon">🚣</div>
      <h2>🇻🇳 MIỀN NAM</h2>
      <div>Nhấn để chọn miền</div>
    </div>
  </div>

  <div class="progressWrap">
    <div class="progress" id="progress"></div>
  </div>

  <div class="status" id="status">👆 Hãy chọn một thẻ để bắt đầu!</div>

  <h2 class="cardsTitle">🎒 KHO BÁU ĐỊA LÝ</h2>
  <div class="cards" id="cards"></div>

  <div class="best">
    🏆 Kỷ lục thời gian hoàn thành ngắn nhất:
    <b id="bestTime">Chưa có</b>
  </div>

</main>

<div class="overlay" id="winOverlay">
  <div class="win">
    <div class="winEmoji">🎉🏆🇻🇳</div>
    <h2>Xuất sắc!</h2>
    <p>Bạn đã khám phá thành công cả 3 miền Việt Nam!</p>
    <p>⏱️ Thời gian: <b id="finalTime"></b></p>
    <p>⭐ Điểm: <b id="finalScore"></b></p>
    <p id="recordMessage"></p>
    <button onclick="resetGame()">🚀 Khám phá lại</button>
  </div>
</div>

<script>
/* =========================================================
   DỮ LIỆU TRÒ CHƠI
   Có thể dễ dàng thêm/sửa thẻ tại đây.
   region:
   bac   = Miền Bắc
   trung = Miền Trung
   nam   = Miền Nam
========================================================= */

const DATA = [
  {name:"Phở Hà Nội", place:"Hà Nội", icon:"🍜", region:"bac"},
  {name:"Tháp Rùa", place:"Hà Nội", icon:"🐢", region:"bac"},
  {name:"Vịnh Hạ Long", place:"Quảng Ninh", icon:"⛵", region:"bac"},
  {name:"Bánh cuốn", place:"Miền Bắc", icon:"🥟", region:"bac"},
  {name:"Chùa Một Cột", place:"Hà Nội", icon:"🏯", region:"bac"},

  {name:"Đại Nội Huế", place:"Thừa Thiên Huế", icon:"🏰", region:"trung"},
  {name:"Mì Quảng", place:"Quảng Nam", icon:"🍲", region:"trung"},
  {name:"Phố cổ Hội An", place:"Quảng Nam", icon:"🏮", region:"trung"},
  {name:"Bánh xèo miền Trung", place:"Miền Trung", icon:"🥞", region:"trung"},
  {name:"Biển Mỹ Khê", place:"Đà Nẵng", icon:"🏖️", region:"trung"},

  {name:"Chợ nổi", place:"Đồng bằng sông Cửu Long", icon:"🚣", region:"nam"},
  {name:"Cơm tấm", place:"TP. Hồ Chí Minh", icon:"🍛", region:"nam"},
  {name:"Bến Nhà Rồng", place:"TP. Hồ Chí Minh", icon:"🏛️", region:"nam"},
  {name:"Chợ Bến Thành", place:"TP. Hồ Chí Minh", icon:"🏪", region:"nam"},
  {name:"Trái cây miệt vườn", place:"Miền Nam", icon:"🍉", region:"nam"}
];

let cards = [];
let selectedCard = null;
let selectedRegion = null;
let score = 0;
let completed = 0;
let startTime = null;
let timerInterval = null;
let gameFinished = false;

const $ = id => document.getElementById(id);

function shuffle(array){
  return [...array].sort(() => Math.random() - 0.5);
}

function init(){
  cards = shuffle(DATA);
  score = 0;
  completed = 0;
  selectedCard = null;
  selectedRegion = null;
  gameFinished = false;

  clearInterval(timerInterval);
  startTime = Date.now();

  $("score").textContent = "0";
  $("done").textContent = "0";
  $("total").textContent = cards.length;
  $("timer").textContent = "0.0";
  $("progress").style.width = "0%";
  $("status").textContent = "👆 Hãy chọn một thẻ để bắt đầu!";
  $("winOverlay").classList.remove("show");

  renderCards();
  loadBestTime();

  timerInterval = setInterval(updateTimer,100);
}

function updateTimer(){
  if(!startTime || gameFinished) return;
  $("timer").textContent = ((Date.now()-startTime)/1000).toFixed(1);
}

function renderCards(){
  const container = $("cards");
  container.innerHTML = "";

  cards.forEach((item,index)=>{
    const card = document.createElement("div");
    card.className = "card";
    card.dataset.index = index;

    card.innerHTML = `
      <span class="cardIcon">${item.icon}</span>
      <div class="cardName">${item.name}</div>
      <div class="cardPlace">${item.place}</div>
    `;

    card.addEventListener("click",()=>{
      if(gameFinished || card.classList.contains("correct")) return;

      document.querySelectorAll(".card").forEach(c=>c.classList.remove("selected"));
      card.classList.add("selected");

      selectedCard = {item,index,element:card};

      document.querySelectorAll(".region").forEach(r=>r.classList.remove("selected"));
      selectedRegion = null;

      $("status").textContent =
        `🎒 Em đã chọn "${item.name}". Bây giờ hãy chọn miền!`;
    });

    container.appendChild(card);
  });
}

function chooseRegion(region,element){
  if(gameFinished) return;

  document.querySelectorAll(".region").forEach(r=>r.classList.remove("selected"));
  element.classList.add("selected");
  selectedRegion = region;

  if(!selectedCard){
    $("status").textContent = "👆 Hãy chọn một thẻ trước nhé!";
    setTimeout(()=>{
      element.classList.remove("selected");
    },700);
    return;
  }

  checkAnswer();
}

function checkAnswer(){
  const {item,element} = selectedCard;

  if(item.region === selectedRegion){
    score += 10;
    completed++;

    $("score").textContent = score;
    $("done").textContent = completed;

    const percent = (completed/cards.length)*100;
    $("progress").style.width = percent + "%";

    element.classList.remove("selected");
    element.classList.add("correct");

    document.querySelector(`[data-region="${selectedRegion}"]`)
      .classList.add("correctFlash");

    createFireworks(element);

    $("status").textContent =
      `🎉 Chính xác! ${item.name} thuộc ${regionName(item.region)}!`;

    setTimeout(()=>{
      document.querySelectorAll(".region")
        .forEach(r=>r.classList.remove("correctFlash"));
    },800);

    selectedCard = null;
    selectedRegion = null;

    if(completed === cards.length){
      finishGame();
    }
  }else{
    element.classList.remove("wrong");
    void element.offsetWidth;
    element.classList.add("wrong");

    $("status").textContent =
      "❌ Chưa đúng rồi! Hãy suy nghĩ và thử lại nhé.";

    setTimeout(()=>{
      element.classList.remove("wrong");
    },600);
  }
}

function regionName(region){
  return {
    bac:"Miền Bắc",
    trung:"Miền Trung",
    nam:"Miền Nam"
  }[region];
}

function createFireworks(target){
  const rect = target.getBoundingClientRect();
  const centerX = rect.left + rect.width/2;
  const centerY = rect.top + rect.height/2;

  const particles = 24;

  for(let i=0;i<particles;i++){
    const particle = document.createElement("div");
    particle.className = "firework";

    particle.style.left = centerX + "px";
    particle.style.top = centerY + "px";

    const angle = (Math.PI*2*i)/particles;
    const distance = 70 + Math.random()*100;

    particle.style.setProperty("--x",
      Math.cos(angle)*distance + "px");
    particle.style.setProperty("--y",
      Math.sin(angle)*distance + "px");

    particle.style.background =
      ["#ff5252","#ffca28","#42a5f5","#66bb6a","#ab47bc"]
      [Math.floor(Math.random()*5)];

    document.body.appendChild(particle);

    setTimeout(()=>particle.remove(),950);
  }
}

function finishGame(){
  gameFinished = true;
  clearInterval(timerInterval);

  const finalTime = (Date.now()-startTime)/1000;
  const rounded = finalTime.toFixed(1);

  $("finalTime").textContent = rounded + " giây";
  $("finalScore").textContent = score + " điểm";

  const oldBest = parseFloat(localStorage.getItem("diaLyBestTime"));

  if(!oldBest || finalTime < oldBest){
    localStorage.setItem("diaLyBestTime",finalTime.toString());
    $("recordMessage").textContent =
      "🌟 KỶ LỤC MỚI! Em đã lập thành tích tốt nhất!";
  }else{
    $("recordMessage").textContent =
      `🏆 Kỷ lục hiện tại: ${oldBest.toFixed(1)} giây`;
  }

  loadBestTime();

  setTimeout(()=>{
    $("winOverlay").classList.add("show");
  },900);
}

function loadBestTime(){
  const best = localStorage.getItem("diaLyBestTime");

  $("bestTime").textContent =
    best ? parseFloat(best).toFixed(1) + " giây" : "Chưa có";
}

function resetGame(){
  init();
}

/* =========================================================
   TẢI TOÀN BỘ WEBSITE THÀNH MỘT FILE HTML OFFLINE
========================================================= */

function downloadGame(){
  const clone = document.documentElement.cloneNode(true);

  /* Xóa trạng thái runtime nếu có */
  clone.querySelector("#winOverlay")?.classList.remove("show");

  const script = clone.querySelector("script");

  /* Giữ nguyên toàn bộ JavaScript trong file tải xuống */
  const html = "<!DOCTYPE html>\n" + clone.outerHTML;

  const blob = new Blob([html],{
    type:"text/html;charset=utf-8"
  });

  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");

  a.href = url;
  a.download = "DiaLy_TieuHoc_Offline.html";

  document.body.appendChild(a);
  a.click();
  a.remove();

  setTimeout(()=>URL.revokeObjectURL(url),1000);

  $("status").textContent =
    "💾 Đã tạo file DiaLy_TieuHoc_Offline.html — em có thể mở file để học Offline!";
}

/* Khởi động */
init();
</script>

</body>
</html>
