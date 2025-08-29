[Uploading project (20).html…]()
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Henshaw's Creation - CARTOON APP</title>
  <meta name="description" content="A kid-friendly video app that only shows whitelisted cartoon videos." />
<!-- Cartoon Favicon -->
  <link rel="icon" type="image/png" href="https://cdn-icons-png.flaticon.com/512/4140/4140048.png" />
  <style>
   :root {
  --bg: linear-gradient(180deg,#071027 0%, #071f2f 100%);
  --card: #0d182b;
  --ink: #e6eef6;
  --ink-soft: #a0aec0;
  --primary: #10b981;
  --primary-ink: #064e3b;
  --accent: #60a5fa;
  --danger: #ef4444;
  --ring: 0 0 0 3px rgba(16,185,129,.35);
  --radius: 18px;
}

* { box-sizing: border-box; }
html, body { height: 100%; margin: 0; }

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  line-height: 1.5;
  background: var(--bg);
  color: var(--ink);
}

header {
  position: sticky;
  top: 0;
  z-index: 50;
  backdrop-filter: saturate(1.2) blur(6px);
  background: rgba(7,16,39,.7);
  border-bottom: 1px solid rgba(255,255,255,.1);
}

.container { max-width: 1100px; margin: 0 auto; padding: 16px; }
.row { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }

