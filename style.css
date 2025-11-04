// interactions and animations
const openBtn = document.getElementById('openBtn');
const noOpenBtn = document.getElementById('noOpenBtn');
const overlay = document.getElementById('overlay');
const modal = document.getElementById('modal');
const modalContent = document.getElementById('modalContent');
const closeModal = document.getElementById('closeModal');
const fallArea = document.getElementById('fallArea');
const girl = document.getElementById('girl');

// heartfelt English message (you can edit)
const loveMessage = `
  <h2 style="text-align:center;margin:4px 0 6px;color:#d8436e">My Dearest Mohammed,</h2>
  <p>When I think of you my heart fills with warmth and gratitude. You are my safe place and my biggest joy — the person who understands me, supports my dreams, and makes every small moment beautiful. I love you more than words can fully say. Your kindness, your laugh, and your presence mean the world to me. I am so grateful for you, for your patience, for every smile you give me. You make me better, braver, and so incredibly happy.</p>
  <p>Thank you for being you. I will always cherish our time together and hold you close in my heart.</p>
  <p style="text-align:center;margin-top:10px;font-weight:700;color:#ff5c8a">With all my love, <br/> — Nada 💖</p>
`;

// functions to show modal with content
function showModal(html) {
  modalContent.innerHTML = html;
  overlay.classList.remove('hidden');
}
function hideModal(){ overlay.classList.add('hidden'); stopFalling(); }

// falling petals & kisses generator
let fallTimer = null;
function startFalling() {
  stopFalling();
  fallTimer = setInterval(()=> {
    createFalling(randomChoice(['🌹','💋','🌸']), Math.random()*30 + 14);
  }, 180);
}
function stopFalling(){
  if (fallTimer) clearInterval(fallTimer);
  // remove existing nodes after a little time
  setTimeout(()=> {
    document.querySelectorAll('.petal,.heart').forEach(n=> n.remove());
  }, 2000);
}
function randomChoice(arr){ return arr[Math.floor(Math.random()*arr.length)]; }

function createFalling(symbol, size){
  const el = document.createElement('div');
  el.className = (symbol==='💋' ? 'heart' : 'petal');
  el.textContent = symbol;
  el.style.fontSize = (size) + 'px';
  const startLeft = Math.random() * window.innerWidth;
  el.style.left = startLeft + 'px';
  el.style.top = '-40px';
  fallArea.appendChild(el);

  const duration = 3500 + Math.random()*2200;
  const rotate = (Math.random()*360) + 'deg';
  el.animate([
    { transform: `translateY(0) rotate(0deg)`, opacity: 1},
    { transform: `translateY(${window.innerHeight + 60}px) rotate(${rotate})`, opacity: 0.1 }
  ], {duration: duration, easing: 'linear'});
  // remove after duration
  setTimeout(()=> el.remove(), duration + 50);
}

// open button behavior
openBtn.addEventListener('click', () => {
  // show message and start falling animation
  showModal(loveMessage + `<div style="text-align:center;margin-top:10px"><button id="closeOpen">Close</button></div>`);
  startFalling();
  // optional: play a soft sound? (not included)
});

// don't open -> sad flow
noOpenBtn.addEventListener('click', () => {
  const sadHtml = `
    <h3 style="text-align:center;color:#444">She looks sad...</h3>
    <p style="text-align:center">She asks quietly:</p>
    <div class="sadFace">"Do you love me?"</div>
    <div class="choiceRow">
      <button id="yesLove" style="background:#ff9ab3;color:white">Yes</button>
      <button id="noLove" class="secondary">No</button>
    </div>
  `;
  showModal(sadHtml);
});

// close modal handlers (delegation)
overlay.addEventListener('click', (e)=>{
  if (e.target === overlay) hideModal();
});
closeModal.addEventListener('click', hideModal);

// delegation for dynamically added buttons
modal.addEventListener('click', (e) => {
  if (e.target.id === 'yesLove') {
    // if yes -> show the love message again
    showModal(loveMessage + `<div style="text-align:center;margin-top:10px"><button id="closeOpen">Close</button></div>`);
    startFalling();
  } else if (e.target.id === 'noLove') {
    // show broken heart
    stopFalling();
    modalContent.innerHTML = `<div class="broken">💔</div><p style="text-align:center;color:#666">Hearts break, but every feeling teaches us something. I hope you still treat her kindly.</p><div style="text-align:center;margin-top:8px"><button id="closeSad" class="secondary">Close</button></div>`;
  } else if (e.target.id === 'closeOpen' || e.target.id === 'closeSad') {
    hideModal();
  }
});