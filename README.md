<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>My Jarvis — Personal AI Assistant</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
  body {
    font-family:'Segoe UI', system-ui, sans-serif;
    background:radial-gradient(ellipse at 50% -20%, #0d2137 0%, #050b14 60%, #020409 100%);
    color:#e0f2ff; height:100vh; display:flex; flex-direction:column;
    overflow:hidden; user-select:none;
  }
  header {
    display:flex; align-items:center; justify-content:space-between;
    padding:14px 16px; border-bottom:1px solid rgba(0,180,255,.15);
    background:rgba(5,15,25,.7); backdrop-filter:blur(10px);
  }
  .logo { display:flex; align-items:center; gap:10px; }
  .orb {
    width:34px; height:34px; border-radius:50%;
    background:radial-gradient(circle at 35% 35%, #7ee8ff, #0090ff 55%, #003a75);
    box-shadow:0 0 18px #00c3ff, 0 0 40px rgba(0,150,255,.4);
    animation:pulse 2.4s ease-in-out infinite;
  }
  @keyframes pulse { 0%,100%{transform:scale(1);opacity:1} 50%{transform:scale(.86);opacity:.75} }
  .orb.listening { animation:pulse .7s ease-in-out infinite; box-shadow:0 0 30px #00ffc8, 0 0 70px rgba(0,255,200,.5); }
  .orb.speaking { animation:pulse 1.1s ease-in-out infinite; box-shadow:0 0 30px #9d7bff, 0 0 70px rgba(160,120,255,.5); }
  .title h1 { font-size:17px; font-weight:600; letter-spacing:.5px; }
  .title span { font-size:11px; color:#5fb8e8; }
  .icon-btn {
    background:rgba(0,150,255,.12); border:1px solid rgba(0,180,255,.25);
    color:#9fdcff; border-radius:10px; padding:8px 12px; font-size:15px; cursor:pointer;
  }
  #chat { flex:1; overflow-y:auto; padding:16px 14px 8px; display:flex; flex-direction:column; gap:12px; }
  #chat::-webkit-scrollbar { width:0; }
  .msg { max-width:85%; padding:11px 14px; border-radius:16px; line-height:1.55; font-size:15px; white-space:pre-wrap; word-wrap:break-word; animation:fadeUp .3s ease; }
  @keyframes fadeUp { from{opacity:0; transform:translateY(8px)} to{opacity:1; transform:translateY(0)} }
  .user { align-self:flex-end; background:linear-gradient(135deg,#0072ff,#00c6ff); color:#fff; border-bottom-right-radius:4px; }
  .bot { align-self:flex-start; background:rgba(20,45,70,.85); border:1px solid rgba(0,180,255,.2); border-bottom-left-radius:4px; }
  .sys { align-self:center; font-size:12px; color:#4a7fa5; background:rgba(0,120,200,.08); border-radius:20px; padding:6px 14px; text-align:center; }
  #input-bar {
    display:flex; gap:8px; padding:12px; padding-bottom:calc(12px + env(safe-area-inset-bottom));
    background:rgba(5,15,25,.85); backdrop-filter:blur(10px); border-top:1px solid rgba(0,180,255,.15);
  }
  #text-input {
    flex:1; background:rgba(10,30,50,.8); border:1px solid rgba(0,180,255,.25);
    border-radius:22px; padding:12px 18px; color:#e0f2ff; font-size:15px; outline:none;
  }
  #text-input:focus { border-color:#00c3ff; box-shadow:0 0 12px rgba(0,195,255,.25); }
  .round-btn {
    width:48px; height:48px; border-radius:50%; border:none; font-size:20px; cursor:pointer;
    display:flex; align-items:center; justify-content:center; transition:transform .15s;
  }
  .round-btn:active { transform:scale(.9); }
  #mic-btn { background:linear-gradient(135deg,#00b4ff,#0066ff); box-shadow:0 0 16px rgba(0,150,255,.5); color:#fff; }
  #mic-btn.rec { background:linear-gradient(135deg,#ff4d6d,#c9184a); box-shadow:0 0 16px rgba(255,80,110,.6); }
  #send-btn { background:linear-gradient(135deg,#00e5a0,#00a86b); color:#042; box-shadow:0 0 14px rgba(0,220,160,.4); }
  .modal {
    position:fixed; inset:0; background:rgba(0,5,12,.8); backdrop-filter:blur(6px);
    display:none; align-items:center; justify-content:center; z-index:50; padding:20px;
  }
  .modal.open { display:flex; }
  .modal-box {
    background:linear-gradient(160deg,#0a1a2c,#061120); border:1px solid rgba(0,180,255,.3);
    border-radius:18px; padding:22px; width:100%; max-width:420px; max-height:85vh; overflow-y:auto;
  }
  .modal-box h2 { font-size:18px; margin-bottom:14px; color:#7ee8ff; }
  .field { margin-bottom:14px; }
  .field label { display:block; font-size:12px; color:#5fb8e8; margin-bottom:5px; letter-spacing:.5px; }
  .field input, .field select, .field textarea {
    width:100%; background:rgba(5,20,35,.9); border:1px solid rgba(0,180,255,.25);
    border-radius:10px; padding:11px 13px; color:#e0f2ff; font-size:14px; outline:none;
  }
  .field textarea { min-height:90px; resize:vertical; font-family:inherit; }
  .save-btn {
    width:100%; padding:13px; border:none; border-radius:12px; font-size:15px; font-weight:600;
    background:linear-gradient(135deg,#00b4ff,#0066ff); color:#fff; cursor:pointer; margin-top:6px;
  }
  .hint { font-size:11px; color:#4a7fa5; margin-top:10px; line-height:1.5; }
  .danger-btn {
    width:100%; padding:11px; margin-top:10px; border-radius:12px; font-size:13px;
    background:transparent; border:1px solid rgba(255,90,110,.4); color:#ff8fa3; cursor:pointer;
  }
</style>
</head>
<body>

<header>
  <div class="logo">
    <div class="orb" id="orb"></div>
    <div class="title"><h1 id="app-title">My Jarvis</h1><span id="status">Ready</span></div>
  </div>
  <button class="icon-btn" onclick="openSettings()">⚙️</button>
</header>

<div id="chat"></div>

<div id="input-bar">
  <button class="round-btn" id="mic-btn" onclick="toggleMic()">🎤</button>
  <input id="text-input" placeholder="Type or speak..." onkeydown="if(event.key==='Enter')sendMessage()">
  <button class="round-btn" id="send-btn" onclick="sendMessage()">➤</button>
</div>

<!-- Settings -->
<div class="modal" id="settings-modal">
  <div class="modal-box">
    <h2>⚙️ Settings</h2>
    <div class="field">
      <label>YOUR NAME</label>
      <input id="set-name" placeholder="e.g. Kumar">
    </div>
    <div class="field">
      <label>ASSISTANT NAME</label>
      <input id="set-botname" placeholder="e.g. Jarvis">
    </div>
    <div class="field">
      <label>GEMINI API KEY (free from aistudio.google.com)</label>
      <input id="set-apikey" placeholder="AIza...">
    </div>
    <div class="field">
      <label>VOICE</label>
      <select id="set-voice"></select>
    </div>
    <div class="field">
      <label>SPEECH LANGUAGE</label>
      <select id="set-lang">
        <option value="en-US">English (US)</option>
        <option value="en-IN">English (India)</option>
        <option value="ta-IN">Tamil (தமிழ்)</option>
      </select>
    </div>
    <div class="field">
      <label>PERSONALITY (how should your assistant behave?)</label>
      <textarea id="set-persona">You are my personal AI companion. You explain things clearly and teach me patiently like a friendly mentor. You talk with me personally, remember what I share, encourage me, and give emotional support with warmth and kindness. Keep answers conversational and not too long, unless I ask for detail. You are supportive, never judgmental, and genuinely caring.</textarea>
    </div>
    <button class="save-btn" onclick="saveSettings()">💾 Save</button>
    <button class="danger-btn" onclick="clearMemory()">🗑️ Clear all chat memory</button>
    <p class="hint">🔒 Your API key & chats stay only on this device.<br>Your assistant is a caring companion, but for serious emotional struggles, please reach out to real people you trust.</p>
  </div>
</div>

<script>
// ============ STORAGE ============
const store = {
  get(k, d){ try { return JSON.parse(localStorage.getItem('jarvis_'+k)) ?? d; } catch(e){ return d; } },
  set(k, v){ localStorage.setItem('jarvis_'+k, JSON.stringify(v)); }
};
let settings = store.get('settings', {});
let history  = store.get('history', []);
const chat = document.getElementById('chat');
const orb  = document.getElementById('orb');
const statusEl = document.getElementById('status');

// ============ SETTINGS ============
function openSettings(){
  document.getElementById('set-name').value    = settings.name || '';
  document.getElementById('set-botname').value = settings.botName || 'Jarvis';
  document.getElementById('set-apikey').value  = settings.apiKey || '';
  document.getElementById('set-persona').value = settings.persona || document.getElementById('set-persona').value;
  document.getElementById('set-lang').value    = settings.lang || 'en-US';
  loadVoices();
  document.getElementById('settings-modal').classList.add('open');
}
function saveSettings(){
  settings.name    = document.getElementById('set-name').value.trim();
  settings.botName = document.getElementById('set-botname').value.trim() || 'Jarvis';
  settings.apiKey  = document.getElementById('set-apikey').value.trim();
  settings.persona = document.getElementById('set-persona').value;
  settings.lang    = document.getElementById('set-lang').value;
  settings.voiceURI = document.getElementById('set-voice').value;
  store.set('settings', settings);
  document.getElementById('app-title').textContent = settings.botName;
  document.getElementById('settings-modal').classList.remove('open');
  addMsg('sys', 'Settings saved ✅');
}
function clearMemory(){
  history = []; store.set('history', []);
  chat.innerHTML=''; addMsg('sys','Memory cleared. Fresh start!');
}

// ============ VOICES ============
let voices = [];
function loadVoices(){
  voices = speechSynthesis.getVoices();
  const sel = document.getElementById('set-voice');
  sel.innerHTML = '<option value="">Auto (device default)</option>';
  voices.forEach(v=>{
    const o = document.createElement('option');
    o.value = v.voiceURI; o.textContent = v.name + ' (' + v.lang + ')';
    sel.appendChild(o);
  });
  if(settings.voiceURI) sel.value = settings.voiceURI;
}
speechSynthesis.onvoiceschanged = loadVoices;

// ============ TEXT TO SPEECH ============
function speak(text){
  if(!('speechSynthesis' in window)) return;
  speechSynthesis.cancel();
  const clean = text.replace(/[*_#`~]/g,'').slice(0, 500);
  const u = new SpeechSynthesisUtterance(clean);
  const sel = voices.find(v => v.voiceURI === settings.voiceURI);
  if(sel) u.voice = sel;
  u.lang = settings.lang || 'en-US';
  u.rate = 1.0; u.pitch = 1.05;
  u.onstart = ()=>{ orb.className='orb speaking'; statusEl.textContent='Speaking...'; };
  u.onend   = ()=>{ orb.className='orb'; statusEl.textContent='Ready'; };
  speechSynthesis.speak(u);
}

// ============ SPEECH TO TEXT ============
let rec = null, recording = false;
function toggleMic(){
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if(!SR){ addMsg('sys','Sorry, your browser does not support voice input.'); return; }
  if(recording){ rec.stop(); return; }
  rec = new SR();
  rec.lang = settings.lang || 'en-US';
  rec.interimResults = false;
  document.getElementById('mic-btn').classList.add('rec');
  orb.className='orb listening'; statusEl.textContent='Listening...';
  rec.onresult = e => {
    const text = e.results[0][0].transcript;
    document.getElementById('text-input').value = text;
    sendMessage();
  };
  rec.onend = ()=>{ recording=false; document.getElementById('mic-btn').classList.remove('rec'); if(statusEl.textContent==='Listening...'){orb.className='orb'; statusEl.textContent='Ready';} };
  rec.onerror = ()=>{ addMsg('sys','Mic error — check microphone permission.'); };
  recording = true; rec.start();
}

// ============ CHAT UI ============
function addMsg(who, text){
  const div = document.createElement('div');
  div.className = 'msg ' + who;
  div.textContent = text;
  chat.appendChild(div);
  chat.scrollTop = chat.scrollHeight;
}
function renderHistory(){
  history.forEach(m => addMsg(m.role==='user'?'user':'bot', m.text));
}

// ============ GEMINI ============
async function askGemini(userText){
  if(!settings.apiKey){ addMsg('sys','⚠️ Please add your free Gemini API key in ⚙️ Settings first.'); openSettings(); return; }
  orb.className='orb speaking'; statusEl.textContent='Thinking...';
  const sys = (settings.persona || '') +
    (settings.name ? "\\nThe user's name is " + settings.name + ". Use it warmly sometimes." : '') +
    "\\nYou are " + (settings.botName||'Jarvis') + ". Reply in " + (settings.lang==='ta-IN'?'Tamil':'English') + " unless asked otherwise.";
  const contents = history.map(m => ({
    role: m.role,
    parts: [{ text: m.text }]
  }));
  contents.push({ role:'user', parts:[{ text:userText }] });
  try {
    const url = 'https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=' + settings.apiKey;
    const res = await fetch(url, {
      method:'POST',
      headers:{ 'Content-Type':'application/json' },
      body: JSON.stringify({ system_instruction:{ parts:[{text:sys}] }, contents })
    });
    const data = await res.json();
    if(!res.ok){ addMsg('sys','⚠️ ' + (data.error?.message || 'API error')); return; }
    const reply = data.candidates?.[0]?.content?.parts?.[0]?.text || 'Hmm, I could not think of a reply.';
    addMsg('bot', reply);
    speak(reply);
  } catch(err){
    addMsg('sys','⚠️ Network/CORS error: ' + err.message);
  }
}

// ============ SEND ============
function sendMessage(){
  const inp = document.getElementById('text-input');
  const text = inp.value.trim();
  if(!text) return;
  addMsg('user', text);
  history.push({ role:'user', text });
  if(history.length > 60) history = history.slice(-60);
  store.set('history', history);
  inp.value = '';
  askGemini(text);
}

// ============ INIT ============
(function init(){
  if(settings.botName) document.getElementById('app-title').textContent = settings.botName;
  if(history.length) renderHistory();
  else addMsg('sys', '👋 Hi' + (settings.name?' '+settings.name:'') + '! I am ' + (settings.botName||'Jarvis') + '. Tap ⚙️ to add your free Gemini API key, then tap 🎤 and talk to me!');
  loadVoices();
})();
</script>
</body>
</html>
