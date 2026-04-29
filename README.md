<canvas id="c"></canvas>

<div id="ui"></div>

<style>
body{margin:0;overflow:hidden;background:#050816;font-family:sans-serif;}
canvas{display:block;}

#ui{
position:fixed;
top:0;
left:0;
right:0;
padding:10px;
display:flex;
flex-wrap:wrap;
gap:6px;
color:white;
}

button{
background:#0b1a3a;
color:white;
border:1px solid #00e5ff;
padding:8px 10px;
cursor:pointer;
}

.panel{
position:fixed;
bottom:0;
left:0;
right:0;
background:rgba(0,0,0,0.4);
padding:10px;
color:white;
}
</style>

<script>
const c=document.getElementById("c");
const ctx=c.getContext("2d");

c.width=innerWidth;
c.height=innerHeight;

const W=c.width;
const H=c.height;

const groundY=H-120;

// =========================
// ENGINE CORE (AAA STRUCTURE)
// =========================
const Engine = {
mode:"menu",
tool:"block",
camera:{x:0,y:0},
shake:0,
zoom:1,

player:{
x:100,y:groundY-40,
w:40,h:40,
vy:0,
gravity:1
},

entities:[],
history:[], // undo stack
levelName:"",

music:null,
audioCtx:null,
analyser:null,

bpm:120,
beatInterval:60000/120,
lastBeat:performance.now(),

selected:null,
dragging:false
};

// =========================
// INPUT
// =========================
let keys={};

addEventListener("keydown",e=>{
keys[e.code]=true;
if(e.code==="Space") Engine.buffer=6;
});

addEventListener("keyup",e=>{
keys[e.code]=false;
});

// =========================
// UI SYSTEM
// =========================
const ui=document.getElementById("ui");

function setMenu(){
Engine.mode="menu";

ui.innerHTML=`
<button onclick="setEditor()">Editor</button>
<button onclick="openOnline()">Online Levels</button>
<button onclick="playLevel()">Play</button>
`;
}

function setEditor(){
Engine.mode="editor";

ui.innerHTML=`
<button onclick="setTool('block')">Block</button>
<button onclick="setTool('spike')">Spike</button>
<button onclick="setTool('speed')">Speed</button>
<button onclick="setTool('gravity')">Gravity</button>

<button onclick="undo()">Undo</button>
<button onclick="save()">Save</button>
<button onclick="exportLevel()">Export</button>
<button onclick="setMenu()">Menu</button>
`;
}

function openOnline(){
Engine.mode="online";

ui.innerHTML=`
<div class="panel">
<h3>Online Levels (Codes)</h3>
<input id="code" placeholder="paste level code"/>
<button onclick="loadCode()">Load</button>
<button onclick="setMenu()">Back</button>
</div>
`;
}

// =========================
// LEVEL STORAGE (LOCAL + ONLINE SIM)
// =========================
const OnlineDB={
levels:[]
};

// =========================
// EDITOR INPUT
// =========================
canvas.addEventListener("mousedown",e=>{
if(Engine.mode!=="editor") return;

const x=e.offsetX+Engine.camera.x;
const y=e.offsetY;

const obj={
t:Engine.tool,
x:Math.floor(x/40)*40,
y:groundY
};

Engine.history.push([...Engine.entities]);
Engine.entities.push(obj);
});

// drag select
canvas.addEventListener("mousemove",e=>{
if(!Engine.dragging) return;

let x=e.offsetX+Engine.camera.x;
if(Engine.selected){
Engine.selected.x=Math.floor(x/40)*40;
}
});

// =========================
// TOOLS
// =========================
function setTool(t){ Engine.tool=t; }

// =========================
// UNDO SYSTEM
// =========================
function undo(){
Engine.entities = Engine.history.pop() || Engine.entities;
}

// =========================
// SAVE / EXPORT / LOAD
// =========================
function save(){
localStorage.setItem("aaa_level",JSON.stringify(Engine.entities));
}

function exportLevel(){
prompt("LEVEL CODE:",btoa(JSON.stringify(Engine.entities)));
}

function loadCode(){
let code=document.getElementById("code").value;
Engine.entities=JSON.parse(atob(code));
Engine.mode="play";
}

