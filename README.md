<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Royal Birthday Surprise - Gulshita</title>

<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700&family=Playfair+Display:wght@500;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  background: radial-gradient(ellipse at center, #26151a 0%, #100b0d 48%, #030304 100%);
  color: white;
  font-family: Poppins, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow-x: hidden;
  text-align: center;
}

body::before {
  content: "";
  position: fixed;
  inset: 0;
  background-image: radial-gradient(#e5c17d 1px, transparent 1px);
  background-size: 65px 65px;
  opacity: .17;
  animation: stars 15s linear infinite;
}

@keyframes stars {
  to { background-position: 65px 65px; }
}

.container {
  width: 94%;
  max-width: 510px;
  padding: 35px 15px;
  position: relative;
  z-index: 2;
}

.crown {
  font-size: 38px;
  filter: drop-shadow(0 0 15px gold);
  margin-bottom: 12px;
}

.top {
  font-family: Cinzel, serif;
  font-size: 11px;
  color: #d8b477;
  letter-spacing: 5px;
}

.name {
  font-family: Cinzel, serif;
  font-size: clamp(29px, 8vw, 43px);
  color: #f5d59c;
  text-shadow: 0 0 15px #c18a45;
  margin: 20px 0 10px;
  overflow-wrap: anywhere;
}

.subtitle {
  color: #c9b8a1;
  font-size: 12px;
  letter-spacing: 2px;
  margin-bottom: 25px;
}

.watch {
  width: 220px;
  height: 220px;
  margin: 0 auto 28px;
  border-radius: 50%;
  border: 2px solid #d7ad65;
  background: radial-gradient(circle, #291a1b, #090708 72%);
  box-shadow: 0 0 15px rgba(219,175,98,.5),
              0 0 45px rgba(219,175,98,.15),
              inset 0 0 25px #000;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  animation: watchGlow 3s infinite alternate;
}

@keyframes watchGlow {
  to {
    box-shadow: 0 0 30px #c49a57,
                0 0 65px rgba(196,154,87,.25),
                inset 0 0 35px #000;
  }
}

.watch::before {
  content: "";
  position: absolute;
  inset: 9px;
  border: 1px solid rgba(226,188,116,.4);
  border-radius: 50%;
}

.watch-inner {
  font-family: Cinzel, serif;
  color: #f3d49b;
}

.watch-inner small {
  display: block;
  font-size: 10px;
  letter-spacing: 3px;
  margin-bottom: 12px;
}

.watch-inner strong {
  font-size: 39px;
  text-shadow: 0 0 18px gold;
}

.watch-inner span {
  display: block;
  font-size: 9px;
  color: #d0b27e;
  letter-spacing: 3px;
  margin-top: 8px;
}

.count-title {
  font-family: Cinzel, serif;
  font-size: 13px;
  color: #e7c58b;
  letter-spacing: 3px;
  margin-bottom: 18px;
}

.countdown {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 9px;
}

.box {
  padding: 19px 3px;
  border: 1px solid #a9814e;
  border-radius: 13px;
  background: linear-gradient(145deg,#35221e,#100b0c);
  box-shadow: 0 0 15px rgba(212,168,95,.15);
}

.number {
  display: block;
  font-family: Cinzel, serif;
  font-size: clamp(22px, 6vw, 32px);
  color: #ffe0a4;
  text-shadow: 0 0 13px #e2b35c;
  font-variant-numeric: tabular-nums;
}

.unit {
  display: block;
  font-size: 8px;
  letter-spacing: 1px;
  color: #d3b58b;
  margin-top: 8px;
}

.quote {
  font-family: "Playfair Display", serif;
  color: #d7c2a7;
  font-size: 15px;
  font-style: italic;
  line-height: 1.9;
  margin-top: 27px;
}

.footer {
  color: #b89562;
  font-size: 9px;
  letter-spacing: 3px;
  margin-top: 25px;
}

button {
  padding: 14px 27px;
  border: 1px solid #e9c486;
  border-radius: 30px;
  background: linear-gradient(120deg,#5d301c,#bb8a43,#5d301c);
  color: white;
  font-size: 11px;
  letter-spacing: 2px;
  margin-top: 20px;
  cursor: pointer;
  box-shadow: 0 0 15px rgba(219,175,98,.25);
}

button:active {
  transform: scale(.96);
}

#birthday {
  display: none;
  animation: reveal 2s ease;
}

@keyframes reveal {
  from { opacity: 0; transform: scale(.8); }
  to { opacity: 1; transform: scale(1); }
}

#birthday h2 {
  font-family: Cinzel, serif;
  color: #ffdf9c;
  font-size: 30px;
  text-shadow: 0 0 20px gold;
  margin: 22px 0;
}

.message {
  font-family: "Playfair Display", serif;
  color: #f1dce0;
  line-height: 2;
  font-size: 16px;
  margin: 20px 0;
}

.particle {
  position: fixed;
  bottom: -30px;
  color: #eac47f;
  pointer-events: none;
  z-index: 1;
  animation: float 6s linear forwards;
}

@keyframes float {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

.music-status {
  color: #d8b477;
  font-size: 10px;
  margin-top: 12px;
  letter-spacing: 1px;
}
</style>
</head>

<body>

<div class="container">

<div id="countdownSection">

  <div class="crown">👑</div>
  <div class="top"> HAPPY BIRTHDAY IN ADVANCE </div>

  <div class="name" id="personName">GULSHITA JIII</div>

  <div class="subtitle">A DAY WRITTEN IN THE STARS ✨</div>

  <div class="watch">
    <div class="watch-inner">
      <small>THE SPECIAL DAY</small>
      <strong>01:01</strong>
      <span>JANUARY • 2027</span>
    </div>
  </div>

  <div class="count-title">TIME UNTIL YOUR SPECIAL DAY</div>

  <div class="countdown">

    <div class="box">
      <span class="number" id="days">000</span>
      <span class="unit">DAYS</span>
    </div>

    <div class="box">
      <span class="number" id="hours">00</span>
      <span class="unit">HOURS</span>
    </div>

    <div class="box">
      <span class="number" id="minutes">00</span>
      <span class="unit">MINUTES</span>
    </div>

    <div class="box">
      <span class="number" id="seconds">00</span>
      <span class="unit">SECONDS</span>
    </div>

  </div>

  <div class="quote">
    "Some moments are precious,<br>
    some people are priceless..." ❤️
  </div>

  <button id="musicButton" onclick="toggleMusic()">
    🎵 ENABLE BIRTHDAY MUSIC
  </button>

  <div class="music-status" id="musicStatus">
    Tap to start Gulshita's birthday melody ❤️
  </div>

  <div class="footer">
    MADE WITH LOVE • JUST FOR YOU
  </div>

</div>

<div id="birthday">

  <div class="crown">👑</div>

  <h2>HAPPY BIRTHDAY</h2>

  <div class="name" id="birthdayName">GULSHITA</div>

  <div style="font-size:55px">🎂 🌹</div>

  <div class="message">
    Today is your day! ❤️<br><br>

    May your life be filled with endless happiness,
    beautiful memories and countless blessings.<br><br>

    May every dream of yours come true.<br><br>

    Keep smiling, keep shining and stay blessed! ✨<br><br>

    You are truly someone special. 💖
  </div>

  <div style="font-size:40px">🌹 💖 🌹</div>

  <button onclick="celebrate()">CELEBRATE AGAIN 🎉</button>

  <button onclick="toggleMusic()" id="birthdayMusicButton">
    🔇 STOP MUSIC
  </button>

  <div class="music-status" id="birthdayMusicStatus"></div>

</div>

</div>

<script>

// SPECIAL PERSON
const PERSON_NAME = "GULSHITA JIII";

// BIRTHDAY: 1 JANUARY 2027, MIDNIGHT IST
const birthdayDate =
new Date("2027-01-01T00:00:00+05:30").getTime();

document.getElementById("personName").innerText = PERSON_NAME;
document.getElementById("birthdayName").innerText = PERSON_NAME;

let audioContext = null;
let musicEnabled = false;
let birthdayShown = false;
let timer = null;
let musicPlaying = false;
let musicTimer = null;


// CREATE AUDIO
function getAudio() {

  const AudioClass = window.AudioContext || window.webkitAudioContext;

  if (!AudioClass) {
    alert("Your browser does not support audio.");
    return false;
  }

  if (!audioContext) {
    audioContext = new AudioClass();
  }

  audioContext.resume();
  return true;
}


// ENABLE OR STOP MUSIC
function toggleMusic() {

  if (!musicEnabled) {

    if (!getAudio()) return;

    musicEnabled = true;

    document.getElementById("musicButton").innerText =
      "🔇 STOP BIRTHDAY MUSIC";

    document.getElementById("birthdayMusicButton").innerText =
      "🔇 STOP MUSIC";

    document.getElementById("musicStatus").innerText =
      "🎶 Gulshita's birthday music is playing!";

    document.getElementById("birthdayMusicStatus").innerText =
      "🎶 Music is playing for you!";

    playBirthdayMusic();

  } else {

    musicEnabled = false;
    musicPlaying = false;

    clearTimeout(musicTimer);

    if (audioContext) {
      audioContext.suspend();
    }

    if ("speechSynthesis" in window) {
      window.speechSynthesis.cancel();
    }

    document.getElementById("musicButton").innerText =
      "🎵 ENABLE BIRTHDAY MUSIC";

    document.getElementById("birthdayMusicButton").innerText =
      "🎵 PLAY MUSIC";

    document.getElementById("musicStatus").innerText =
      "Music stopped.";

    document.getElementById("birthdayMusicStatus").innerText =
      "Music stopped.";
  }
}


// HAPPY BIRTHDAY MELODY
function playBirthdayMusic() {

  if (!musicEnabled || musicPlaying || !audioContext) return;

  musicPlaying = true;

  const ctx = audioContext;
  const start = ctx.currentTime + 0.15;

  const notes = [

    [293.66,0.45],[293.66,0.45],
    [329.63,0.90],[293.66,0.90],
    [392.00,0.90],[369.99,1.50],

    [293.66,0.45],[293.66,0.45],
    [329.63,0.90],[293.66,0.90],
    [440.00,0.90],[392.00,1.50],

    [293.66,0.45],[293.66,0.45],
    [587.33,0.90],[493.88,0.90],
    [392.00,0.90],[369.99,0.90],
    [329.63,1.50],

    [523.25,0.45],[523.25,0.45],
    [493.88,0.90],[392.00,0.90],
    [440.00,0.90],[392.00,1.80]

  ];

  let position = start;

  notes.forEach(note => {

    const frequency = note[0];
    const duration = note[1];

    const oscillator = ctx.createOscillator();
    const volume = ctx.createGain();

    oscillator.type = "triangle";
    oscillator.frequency.value = frequency;

    volume.gain.setValueAtTime(0.0001,position);

    volume.gain.exponentialRampToValueAtTime(
      0.16,position+0.04
    );

    volume.gain.setValueAtTime(
      0.16,position+duration*0.7
    );

    volume.gain.exponentialRampToValueAtTime(
      0.0001,position+duration
    );

    oscillator.connect(volume);
    volume.connect(ctx.destination);

    oscillator.start(position);
    oscillator.stop(position+duration+0.03);

    position += duration+0.06;

  });

  const totalDuration = (position-start)*1000;

  // ANNOUNCE GULSHITA AFTER THE MUSIC
  musicTimer = setTimeout(() => {

    if (!musicEnabled) {
      musicPlaying = false;
      return;
    }

    speakBirthday();

    // Repeat melody after announcement
    musicTimer = setTimeout(() => {

      musicPlaying = false;

      if (musicEnabled) {
        playBirthdayMusic();
      }

    }, 5000);

  }, totalDuration+300);

}


// VOICE ANNOUNCEMENT
function speakBirthday() {

  if (!("speechSynthesis" in window) || !musicEnabled) return;

  window.speechSynthesis.cancel();

  const message = new SpeechSynthesisUtterance(
    "Happy Birthday Gulshita! May your life be full of happiness, love and blessings. Keep smiling and shining!"
  );

  message.lang = "en-IN";
  message.rate = 0.88;
  message.pitch = 1.15;
  message.volume = 1;

  window.speechSynthesis.speak(message);
}


// SHOW BIRTHDAY
function showBirthday() {

  if (birthdayShown) return;

  birthdayShown = true;

  document.getElementById("countdownSection").style.display = "none";
  document.getElementById("birthday").style.display = "block";

  celebrate();

  if (musicEnabled && audioContext) {
    document.getElementById("birthdayMusicStatus").innerText =
      "❤️ Happy Birthday Gulshita! Music is playing!";
  } else {
    document.getElementById("birthdayMusicStatus").innerText =
      "Tap Play Music to hear the birthday melody!";
  }
}


// LIVE COUNTDOWN
function updateCountdown() {

  const difference = birthdayDate-Date.now();

  if (difference <= 0) {

    showBirthday();
    clearInterval(timer);
    return;

  }

  const d = Math.floor(difference/86400000);
  const h = Math.floor((difference%86400000)/3600000);
  const m = Math.floor((difference%3600000)/60000);
  const s = Math.floor((difference%60000)/1000);

  document.getElementById("days").innerText =
    String(d).padStart(3,"0");

  document.getElementById("hours").innerText =
    String(h).padStart(2,"0");

  document.getElementById("minutes").innerText =
    String(m).padStart(2,"0");

  document.getElementById("seconds").innerText =
    String(s).padStart(2,"0");

}


// GOLDEN FLOATING PARTICLES
setInterval(() => {

  const p = document.createElement("div");

  p.className = "particle";

  p.innerText = ["✦","✧","✨","♡","🌹"][
    Math.floor(Math.random()*5)
  ];

  p.style.left = Math.random()*100+"vw";
  p.style.fontSize = (12+Math.random()*18)+"px";
  p.style.animationDuration = (4+Math.random()*5)+"s";

  document.body.appendChild(p);

  setTimeout(() => p.remove(),9000);

},700);


// CELEBRATION
function celebrate() {

  for(let i=0;i<60;i++) {

    const p = document.createElement("div");

    p.className = "particle";

    p.innerText = ["🎉","💖","🌹","✨","❤️"][
      Math.floor(Math.random()*5)
    ];

    p.style.left = Math.random()*100+"vw";
    p.style.fontSize = (15+Math.random()*20)+"px";
    p.style.animationDuration = (3+Math.random()*4)+"s";

    document.body.appendChild(p);

    setTimeout(() => p.remove(),7000);

  }

}


// START
updateCountdown();
timer = setInterval(updateCountdown,1000);

</script>

</body>
</html>
