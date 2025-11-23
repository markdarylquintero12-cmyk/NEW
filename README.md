<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>DALTON — Student Support</title>
<style>
:root{ --bg:#f5f7fb; --card:#fff; --primary:#2563eb; --muted:#6b7280; --radius:12px;}
*{box-sizing:border-box}
body{ margin:0; font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, Arial; background:linear-gradient(180deg,var(--bg),#eef2ff 60%); color:#0f172a;}
.wrap{ max-width:980px; margin:28px auto; padding:20px; }
.card{ background:var(--card); border-radius:var(--radius); padding:16px; box-shadow:0 6px 18px rgba(2,6,23,0.06); margin-bottom:16px;}
.page{ display:none; } .page.active{ display:block; }
h1{ color:var(--primary); margin:0 0 8px 0; }
label{ display:block; font-weight:600; margin:8px 0 6px; }
input[type="text"], textarea, select{ width:100%; padding:10px; border-radius:8px; border:1px solid #e6eef8; background:#fbfdff; }
.role-row{ display:flex; gap:8px; }
.btn{ background:var(--primary); color:#fff; padding:10px 12px; border-radius:8px; border:none; cursor:pointer; font-weight:700;}
.btn.ghost{ background:transparent; color:var(--muted); border:1px solid rgba(2,6,23,0.06);}
.emoji-grid{ display:flex; flex-wrap:wrap; gap:8px; }
.emoji{ font-size:26px; padding:6px; cursor:pointer; border-radius:8px; border:1px solid transparent; }
.selected{ box-shadow:0 6px 18px rgba(37,99,235,0.08); border:1px solid rgba(37,99,235,0.12); }
.avatar{ width:44px; height:44px; border-radius:10px; display:flex; align-items:center; justify-content:center; font-size:20px; background:#fff;}
.post{ padding:12px; border-radius:10px; background:linear-gradient(180deg,#fff,#fbfdff); border:1px solid #eef2ff; margin-bottom:12px;}
.comment{ margin-top:10px; padding:10px; border-radius:8px; background:#f8fafc; border:1px solid rgba(2,6,23,0.03); }
.comment.teacher-comment{ background:#fff8f6; border:1px solid rgba(239,68,68,0.06); }
.comment .small{ font-size:12px; color:var(--muted); }
footer{ text-align:center; color:var(--muted); margin-top:12px; font-size:13px;}
.grid{ display:grid; grid-template-columns: 1fr 340px; gap:16px; }
.controls{ display:flex; gap:8px; align-items:center; justify-content:flex-end; }
@media(max-width:880px){ .grid{ display:block; } }
</style>
</head>
<body>
<div class="wrap">

<!-- LOGIN PAGE -->
<div id="loginPage" class="page active">
  <div class="card">
    <h1>DALTON — Student Support</h1>
    <div class="small">Share your feelings, receive AI motivation, and teachers can provide counseling.<br>Creator: <b>MD_QUIN</b></div>
  </div>

  <div class="card">
    <label>Username</label>
    <input id="usernameInput" type="text" placeholder="your.username (unique)">

    <label>Choose Role</label>
    <div class="role-row">
      <button id="roleStudent" class="btn">Student</button>
      <button id="roleTeacher" class="btn ghost">Teacher</button>
    </div>

    <label>Choose Avatar / Emoji (first-time signup only)</label>
    <div id="avatarGrid" class="emoji-grid"></div>

    <div style="height:12px"></div>
    <button id="loginBtn" class="btn">Login / Create</button>
    <div style="height:8px"></div>
    <div class="small">Note: usernames are permanent. Once created, you cannot use another.</div>
  </div>
</div>

<!-- FEED PAGE -->
<div id="feedPage" class="page">
  <div class="card" style="display:flex; justify-content:space-between; align-items:center;">
    <div style="display:flex; gap:12px; align-items:center;">
      <div id="hdrAvatar" class="avatar">🙂</div>
      <div>
        <div id="hdrName" style="font-weight:800;">User</div>
        <div class="small" id="hdrRole">Role</div>
      </div>
    </div>
    <div style="text-align:right;">
      <div class="small" id="nowTime"></div>
      <div style="height:8px"></div>
      <button id="logoutBtn" class="btn ghost">Logout</button>
    </div>
  </div>

  <div class="grid">
    <div>
      <div class="card" style="display:flex; justify-content:space-between; align-items:center;">
        <strong>Feed</strong>
        <div class="controls">
          <select id="filterSelect" class="small">
            <option value="all">All</option>
            <option value="students">Students</option>
            <option value="mine">Mine</option>
          </select>
          <button id="openCompose" class="btn">Compose</button>
        </div>
      </div>
      <div id="postsContainer"></div>
    </div>

    <div>
      <div class="card">
        <strong>Quick Compose</strong>
        <div class="small">Write a short message and choose emotion</div>
        <div style="height:8px"></div>
        <textarea id="quickText" placeholder="I feel..." rows="4"></textarea>
        <div style="height:8px"></div>
        <div id="quickEmotions" class="emoji-grid"></div>
        <div style="height:8px"></div>
        <button id="quickPost" class="btn">Post</button>
      </div>
      <div class="card">
        <strong>About</strong>
        <div class="small">All posts are stored in Firestore. Creator: <b>MD_QUIN</b>.</div>
      </div>
    </div>
  </div>
</div>

<!-- COMPOSE PAGE -->
<div id="composePage" class="page">
  <div class="card" style="display:flex; justify-content:space-between; align-items:center;">
    <div>
      <strong>Compose Complaint</strong>
      <div class="small">Select an emotion and write your message</div>
    </div>
    <div>
      <button id="composeBack" class="btn ghost">Back</button>
    </div>
  </div>

  <div class="card">
    <label>Emotion</label>
    <div id="composeEmotions" class="emoji-grid"></div>
    <label>Your message</label>
    <textarea id="composeText" rows="6" placeholder="Write what's on your mind..."></textarea>
    <div style="height:10px"></div>
    <div style="display:flex; gap:8px; justify-content:flex-end;">
      <button id="composeClear" class="btn ghost">Clear</button>
      <button id="composePost" class="btn">Post Complaint</button>
    </div>
  </div>
</div>

<footer>DALTON — built with ❤️ by MD_QUIN</footer>
</div>

<!-- Firebase SDK (v9 modular) -->
<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/9.22.2/firebase-app.js";
import { getFirestore, doc, setDoc, getDoc, collection, addDoc, onSnapshot, query, orderBy, serverTimestamp, updateDoc } from "https://www.gstatic.com/firebasejs/9.22.2/firebase-firestore.js";

// ===== Replace this with your Firebase config =====
const firebaseConfig = {
  apiKey: "PASTE_YOUR_API_KEY",
  authDomain: "PASTE_YOUR_AUTHDOMAIN",
  projectId: "PASTE_YOUR_PROJECT_ID",
  storageBucket: "PASTE_YOUR_STORAGE_BUCKET",
  messagingSenderId: "PASTE_MSG_SENDER_ID",
  appId: "PASTE_APP_ID"
};
const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

// ----- UI & state -----
const AVATARS = ['😀','😊','😎','🧑‍🎓','🧑‍🏫','😅','😔','😢','🤍','🤝','🌟','🔥','🦋','🌈'];
const EMOTIONS = ['😔','😡','😢','😞','🤯','🙂','😌'];

const loginPage = document.getElementById('loginPage');
const feedPage = document.getElementById('feedPage');
const composePage = document.getElementById('composePage');

const avatarGrid = document.getElementById('avatarGrid');
const composeEmotions = document.getElementById('composeEmotions');
const quickEmotions = document.getElementById('quickEmotions');

const usernameInput = document.getElementById('usernameInput');
const roleStudent = document.getElementById('roleStudent');
const roleTeacher = document.getElementById('roleTeacher');
const loginBtn = document.getElementById('loginBtn');

const hdrAvatar = document.getElementById('hdrAvatar');
const hdrName = document.getElementById('hdrName');
const hdrRole = document.getElementById('hdrRole');
const nowTime = document.getElementById('nowTime');

const postsContainer = document.getElementById('postsContainer');
const filterSelect = document.getElementById('filterSelect');
const openCompose = document.getElementById('openCompose');

const quickText = document.getElementById('quickText');
const quickPost = document.getElementById('quickPost');

const composeText = document.getElementById('composeText');
const composePost = document.getElementById('composePost');
const composeBack = document.getElementById('composeBack');
const composeClear = document.getElementById('composeClear');

let selectedRole='', selectedAvatar='', selectedComposeEmotion='', selectedQuickEmotion='';
let SESSION=null;

// Render avatars
AVATARS.forEach(a=>{
  const btn = document.createElement('button');
  btn.type='button'; btn.className='emoji'; btn.innerText=a;
  btn.onclick = ()=>{ document.querySelectorAll('#avatarGrid .emoji').forEach(x=>x.classList.remove('selected')); btn.classList.add('selected'); selectedAvatar=a; };
  avatarGrid.appendChild(btn);
});

// Render emotion pickers
EMOTIONS.forEach(e=>{
  const b1=document.createElement('button'); b1.type='button'; b1.className='emoji'; b1.innerText=e;
  b1.onclick=()=>{ document.querySelectorAll('#composeEmotions .emoji').forEach(x=>x.classList.remove('selected')); b1.classList.add('selected'); selectedComposeEmotion=e; };
  composeEmotions.appendChild(b1);
  const b2=document.createElement('button'); b2.type='button'; b2.className='emoji'; b2.innerText=e;
  b2.onclick=()=>{ document.querySelectorAll('#quickEmotions .emoji').forEach(x=>x.classList.remove('selected')); b2.classList.add('selected'); selectedQuickEmotion=e; };
  quickEmotions.appendChild(b2);
});

// Role buttons
roleStudent.onclick = ()=>{ selectedRole='Student'; roleStudent.classList.add('btn'); roleTeacher.classList.remove('btn'); roleTeacher.classList.add('btn','ghost'); };
roleTeacher.onclick = ()=>{ selectedRole='Teacher'; roleTeacher.classList.add('btn'); roleStudent.classList.remove('btn'); roleStudent.classList.add('btn','ghost'); };

// Show page
function showPage(id){ loginPage.classList.remove('active'); feedPage.classList.remove('active'); composePage.classList.remove('active'); if(id==='login')loginPage.classList.add('active'); if(id==='feed')feedPage.classList.add('active'); if(id==='compose')composePage.classList.add('active'); }

// Escape helper
function escapeHtml(s){ if(s==null)return'';return String(s).replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;'); }

// ---------- Login / Create Profile ----------
loginBtn.onclick = async () => {
  const name = usernameInput.value.trim();
  if (!name) { alert('Enter username'); return; }
  if (!selectedRole) { alert('Choose role'); return; }

  try {
    const userRef = doc(db, 'users', name);
    const userSnap = await getDoc(userRef);

    if (userSnap.exists()) {
      // User exists → log in
      const data = userSnap.data();
      if (data.role !== selectedRole) {
        alert('This username exists with a different role.');
        return;
      }
      // Use the stored avatar
      SESSION = {
        username: data.username,
        role: data.role,
        avatar: data.avatar
      };
      localStorage.setItem('dalton_session', JSON.stringify(SESSION));
      afterLogin();
    } else {
      // Create new user (first-time signup)
      if (!selectedAvatar) { alert('Choose an avatar for first-time signup'); return; }
      await setDoc(userRef, {
        username: name,
        role: selectedRole,
        avatar: selectedAvatar,
        createdAt: serverTimestamp()
      });
      SESSION = { username: name, role: selectedRole, avatar: selectedAvatar };
      localStorage.setItem('dalton_session', JSON.stringify(SESSION));
      afterLogin();
    }
  } catch (e) { console.error(e); alert('Error logging in'); }
}

// ---------- After Login ----------
function afterLogin(){
  hdrAvatar.innerText=SESSION.avatar; hdrName.innerText=SESSION.username; hdrRole.innerText=SESSION.role;
  showPage('feed'); listenPostsRealtime();
}

// ---------- Logout ----------
document.getElementById('logoutBtn').onclick=()=>{ SESSION=null; localStorage.removeItem('dalton_session'); usernameInput.value=''; selectedRole=''; selectedAvatar=''; selectedComposeEmotion=''; selectedQuickEmotion=''; document.querySelectorAll('.selected').forEach(x=>x.classList.remove('selected')); showPage('login'); if(unsubscribePosts) unsubscribePosts(); };

// ---------- Load session ----------
(function(){ const raw=localStorage.getItem('dalton_session'); if(raw){ try{ const s=JSON.parse(raw); if(s&&s.username){ SESSION=s; hdrAvatar.innerText=SESSION.avatar; hdrName.innerText=SESSION.username; hdrRole.innerText=SESSION.role; showPage('feed'); listenPostsRealtime(); return; } }catch{} } showPage('login'); })();