// =========================
// MUSIC SYNC 2.0
// =========================
function beat(){
Engine.shake=8;
document.body.style.transform="scale(1.01)";
setTimeout(()=>document.body.style.transform="scale(1)",50);
}

// optional waveform hook
function musicUpdate(){
if(!Engine.analyser) return;
const data=new Uint8Array(Engine.analyser.frequencyBinCount);
Engine.analyser.getByteFrequencyData(data);

let avg=0;
for(let i=0;i<data.length;i++) avg+=data[i];
avg/=data.length;

if(avg>140){
Engine.shake=4;
}
}

// =========================
// GAMEPLAY UPDATE
// =========================
function update(){

// beat clock
if(performance.now()-Engine.lastBeat>Engine.beatInterval){
Engine.lastBeat=performance.now();
beat();
}

musicUpdate();

// physics
let p=Engine.player;

if(p.y+p.h>=groundY) Engine.coyote=6;
else Engine.coyote--;

if(Engine.buffer>0) Engine.buffer--;

// jump
if(Engine.buffer>0 && Engine.coyote>0){
p.vy=-12*p.gravity;
Engine.buffer=0;
Engine.coyote=0;
}

// gravity
p.vy+=0.6*p.gravity;
p.y+=p.vy;

if(p.y+p.h>groundY){
p.y=groundY-p.h;
p.vy=0;
}

// camera follow
Engine.camera.x += (p.x-Engine.camera.x-150)*0.08;

// collisions
for(let o of Engine.entities){
let ox=o.x-Engine.camera.x;

if(o.t==="block"){
if(collide(p,{x:ox,y:o.y,w:40,h:40})){
p.y=o.y-p.h;
p.vy=0;
}
}

if(o.t==="spike"){
if(collide(p,{x:ox,y:o.y,w:40,h:40})){
reset();
Engine.shake=12;
}
}

if(o.t==="speed"){
Engine.camera.x+=2;
}

if(o.t==="gravity"){
p.gravity*=-1;
}
}
}

// =========================
// COLLISION
// =========================
function collide(a,b){
return a.x<b.x+b.w &&
a.x+a.w>b.x &&
a.y<b.y+b.h &&
a.y+a.h>b.y;
}

// =========================
// RESET
// =========================
function reset(){
Engine.player.y=groundY-40;
Engine.player.vy=0;
Engine.camera.x=0;
Engine.shake=10;
}

// =========================
// RENDER
// =========================
function draw(){

ctx.clearRect(0,0,W,H);

// shake
ctx.save();
ctx.translate((Math.random()-0.5)*Engine.shake,(Math.random()-0.5)*Engine.shake);
Engine.shake*=0.9;

// bg
ctx.fillStyle="#050816";
ctx.fillRect(0,0,W,H);

// ground
ctx.fillStyle="#0a2a4a";
ctx.fillRect(0,groundY,W,200);

// entities
for(let o of Engine.entities){
let x=o.x-Engine.camera.x;

if(o.t==="block"){
ctx.fillStyle="#0b2a4a";
ctx.fillRect(x,o.y,40,40);
}

if(o.t==="spike"){
ctx.fillStyle="#ff3d81";
ctx.beginPath();
ctx.moveTo(x,o.y+40);
ctx.lineTo(x+20,o.y);
ctx.lineTo(x+40,o.y+40);
ctx.closePath();
ctx.fill();
}

if(o.t==="speed"){
ctx.fillStyle="#ffd84d";
ctx.fillRect(x,o.y,40,40);
}

if(o.t==="gravity"){
ctx.fillStyle="#00e5ff";
ctx.fillRect(x,o.y,40,40);
}
}

// player
ctx.fillStyle="#00e5ff";
ctx.fillRect(Engine.player.x,Engine.player.y,40,40);

// UI text
ctx.fillStyle="#fff";
ctx.fillText("MODE:"+Engine.mode,20,20);

ctx.restore();
}

// =========================
// MUSIC LOADER
// =========================
document.addEventListener("keydown",e=>{
if(e.key==="m"){
let audio=new Audio("your-song.mp3"); // placeholder
audio.play();
}
});

// =========================
// LOOP
// =========================
function loop(){
update();
draw();
requestAnimationFrame(loop);
}

loop();

// =========================
// START
// =========================
setMenu();
</script>
