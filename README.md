<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Cosmic Dash — Advanced UI (Using your image)</title>

<!-- Google font (fallback if online) -->
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;800&family=Playfair+Display:wght@700;900&display=swap" rel="stylesheet">

<!-- Phaser -->
<script src="https://cdn.jsdelivr.net/npm/phaser@3.55.2/dist/phaser.min.js"></script>

<style>
  :root{
    --bg1:#05060a; --card:#0e1220; --accent:#2bd3ff; --gold:#ffcf2d;
    font-family: "Montserrat", system-ui, -apple-system, "Segoe UI", Roboto, Arial;
  }
  html,body{ height:100%; margin:0; background: radial-gradient(ellipse at center, #081026 0%, #02030a 60%); color:#e6eef9; -webkit-font-smoothing:antialiased; }
  .app{ min-height:100vh; display:flex; flex-direction:column; align-items:center; padding:28px; box-sizing:border-box; position:relative; overflow:hidden; }

  /* Header / Title */
  .toprow{ display:flex; align-items:center; gap:12px; flex-direction:column; text-align:center; }
  .title{ font-family:'Playfair Display', serif; font-weight:900; font-size:68px; letter-spacing:4px; margin:4px 0; background: linear-gradient(90deg,#3be1ff,#c977ff,#ff9bb1); -webkit-background-clip:text; color:transparent; }
  .subtitle{ color:#9cd8ff; text-transform:uppercase; font-weight:700; letter-spacing:3px; font-size:13px; margin-top:-6px; opacity:0.95; }

  /* Card */
  .card{ width:860px; max-width:94%; background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); border-radius:14px; padding:22px; margin-top:18px; box-shadow: 0 18px 50px rgba(3,6,15,0.75); border:1px solid rgba(255,255,255,0.03); display:flex; gap:18px; align-items:center; transition:transform .18s ease; }
  .left { flex:1; min-width:240px; }
  .pilot{ font-size:12px; color:#9fb3c9; letter-spacing:1px; }
  .player{ font-size:32px; font-weight:900; margin:6px 0; }
  .edit{ color:#3dd2ff; font-weight:700; cursor:pointer; font-size:13px; opacity:0.95; }

  .stats{ display:flex; gap:12px; margin-top:12px; }
  .stat{ flex:1; padding:12px; background: linear-gradient(180deg, rgba(255,255,255,0.015), rgba(255,255,255,0.01)); border-radius:10px; border:1px solid rgba(255,255,255,0.02); text-align:center; }
  .stat .num{ font-weight:900; font-size:20px; }
  .stat .label{ font-size:11px; color:#9fb3c9; margin-top:6px; letter-spacing:1px; }

  /* Right area: preview screenshot */
  .preview{ width:320px; height:160px; border-radius:10px; overflow:hidden; position:relative; box-shadow: inset 0 0 40px rgba(0,0,0,0.6); border:1px solid rgba(255,255,255,0.03); }
  .preview img{ width:100%; height:100%; object-fit:cover; display:block; transform:scale(1.02); filter: saturate(1.05) contrast(1.03); }

  /* Buttons */
  .controls{ width:760px; max-width:94%; display:flex; gap:12px; flex-direction:column; margin-top:18px; align-items:center; }
  .btn{ height:56px; width:100%; max-width:520px; border-radius:12px; display:inline-flex; align-items:center; justify-content:center; font-weight:900; font-size:16px; cursor:pointer; border:0; box-shadow:0 12px 40px rgba(3,6,15,0.6); transition:transform .08s ease, box-shadow .12s ease;}
  .btn:active{ transform:translateY(2px) }
  .btn.primary{ background: linear-gradient(90deg,#2dd6ff,#1d8bff); color:white; }
  .btn.ghost{ background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); color:#ffd86a; border:1px solid rgba(255,200,80,0.06); }

  .hint{ margin-top:10px; color:#9fb3c9; font-size:13px; }

  /* Game container / canvas */
  #gameShell{ width:100%; max-width:1100px; height:560px; margin-top:22px; border-radius:14px; overflow:hidden; display:none; position:relative; box-shadow:0 20px 80px rgba(3,6,15,0.85); border:1px solid rgba(255,255,255,0.04); background:linear-gradient(180deg,#020617, #000814);}
  #gameContainer { width:100%; height:100%; }

  /* HUD DOM overlay */
  .hudOverlay{ position:absolute; left:16px; top:14px; display:flex; gap:12px; z-index:50; pointer-events:none; }
  .hudBox{ background:rgba(2,6,12,0.6); padding:10px 14px; border-radius:10px; border:1px solid rgba(255,255,255,0.02); color:#cfe8ff; font-weight:900; font-size:14px; pointer-events:auto; }
  .hudBox.am{ color:var(--gold); }

  .topControls{ position:absolute; right:14px; top:14px; display:flex; gap:8px; z-index:50; }
  .ctrlBtn{ background:rgba(0,0,0,0.45); border-radius:10px; padding:8px; border:1px solid rgba(255,255,255,0.03); cursor:pointer; color:#e6eef9; font-weight:800; pointer-events:auto; }

  /* Fancy small animations */
  .glowPulse{ animation:glow 2.6s ease-in-out infinite; }
  @keyframes glow { 0%{ filter: drop-shadow(0 0 0 rgba(59,225,255,0.08)); } 50%{ filter: drop-shadow(0 0 18px rgba(59,225,255,0.12)); } 100%{ filter: drop-shadow(0 0 0 rgba(59,225,255,0.08)); } }

  /* Responsive */
  @media (max-width:920px){ .title{ font-size:40px } .card{ flex-direction:column; align-items:flex-start } .preview{ width:100%; height:220px } .controls{ margin-top:12px } }
</style>
</head>
<body>
<div class="app">

  <div class="toprow">
    <div class="title">COSMIC DASH</div>
    <div class="subtitle">ASTATINE ODYSSEY</div>
  </div>

  <div class="card" id="menuCard" role="region" aria-label="Main menu card">
    <div class="left">
      <div class="pilot">PILOT NAME <span class="edit" id="editPilot">Edit</span></div>
      <div class="player" id="playerName">Player</div>

      <div class="stats" style="margin-top:8px;">
        <div class="stat"><div class="num" id="menuAM">0</div><div class="label">AM COINS</div></div>
        <div class="stat"><div class="num" id="menuHigh">0</div><div class="label">HIGH SCORE</div></div>
        <div class="stat"><div class="num" id="menuGames">0</div><div class="label">GAMES</div></div>
      </div>
    </div>

    <div class="preview">
      <!-- This is your uploaded image. Save it with the exact filename in the same folder. -->
      <img id="menuPreview" src="A_2D_digital_image_displays_the_main_menu_and_game.png" alt="menu preview">
    </div>
  </div>

  <div class="controls" aria-hidden="false">
    <button id="startBtn" class="btn primary glowPulse">🚀 START MISSION</button>
    <button id="leaderBtn" class="btn ghost">🏆 LEADERBOARD</button>
    <button id="hangarBtn" class="btn ghost">📦 SHIP HANGAR</button>
    <div class="hint">Use <strong>WASD</strong> or <strong>Arrow keys</strong>. Press <strong>ESC</strong> to pause.</div>
  </div>

  <!-- Game shell (hidden until Launch) -->
  <div id="gameShell" aria-hidden="true">
    <div id="gameContainer"></div>

    <!-- HUD DOM overlay -->
    <div class="hudOverlay" id="hudOverlay">
      <div class="hudBox" id="scoreHUD">SCORE: 0</div>
      <div class="hudBox am" id="amHUD">AM: 0</div>
    </div>

    <div class="topControls">
      <div class="ctrlBtn" id="muteBtn" title="Mute / Unmute">🔊</div>
      <div class="ctrlBtn" id="pauseBtn" title="Pause / Resume">⏸</div>
    </div>
  </div>

  <div style="height:16px"></div>
  <div style="display:flex; gap:12px; align-items:center;">
    <button id="resetBtn" style="padding:8px 12px;border-radius:10px;background:#222;color:#fff;border:0;cursor:pointer">Reset Data</button>
    <div style="color:#9fb3c9;font-size:13px">Your image file must be in this folder with name: <code>A_2D_digital_image_displays_the_main_menu_and_game.png</code></div>
  </div>

</div>

<script>
/* ---------------- persistent keys ---------------- */
const KEY_AM = 'cosmic_total_am';
const KEY_HIGH = 'cosmic_high_score';
const KEY_GAMES = 'cosmic_games_played';

/* load menu values */
function loadMenu(){
  const total = parseInt(localStorage.getItem(KEY_AM) || '0',10);
  const high = parseInt(localStorage.getItem(KEY_HIGH) || '0',10);
  const games = parseInt(localStorage.getItem(KEY_GAMES) || '0',10);
  document.getElementById('menuAM').textContent = total.toLocaleString();
  document.getElementById('menuHigh').textContent = high.toLocaleString();
  document.getElementById('menuGames').textContent = games.toLocaleString();
}
loadMenu();

/* UI handlers */
const startBtn = document.getElementById('startBtn');
const gameShell = document.getElementById('gameShell');
const gameContainer = document.getElementById('gameContainer');
const scoreHUD = document.getElementById('scoreHUD');
const amHUD = document.getElementById('amHUD');
const muteBtn = document.getElementById('muteBtn');
const pauseBtn = document.getElementById('pauseBtn');
const resetBtn = document.getElementById('resetBtn');

let phaserGame = null;
let gameRunning = false;
let isMuted = false;

startBtn.addEventListener('click', ()=> openLaunchModal());
resetBtn.addEventListener('click', ()=> {
  if(confirm('Reset saved AM/highscore/games?')) {
    localStorage.removeItem(KEY_AM); localStorage.removeItem(KEY_HIGH); localStorage.removeItem(KEY_GAMES);
    loadMenu(); alert('Data reset.');
  }
});
document.getElementById('leaderBtn').addEventListener('click', ()=> alert('Leaderboard placeholder — integrate your backend.'));
document.getElementById('hangarBtn').addEventListener('click', ()=> alert('Ship hangar placeholder.'));

function openLaunchModal(){
  // polished "ready" modal using CSS dialog pattern (simple)
  const btn = startBtn;
  btn.disabled = true;
  btn.textContent = 'Preparing...';
  setTimeout(()=> {
    btn.textContent = 'Launch Mission';
    btn.disabled = false;
    // show game shell and start game
    document.getElementById('gameShell').style.display = 'block';
    document.getElementById('gameShell').setAttribute('aria-hidden','false');
    // smooth scroll to game
    document.getElementById('gameShell').scrollIntoView({behavior:'smooth', block:'center'});
    startPhaser();
  }, 420);
}

/* ---------------- Phaser game building ---------------- */
function startPhaser(){
  if(gameRunning) return;
  gameRunning = true;

  // compute derived textures by cropping the user's image. The cropping positions are picked
  // relatively — if your screenshot is different, these still produce usable sprites.
  const USER_IMG_SRC = document.getElementById('menuPreview').src;

  const config = {
    type: Phaser.AUTO,
    parent: 'gameContainer',
    width: Math.min(1200, window.innerWidth * 0.95),
    height: 520,
    backgroundColor: 0x000018,
    physics: { default:'arcade', arcade: { debug:false, gravity:{y:0} } },
    scene: {
      preload: function(){
        // load full user image as background source
        this.load.image('userBg', USER_IMG_SRC);

        // generate small textures by drawing portions of the user image onto canvases
        // We'll create them in create() after the image is available
      },
      create: function(){
        const sw = this.scale.width, sh = this.scale.height;

        // use user image as background stretched and tinted
        const bg = this.add.image(sw/2, sh/2, 'userBg').setDisplaySize(sw, sh).setAlpha(0.92);
        bg.setTint(0x0f1a28);

        // dark overlay
        this.add.rectangle(sw/2, sh/2, sw, sh, 0x000814, 0.5);

        /* draw derived textures to canvas */
        const userImg = new Image();
        userImg.src = USER_IMG_SRC;
        userImg.onload = ()=> {
          // choose crops relative to natural size
          const W = userImg.naturalWidth, H = userImg.naturalHeight;

          // smart crop attempts (these values were tuned to common screenshot composition)
          const shipBox = { sx: Math.floor(W*0.06), sy: Math.floor(H*0.48), sw: Math.floor(W*0.12), sh: Math.floor(H*0.14) };
          const coinBox = { sx: Math.floor(W*0.6), sy: Math.floor(H*0.5), sw: Math.floor(W*0.10), sh: Math.floor(H*0.12) };
          const bhBox   = { sx: Math.floor(W*0.46), sy: Math.floor(H*0.28), sw: Math.floor(W*0.14), sh: Math.floor(H*0.14) };

          // helper to create texture and add to Phaser's Texture Manager
          const createTex = (key, box, outW, outH, tint) => {
            const c = document.createElement('canvas');
            c.width = outW; c.height = outH;
            const ctx = c.getContext('2d');
            ctx.drawImage(userImg, box.sx, box.sy, box.sw, box.sh, 0, 0, outW, outH);
            // optional stylize: add glow edge
            ctx.globalCompositeOperation = 'source-over';
            if(tint){
              ctx.fillStyle = tint; ctx.globalAlpha = 0.06;
              ctx.fillRect(0,0,outW,outH); ctx.globalAlpha = 1;
            }
            const dataUrl = c.toDataURL('image/png');
            this.textures.addImage(key, new Image());
            this.textures.get(key).source[0].image.src = dataUrl;
          };

          createTex('shipTex', shipBox, 64, 64, null);
          createTex('coinTex', coinBox, 40, 40, null);
          createTex('bhTex', bhBox, 64, 64, null);

          // now build game entities
          setupGameEntities.call(this);
        };
      },
      update: function(time, dt){
        if(!this.player) return;
        // handle player controls
        const speed = 300;
        this.player.body.setVelocity(0);
        if(this.keys.left.isDown || this.keys.left2.isDown) this.player.body.setVelocityX(-speed);
        if(this.keys.right.isDown || this.keys.right2.isDown) this.player.body.setVelocityX(speed);
        if(this.keys.up.isDown || this.keys.up2.isDown) this.player.body.setVelocityY(-speed);
        if(this.keys.down.isDown || this.keys.down2.isDown) this.player.body.setVelocityY(speed);

        // coin pull by blackholes
        const pullRadius = 160, pullStrength = 0.55;
        this.coins.children.each((coin)=>{
          if(!coin || !coin.body) return;
          // recycle coins when off bottom
          if(coin.y > this.scale.height + 40){
            coin.y = -20; coin.x = Phaser.Math.Between(40, this.scale.width-40);
            coin.body.setVelocityY(Phaser.Math.Between(40,120));
            return;
          }
          this.blackholes.children.each((bh)=>{
            if(!bh) return;
            const dx = bh.x - coin.x, dy = bh.y - coin.y;
            const dist = Math.sqrt(dx*dx + dy*dy);
            if(dist < pullRadius){
              const nx = dx/(dist||1), ny = dy/(dist||1);
              const factor = (1 - dist/pullRadius) * pullStrength;
              coin.body.velocity.x += nx * 80 * factor;
              coin.body.velocity.y += ny * 80 * factor;
            }
          });
        }, this);

        // gently drift blackholes
        this.blackholes.children.each((bh)=>{
          if(!bh) return;
          bh.y += 0.18;
          if(bh.y > this.scale.height + 80){
            bh.y = Phaser.Math.Between(-80, -20);
            bh.x = Phaser.Math.Between(80, this.scale.width-80);
          }
        }, this);

        // update HUD DOM
        scoreHUD.textContent = 'SCORE: ' + (this.score || 0);
        amHUD.textContent = 'AM: ' + (this.amThisRun || 0);
      }
    }
  };

  // helper to setup game entities (scope: Phaser scene)
  function setupGameEntities(){
    // 'this' is the scene
    const scene = this;
    const w = scene.scale.width, h = scene.scale.height;

    // player
    scene.player = scene.physics.add.image(120, h*0.6, 'shipTex').setScale(1.0);
    scene.player.setCollideWorldBounds(true);

    // groups
    scene.coins = scene.physics.add.group();
    scene.blackholes = scene.physics.add.group();

    // spawn some coins
    for(let i=0;i<8;i++) spawnCoin(scene, true);

    // spawn blackholes
    for(let i=0;i<3;i++){
      const x = Phaser.Math.Between(240, w-120);
      const y = Phaser.Math.Between(80, h-240);
      const bh = scene.physics.add.image(x,y,'bhTex');
      bh.body.setImmovable(true);
      bh.setScale(1.0);
      scene.blackholes.add(bh);
    }

    // scoring
    scene.score = 0;
    scene.amThisRun = 0;

    // collisions
    scene.physics.add.overlap(scene.player, scene.coins, (p,c) => {
      if(!c.collected){
        c.collected = true; c.destroy();
        scene.score += 100; scene.amThisRun += 1;
        // DOM HUD updated in update()
      }
    });

    scene.physics.add.collider(scene.player, scene.blackholes, ()=> {
      // player hit blackhole -> end run
      scene.scene.pause();
      setTimeout(()=> {
        alert('You hit a black hole! Returning to menu.');
        endRun(scene);
      }, 120);
    });

    // input
    scene.keys = scene.input.keyboard.addKeys({ up:'W', left:'A', down:'S', right:'D', up2:'UP', left2:'LEFT', down2:'DOWN', right2:'RIGHT' });

    // spawn timer
    scene.spawnTimer = scene.time.addEvent({ delay:1400, callback: ()=> spawnCoin(scene, false), loop:true });

    // ESC toggles pause
    scene.input.keyboard.on('keydown-ESC', ()=>{
      if(scene.scene.isPaused()) scene.scene.resume(); else scene.scene.pause();
    });

    // mute/pause DOM buttons
    muteBtn.onclick = ()=> {
      isMuted = !isMuted;
      if(scene.sound) scene.sound.mute = isMuted;
      muteBtn.textContent = isMuted ? '🔈' : '🔊';
    };
    pauseBtn.onclick = ()=> {
      if(scene.scene.isPaused()){ scene.scene.resume(); pauseBtn.textContent='⏸'; }
      else { scene.scene.pause(); pauseBtn.textContent='▶'; }
    };

    // ensure DOM HUD visible
    document.getElementById('hudOverlay').style.display = 'flex';
  }

  function spawnCoin(scene, initial){
    const w = scene.scale.width, h = scene.scale.height;
    const x = Phaser.Math.Between(80, w-80);
    const y = initial ? Phaser.Math.Between(40, h-160) : -20;
    const coin = scene.physics.add.image(x,y,'coinTex');
    coin.setCircle(Math.max(8, coin.width/4));
    coin.body.setVelocityY(Phaser.Math.Between(40,120));
    coin.collected = false;
    scene.coins.add(coin);
  }

  function endRun(scene){
    // save to localStorage
    const prevTotal = parseInt(localStorage.getItem(KEY_AM) || '0',10);
    localStorage.setItem(KEY_AM, String(prevTotal + (scene.amThisRun || 0)));
    const prevHigh = parseInt(localStorage.getItem(KEY_HIGH) || '0',10);
    if((scene.score || 0) > prevHigh) localStorage.setItem(KEY_HIGH, String(scene.score || 0));
    const prevGames = parseInt(localStorage.getItem(KEY_GAMES) || '0',10);
    localStorage.setItem(KEY_GAMES, String(prevGames + 1));

    // clean up game
    try{ scene.game.destroy(true); }catch(e){}
    gameRunning = false;
    // hide game shell, update menu
    setTimeout(()=> {
      document.getElementById('gameShell').style.display = 'none';
      loadMenu();
      // remove HUD DOM content (score/am)
      scoreHUD.textContent = 'SCORE: 0'; amHUD.textContent = 'AM: 0';
      // scroll to top to show menu
      window.scrollTo({top:0, behavior:'smooth'});
    }, 120);
  }

  // create Phaser game instance
  phaserGame = new Phaser.Game(config);
}

/* load menu initially */
loadMenu();

</script>
</body>
</html>
