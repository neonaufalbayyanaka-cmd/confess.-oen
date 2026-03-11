<!DOCTYPE html><html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>confess.oen</title><style>
body{
  margin:0;
  font-family:"Poppins",sans-serif;
  background:linear-gradient(135deg,#ffd6e7,#ffc0d6,#ffb3cc);
  display:flex;
  align-items:center;
  justify-content:center;
  height:100vh;
}

.container{
  background:white;
  width:380px;
  padding:25px;
  border-radius:20px;
  box-shadow:0 10px 25px rgba(0,0,0,0.15);
  text-align:center;
}

h1{
  color:#ff4f87;
  margin-bottom:5px;
}

.subtitle{
  font-size:13px;
  color:#888;
  margin-bottom:20px;
}

label{
  display:block;
  text-align:left;
  font-size:13px;
  margin-top:10px;
  color:#555;
}

input, textarea{
  width:100%;
  padding:10px;
  border-radius:10px;
  border:1px solid #ffd1df;
  margin-top:5px;
  font-family:inherit;
}

textarea{
  resize:none;
  height:80px;
}

input[type=file]{
  background:#fff0f6;
}

button{
  margin-top:18px;
  width:100%;
  padding:12px;
  border:none;
  border-radius:12px;
  background:#ff4f87;
  color:white;
  font-size:15px;
  cursor:pointer;
}

.result{
  margin-top:20px;
  background:#fff0f6;
  padding:15px;
  border-radius:12px;
  display:none;
}

.lover{
  font-weight:bold;
  color:#ff2f73;
}

.song{
  font-style:italic;
  font-size:14px;
  margin-top:6px;
}

audio{
  margin-top:10px;
  width:100%;
}

.buttons{
  position:relative;
  height:60px;
  margin-top:10px;
}

.yes{
  width:120px;
  position:absolute;
  left:20px;
  background:#ff4f87;
}

.no{
  width:120px;
  position:absolute;
  right:20px;
  background:#ffa3c2;
}

/* cute animation */
.thankyou{
  display:none;
  font-size:22px;
  color:#ff2f73;
  font-weight:600;
  margin-top:15px;
  animation:pop 0.6s ease infinite alternate;
}

@keyframes pop{
  from{transform:scale(1)}
  to{transform:scale(1.15)}
}

.finalMessage{
  display:none;
  margin-top:15px;
  font-size:16px;
}

</style></head><body><div class="container"><h1>💗 confess.oen 💗</h1>
<div class="subtitle">A cute way to confess your feelings</div><label>Lover's Name</label> <input id="lover" type="text" placeholder="Her name...">

<label>Your Message</label>

<textarea id="message" placeholder="Write your feelings..."></textarea><label>Song for your Lover</label> <input id="song" type="text" placeholder="Song title...">

<label>Upload BGM</label> <input id="bgm" type="file" accept="audio/*">

<button onclick="confess()">Send Confession 💌</button>

<div class="result" id="result"><div>For <span class="lover" id="rlover"></span> 💕</div><div class="song" id="rsong"></div><audio id="player" controls></audio>

<div style="margin-top:18px">
<p style="color:#ff4f87;font-weight:600">Will you be mine? 💗</p><div class="buttons">
<button id="yesBtn" class="yes">Yes 💞</button>
<button id="noBtn" class="no">No</button>
</div><div class="thankyou" id="thankyou">Makasih yaa nyaaah 💗</div><div class="finalMessage" id="finalMessage">
<p id="rmessage"></p>
</div></div></div></div><script>

function confess(){

let lover=document.getElementById("lover").value;
let message=document.getElementById("message").value;
let song=document.getElementById("song").value;
let bgm=document.getElementById("bgm").files[0];

if(lover=="" || message==""){
alert("Isi dulu Lover's Name dan Your Message 💗");
return;
}

window.savedMessage = message;

document.getElementById("result").style.display="block";

document.getElementById("rlover").innerText=lover;

if(song!=""){
document.getElementById("rsong").innerText="Song for you: " + song;
}

if(bgm){
let audio=document.getElementById("player");
audio.src=URL.createObjectURL(bgm);
}

}


const noBtn=document.getElementById('noBtn');

// NO button impossible to click
noBtn.addEventListener('mouseover',()=>{
let x=Math.random()*200;
let y=Math.random()*40;
noBtn.style.left=x+'px';
noBtn.style.top=y+'px';
});


const yesBtn=document.getElementById('yesBtn');

// YES button flow

yesBtn.addEventListener('click',()=>{

let thank=document.getElementById("thankyou");
let final=document.getElementById("finalMessage");

thank.style.display="block";

setTimeout(()=>{
thank.style.display="none";
final.style.display="block";
document.getElementById("rmessage").innerText=window.savedMessage;
},2000);

});

</script></body>
</html>