.brand { display: flex; align-items: center; gap: 10px; text-decoration: none; color: inherit; }
.brand .logo {
  width: 42px; height: 42px; border-radius: 50%;
  display: grid; place-items: center;
  background: conic-gradient(from 180deg, #34d399, #60a5fa, #f472b6, #34d399);
}
.brand h1 { font-size: 22px; margin: 0; letter-spacing: .3px; }
.tag { font-size: 12px; color: #d1fae5; background: rgba(16,185,129,.2); padding: 3px 8px; border-radius: 999px; }

.toolbar { display: flex; gap: 10px; margin-left: auto; align-items: center; flex-wrap: wrap; }

.input {
  display: flex; align-items: center; gap: 8px;
  background: #0f1b2e; padding: 10px 12px;
  border-radius: 999px; border: 1px solid rgba(255,255,255,.1);
}
.input input { border: none; outline: none; background: transparent; width: 220px; font-size: 14px; color: var(--ink); }

.btn, .chip, .iconBtn { transition: background 0.2s ease, box-shadow 0.2s ease; cursor: pointer; }
.btn {
  appearance: none; border: none; background: var(--ink); color: #071027;
  padding: 10px 14px; border-radius: 999px; font-weight: 600;
  box-shadow: 0 6px 16px rgba(0,0,0,.25);
}
.btn:hover { background: var(--primary); color: #fff; }

.chip {
  border: 1px solid rgba(255,255,255,.1); padding: 8px 12px;
  border-radius: 999px; background: #0d182b;
  font-weight: 600; font-size: 13px; color: var(--ink);
}
.chip.active { background: var(--accent); border-color: var(--accent); color: white; }

main { padding: 24px 16px; }

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 16px; max-width: 1100px; margin: 0 auto;
}

.card {
  background: #0f1b2e; border: 1px solid rgba(255,255,255,.1);
  border-radius: var(--radius); overflow: hidden;
  box-shadow: 0 12px 24px rgba(0,0,0,.3);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.card:hover { transform: translateY(-3px); box-shadow: 0 10px 20px rgba(0,0,0,.4); }

.thumb { position: relative; aspect-ratio: 16/9; background: #1e293b; overflow: hidden; }
.thumb img { width: 100%; height: 100%; object-fit: cover; display: block; }
.playBadge {
  position: absolute; right: 10px; bottom: 10px;
  background: rgba(15,23,42,.85); color: #fff;
  padding: 6px 10px; border-radius: 999px; font-size: 12px;
}

.meta { padding: 10px 12px; }
.title { font-size: 14px; font-weight: 700; margin: 0 0 4px; }
.sub { font-size: 12px; color: var(--ink-soft); margin: 0; }

.scrim {
  position: fixed; inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: none; align-items: center; justify-content: center;
  padding: 20px; z-index: 100;
}
.scrim.open { display: flex; }

.modal {
  width: min(960px, 100%);
  background: #0f1b2e;
  border-radius: 20px; overflow: hidden;
  box-shadow: 0 30px 80px rgba(0,0,0,.6);
}

.playerWrap { position: relative; background: black; }

.controls {
  display: flex; align-items: center; justify-content: space-between;
  gap: 10px; padding: 10px 12px;
  border-top: 1px solid rgba(255,255,255,.1);
  background: linear-gradient(180deg, #0d182b, #071027);
}
.iconBtn { border: none; background: #0ea5e9; color: #fff; border-radius: 12px; padding: 10px; font-weight: 700; }
.iconBtn.secondary { background: #475569; }
.iconBtn.danger { background: var(--danger); }

.info { padding: 12px 14px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; }
.info h3 { margin: 0; font-size: 18px; }

footer { padding: 24px 16px; text-align: center; color: var(--ink-soft); }

.gate { display: flex; gap: 8px; align-items: center; }
.gate input {
  width: 90px; padding: 8px 10px;
  border-radius: 10px; border: 1px solid rgba(255,255,255,.15);
  background: #0f1b2e; color: var(--ink);
}

@media (max-width: 520px) {
  .input input { width: 150px; }
  .chip { padding: 6px 10px; font-size: 12px; }
  .btn, .iconBtn { padding: 8px 12px; }
}
  </style>
</head>
<body>
  <header>
    <div class="container row">
      <a class="brand" href="#">
        <div class="logo">
          <svg width="26" height="26" viewBox="0 0 24 24" fill="white">
            <path d="M8 5v14l11-7z"/>
          </svg>
        </div>
        <div>
          <h1>Henshaw's Creation - CARTOON APP</h1>
          <span class="tag">Cartoons only</span>
        </div>
      </a>

      <div class="toolbar">
        <label class="input">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="#64748b"><path d="M21 21l-4.3-4.3M10 18a8 8 0 1 1 0-16 8 8 0 0 1 0 16z"/></svg>
          <input id="search" type="search" placeholder="Search cartoons…" />
        </label>
        <button class="btn" id="lockBtn">Kid Lock: <span id="lockState">ON</span></button>
      </div>
    </div>

    <div class="container" style="padding-top:0; padding-bottom:14px">
      <div class="row">
        <button class="chip active" data-cat="all">All</button>
        <button class="chip" data-cat="adventure">Adventure</button>
        <button class="chip" data-cat="animals">Animals</button>
        <button class="chip" data-cat="education">Education</button>
        <button class="chip" data-cat="songs">Songs</button>
        <div style="margin-left:auto" class="gate">
          <input id="pin" type="password" inputmode="numeric" maxlength="4" placeholder="PIN" />
          <button class="chip" id="pinBtn">Unlock</button>
        </div>
      </div>
    </div>
  </header>

  <main>
    <div id="grid" class="grid"></div>
  </main>

  <div class="scrim" id="scrim">
    <div class="modal">
      <div class="playerWrap">
        <div id="player"></div>
      </div>
      <div class="info">
        <h3 id="nowTitle">Title</h3>
        <p id="nowMeta" class="sub" style="margin:0"></p>
      </div>
      <div class="controls">
        <div class="left">
          <button class="iconBtn secondary" id="prevBtn">⏮ Prev</button>
          <button class="iconBtn secondary" id="nextBtn">⏭ Next</button>
        </div>
        <div class="right">
          <button class="iconBtn danger" id="closeBtn">✖ Close</button>
        </div>
      </div>
    </div>
  </div>

  <footer>
    <small>
      This app only shows whitelisted cartoon videos you add. For safety, external links and search are disabled for kids.
    </small>
  </footer>

<script>
function placeholder(bg='#e2e8f0', ink='#334155', text='TT'){
  const svg = encodeURIComponent(`<?xml version='1.0'?>\n<svg xmlns='http://www.w3.org/2000/svg' width='640' height='360'>\n<rect width='100%' height='100%' fill='${bg}'/>\n<text x='50%' y='50%' dominant-baseline='middle' text-anchor='middle' fill='${ink}' font-size='120' font-family='Nunito, Arial, sans-serif' font-weight='900'>${text}</text>\n</svg>`);
  return `data:image/svg+xml;charset=utf-8,${svg}`;
}

const CATALOG = [
  {id:'toon2',title:'Spidey and his amazing friends',age:'3+',duration:'4:55',category:['education','songs'],src:'https://youtu.be/f-JSdAFqoKI',poster:placeholder('#bfdbfe','#1e3a8a','H C')},
  {id:'toon3',title:'Mickey Mouse fun house',age:'5+',duration:'8:21',category:['adventure'],src:'https://youtu.be/o_YV7lSEbO0',poster:placeholder('#bbf7d0','#064e3b','H C')},
  {id:'toon4',title:'Robo Car Poli',age:'3+',duration:'5:03',category:['animals','songs'],src:'https://youtu.be/Tyk5k4y3OrA',poster:placeholder('#fecaca','#7f1d1d','H C')},
  {id:'toon5',title:'Numbers Dance Party',age:'4+',duration:'3:44',category:['education','songs'],src:'https://youtu.be/WEurGXf0grY',poster:placeholder('#e9d5ff','#4c1d95','H C')},
  {id:'toon6',title:'SuperMan Furious Guy',age:'6+',duration:'10:12',category:['adventure'],src:'https://youtu.be/3mCenEaYzHI',poster:placeholder('#bae6fd','#0c4a6e','H C')},
  {id:'toon7',title:'Iron Man and awesome friends',age:'3+',duration:'7:18',category:['education','animals'],src:'https://youtu.be/qUOMcMUa-3g',poster:placeholder('#fed7aa','#7c2d12','H C')},
  {id:'toon8',title:'Curious George',age:'3+',duration:'2:58',category:['songs'],src:'https://youtu.be/1CBZmVLfWy0',poster:placeholder('#c7d2fe','#312e81','H C')},
  {id:'toon9',title:'CoCoMelon',age:' 2+',duration:'2:45',category:['animals','adventure'],src:'https://youtu.be/nmSQBDJxW-w?si=4IlNedazojxWMt0m',poster:placeholder('#c7d2fe','#312e81','H C')},

  // Additional 50 Educational Videos
  {id:'toon10',title:'Alphabet Song',age:'2+',duration:'3:00',category:['education','songs'],src:'https://youtu.be/75p-N9YKqNo',poster:placeholder('#fef3c7','#92400e','H C')},
  {id:'toon11',title:'Numbers 1-10 Learning',age:'3+',duration:'4:20',category:['education'],src:'https://youtu.be/D0Ajq682yrA',poster:placeholder('#fbcfe8','#831843','H C')},
  {id:'toon12',title:'Shapes for Kids',age:'3+',duration:'5:05',category:['education'],src:'https://youtu.be/Vd3oylT20gA',poster:placeholder('#cffafe','#164e63','H C')},
  {id:'toon13',title:'Colors Song',age:'2+',duration:'3:15',category:['education','songs'],src:'https://youtu.be/q9eCki7VC3I',poster:placeholder('#fecdd3','#7f1d1d','H C')},
  {id:'toon14',title:'Counting with Peppa Pig',age:'3+',duration:'6:18',category:['education'],src:'https://youtu.be/MAz2zFjBLvw',poster:placeholder('#fde68a','#78350f','H C')},
  {id:'toon15',title:'Learn ABC with Cocomelon',age:'2+',duration:'3:45',category:['education'],src:'https://youtu.be/hq3yfQnllfQ',poster:placeholder('#e0f2fe','#1e3a8a','H C')},
  {id:'toon16',title:'Sesame Street: Numbers 1–20',age:'4+',duration:'5:25',category:['education'],src:'https://youtu.be/2vK8Hg31qgE',poster:placeholder('#f3e8ff','#4c1d95','H C')},
  {id:'toon17',title:'Blippi - Farm Animals',age:'3+',duration:'8:10',category:['education','animals'],src:'https://youtu.be/tDqOTbG1Syc',poster:placeholder('#dcfce7','#064e3b','H C')},
  {id:'toon18',title:'Days of the Week Song',age:'2+',duration:'2:50',category:['education','songs'],src:'https://youtu.be/mXMofxtDPUQ',poster:placeholder('#fef9c3','#854d0e','H C')},
  {id:'toon19',title:'Months of the Year Song',age:'3+',duration:'3:12',category:['education','songs'],src:'https://youtu.be/5enDRrWyXaw',poster:placeholder('#e0e7ff','#3730a3','H C')},
  {id:'toon20',title:'Learn Phonics A-Z',age:'3+',duration:'9:45',category:['education'],src:'https://youtu.be/BELlZKpi1Zs',poster:placeholder('#fae8ff','#86198f','H C')},
  {id:'toon21',title:'Numberblocks 1 to 10',age:'4+',duration:'7:15',category:['education'],src:'https://youtu.be/0YtOuUizKwE',poster:placeholder('#fbcfe8','#9d174d','H C')},
  {id:'toon22',title:'Counting Fruits',age:'2+',duration:'3:25',category:['education','animals'],src:'https://youtu.be/DR-cfDsHCGA',poster:placeholder('#dcfce7','#14532d','H C')},
  {id:'toon23',title:'Learn Transportation Vehicles',age:'3+',duration:'6:40',category:['education'],src:'https://youtu.be/1ogK0jL04xY',poster:placeholder('#dbeafe','#1e40af','H C')},
  {id:'toon24',title:'Animals and Their Sounds',age:'2+',duration:'4:00',category:['education','animals'],src:'https://youtu.be/xA6qNii9uhA',poster:placeholder('#bbf7d0','#065f46','H C')},
  {id:'toon25',title:'Planet Song for Kids',age:'4+',duration:'5:00',category:['education','songs'],src:'https://youtu.be/ZHAqT4hXnMw',poster:placeholder('#e0f2fe','#1e3a8a','H C')},
  {id:'toon26',title:'Learn Seasons',age:'3+',duration:'4:30',category:['education'],src:'https://youtu.be/WgI_4pHsI7Y',poster:placeholder('#fef2f2','#7f1d1d','H C')},
  {id:'toon27',title:'Solar System for Kids',age:'5+',duration:'8:40',category:['education'],src:'https://youtu.be/libKVRa01L8',poster:placeholder('#f5f3ff','#5b21b6','H C')},
  {id:'toon28',title:'Five Little Ducks',age:'2+',duration:'2:55',category:['education','songs'],src:'https://youtu.be/pZw9veQ76fo',poster:placeholder('#fdf2f8','#9d174d','H C')},
  {id:'toon29',title:'Counting Cars Song',age:'2+',duration:'3:35',category:['education','songs'],src:'https://youtu.be/8eSxrPzoZY0',poster:placeholder('#dbeafe','#1e3a8a','H C')},
  {id:'toon30',title:'Learn Good Manners',age:'4+',duration:'6:25',category:['education'],src:'https://youtu.be/v5l-Wj5k1D0',poster:placeholder('#fecdd3','#9f1239','H C')},
  {id:'toon31',title:'ABC Phonics Song',age:'2+',duration:'4:10',category:['education','songs'],src:'https://youtu.be/36IBDpTRVNE',poster:placeholder('#f1f5f9','#1e293b','H C')},
  {id:'toon32',title:'Learn Vegetables',age:'3+',duration:'5:20',category:['education'],src:'https://youtu.be/RE5tvaveVak',poster:placeholder('#dcfce7','#166534','H C')},
  {id:'toon33',title:'Counting with Animals',age:'2+',duration:'4:00',category:['education','animals'],src:'https://youtu.be/0nC_6bHHOw0',poster:placeholder('#dbeafe','#1e3a8a','H C')},
  {id:'toon34',title:'Opposites Song',age:'3+',duration:'3:40',category:['education','songs'],src:'https://youtu.be/Y9vy6Hbnweo',poster:placeholder('#fef3c7','#78350f','H C')},
  {id:'toon35',title:'Learn to Count by 2s',age:'4+',duration:'4:15',category:['education'],src:'https://youtu.be/aU4pyiB-kq0',poster:placeholder('#e0e7ff','#312e81','H C')},
  {id:'toon36',title:'Body Parts Song',age:'2+',duration:'2:50',category:['education','songs'],src:'https://youtu.be/WiQpuJ1JM3s',poster:placeholder('#fce7f3','#9d174d','H C')},
  {id:'toon37',title:'Blippi Learns Numbers',age:'3+',duration:'6:00',category:['education'],src:'https://youtu.be/_kP7ehdJVkY',poster:placeholder('#fef3c7','#78350f','H C')},
  {id:'toon38',title:'Learn Farm Animals',age:'3+',duration:'5:10',category:['education','animals'],src:'https://youtu.be/oIN3kJqK6gE',poster:placeholder('#bbf7d0','#065f46','H C')},
  {id:'toon39',title:'Learn Fruits and Colors',age:'2+',duration:'3:30',category:['education'],src:'https://youtu.be/4McUJZ6kWtg',poster:placeholder('#f0fdf4','#166534','H C')},
  {id:'toon40',title:'Ten Little Fingers',age:'2+',duration:'2:40',category:['education','songs'],src:'https://youtu.be/fF32wU-2w2M',poster:placeholder('#fde68a','#78350f','H C')},
  {id:'toon41',title:'Learn Dinosaurs',age:'4+',duration:'6:45',category:['education'],src:'https://youtu.be/w2U1Z-kZNaA',poster:placeholder('#e0f2fe','#1e40af','H C')},
  {id:'toon42',title:'Wheels on the Bus',age:'2+',duration:'3:10',category:['education','songs'],src:'https://youtu.be/GU-VdljhF5A',poster:placeholder('#fdf2f8','#9d174d','H C')},
  {id:'toon43',title:'Learn About Insects',age:'3+',duration:'5:15',category:['education','animals'],src:'https://youtu.be/_0z8iIThDks',poster:placeholder('#fef3c7','#92400e','H C')},
  {id:'toon44',title:'Learn ABC with Animals',age:'3+',duration:'4:30',category:['education','animals'],src:'https://youtu.be/Ece_kR-t4yE',poster:placeholder('#dbeafe','#1e3a8a','H C')},
  {id:'toon45',title:'Learn Rhyming Words',age:'4+',duration:'4:50',category:['education'],src:'https://youtu.be/m_WmlLrgHa8',poster:placeholder('#e0f2fe','#1e3a8a','H C')},
  {id:'toon46',title:'Shapes for Toddlers',age:'2+',duration:'3:05',category:['education'],src:'https://youtu.be/VvHQrUg9jZk',poster:placeholder('#fef9c3','#78350f','H C')},
  {id:'toon47',title:'Learn Counting by 5s',age:'4+',duration:'4:10',category:['education'],src:'https://youtu.be/Zt9t0G2uKXY',poster:placeholder('#f1f5f9','#1e293b','H C')},
  {id:'toon48',title:'Animals Train Song',age:'2+',duration:'2:50',category:['education','songs'],src:'https://youtu.be/zXEq-QO3xTg',poster:placeholder('#bbf7d0','#064e3b','H C')},
  {id:'toon49',title:'Learn Months with Animals',age:'3+',duration:'3:55',category:['education','animals'],src:'https://youtu.be/7I3f3x8E0Hc',poster:placeholder('#fef2f2','#7f1d1d','H C')},
  {id:'toon50',title:'Learn ABC Song with Cocomelon',age:'2+',duration:'4:05',category:['education','songs'],src:'https://youtu.be/kT_Ed7hXp6k',poster:placeholder('#e0e7ff','#312e81','H C')},
  {id:'toon51',title:'What is Recycling?',age:'5+',duration:'6:35',category:['education'],src:'https://youtu.be/5BZlyxS37e0',poster:placeholder('#dcfce7','#064e3b','H C')},
  {id:'toon52',title:'Learn About Water Cycle',age:'5+',duration:'7:10',category:['education'],src:'https://youtu.be/al-do-HGuIk',poster:placeholder('#bae6fd','#1e3a8a','H C')},
  {id:'toon53',title:'Learn Traffic Rules',age:'4+',duration:'5:50',category:['education'],src:'https://youtu.be/0B4GqLAoYkI',poster:placeholder('#fef3c7','#78350f','H C')},
  {id:'toon54',title:'Healthy Food for Kids',age:'4+',duration:'6:00',category:['education'],src:'https://youtu.be/fD7NjRt30eY',poster:placeholder('#f0fdf4','#14532d','H C')},
  {id:'toon55',title:'Learn About Oceans',age:'5+',duration:'6:25',category:['education'],src:'https://youtu.be/FY7T9KyzWkg',poster:placeholder('#e0f2fe','#1e3a8a','H C')},
  {id:'toon56',title:'Counting Stars Song',age:'3+',duration:'3:15',category:['education','songs'],src:'https://youtu.be/TrzN1glPVyk',poster:placeholder('#fbcfe8','#831843','H C')}
];

let kidLock = true;
let unlocked = false;
const DEFAULT_PIN = '1234';
let filtered = [...CATALOG];
let currentIndex = -1;

const grid = document.getElementById('grid');
const search = document.getElementById('search');
const scrim = document.getElementById('scrim');
const nowTitle = document.getElementById('nowTitle');
const nowMeta = document.getElementById('nowMeta');
const closeBtn = document.getElementById('closeBtn');
const nextBtn = document.getElementById('nextBtn');
const prevBtn = document.getElementById('prevBtn');
const lockBtn = document.getElementById('lockBtn');
const lockState = document.getElementById('lockState');
const pinInput = document.getElementById('pin');
const pinBtn = document.getElementById('pinBtn');

function renderCards(list){
  grid.innerHTML = '';
  list.forEach((item, idx) => {
    const card = document.createElement('article');
    card.className = 'card';
    card.innerHTML = `
      <div class="thumb">
        <img src="${item.poster}" alt="${item.title}"/>
        <span class="playBadge">▶ Play</span>
      </div>
      <div class="meta">
        <h3 class="title">${item.title}</h3>
        <p class="sub">${item.age} • ${item.duration}</p>
      </div>`;
    card.addEventListener('click', () => openPlayer(idx));
    grid.appendChild(card);
  });
}

function applyFilters(){
  const q = search.value.trim().toLowerCase();
  const activeCat = document.querySelector('.chip.active')?.dataset.cat || 'all';
  filtered = CATALOG.filter(v => {
    const matchesQ = !q || v.title.toLowerCase().includes(q);
    const matchesCat = activeCat==='all' || v.category.includes(activeCat);
    return matchesQ && matchesCat;
  });
  renderCards(filtered);
}

function openPlayer(filteredIndex){
  currentIndex = filteredIndex;
  const item = filtered[currentIndex];
  if(!item) return;

  let videoId = '';
  if (item.src.includes('youtu.be')) {
    videoId = item.src.split('/').pop().split('?')[0];
  } else if (item.src.includes('youtube.com/watch')) {
    videoId = new URL(item.src).searchParams.get('v');
  }

  document.getElementById('player').innerHTML = `
    <iframe width="100%" height="480"
      src="https://www.youtube.com/embed/${videoId}?autoplay=1&rel=0"
      frameborder="0" allow="autoplay; encrypted-media" allowfullscreen>
    </iframe>
  `;

  nowTitle.textContent = item.title;
  nowMeta.textContent = `${item.age} • ${item.duration}`;
  scrim.classList.add('open');
}

function closePlayer(){
  if(kidLock && !unlocked) return;
  document.getElementById('player').innerHTML = '';
  scrim.classList.remove('open');
}

function nextVideo(){
  if(currentIndex < filtered.length - 1){
    openPlayer(currentIndex + 1);
  } else {
    openPlayer(0);
  }
}

function prevVideo(){
  if(currentIndex > 0){
    openPlayer(currentIndex - 1);
  } else {
    openPlayer(filtered.length - 1);
  }
}

function setKidLock(state){
  kidLock = state;
  lockState.textContent = kidLock ? 'ON' : 'OFF';
  lockBtn.style.background = kidLock ? 'var(--ink)' : 'var(--primary)';
}

search.addEventListener('input', applyFilters);
document.querySelectorAll('.chip[data-cat]').forEach(chip => {
  chip.addEventListener('click', () => {
    document.querySelectorAll('.chip[data-cat]').forEach(c => c.classList.remove('active'));
    chip.classList.add('active');
    applyFilters();
  });
});
closeBtn.addEventListener('click', closePlayer);
nextBtn.addEventListener('click', nextVideo);
prevBtn.addEventListener('click', prevVideo);

scrim.addEventListener('click', (e)=>{ if(e.target === scrim) closePlayer(); });

pinBtn.addEventListener('click', () => {
  if(unlocked){
    unlocked = false;
    setKidLock(true);
  } else if(pinInput.value === DEFAULT_PIN){
    unlocked = true;
    setKidLock(false);
    pinInput.value = '';
  } else {
    alert('Incorrect PIN');
  }
});

lockBtn.addEventListener('click', () => {
  if(unlocked){
    setKidLock(!kidLock);
  } else {
    alert('Enter PIN to unlock first.');
  }
});

// Initial render
applyFilters();
setKidLock(true);
</script>
</body>
</html> 
