<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Mini editor de vídeo</title>
<style>
  :root{--bg:#0d0d0f;--panel:#18181b;--line:#2c2c31;--text:#f4f4f5;--muted:#9a9aa2;--accent:#ffbe1a;color-scheme:dark}
  *{box-sizing:border-box;margin:0;-webkit-tap-highlight-color:transparent}
  html,body{height:100%;overflow:hidden;overscroll-behavior:none;background:var(--bg)}
  body{color:var(--text);font:15px/1.35 system-ui,-apple-system,sans-serif}
  main{display:flex;flex-direction:column;height:100vh;height:100dvh;max-width:520px;margin:auto;padding-top:env(safe-area-inset-top)}
  .stage{flex:0 0 50%;min-height:0;display:flex;flex-direction:column;background:#000}
  .screen{flex:1;min-height:0;position:relative;display:flex;align-items:center;justify-content:center;overflow:hidden}
  canvas{max-width:100%;max-height:100%}
  #empty{position:absolute;color:var(--muted);text-align:center;padding:16px}
  .seek{display:flex;gap:8px;align-items:center;padding:0 10px;background:var(--bg);font-size:12px;color:var(--muted);font-variant-numeric:tabular-nums}
  .seek button{flex:none;width:44px;height:44px;border:0;border-radius:50%;background:var(--panel);color:var(--text);font-size:15px}
  .seek #play{background:var(--accent);color:#111}
  button:disabled{opacity:.35}
  button:focus-visible,.file:focus-within,.tabs label:focus-within{outline:2px solid var(--accent)}
  nav{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;padding:8px 10px;border-bottom:1px solid var(--line)}
  nav button{min-height:48px;border:0;border-radius:12px;background:none;color:var(--muted);font:600 14px system-ui,sans-serif}
  nav button[aria-selected=true]{background:var(--panel);color:var(--accent);box-shadow:inset 0 -3px var(--accent)}
  .panel{flex:1;min-height:0;overflow-y:auto;padding:8px 16px}
  .btn{width:100%;min-height:48px;border:1px solid var(--line);border-radius:12px;background:var(--panel);color:var(--text);font:600 15px system-ui,sans-serif;padding:8px;cursor:pointer}
  .btn.primary{min-height:54px;background:var(--accent);border-color:var(--accent);color:#111;font-size:17px;font-weight:700}
  .row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
  .file{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;min-height:110px;min-width:0;text-align:center}
  .file b{font-size:30px}
  .file small{max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;color:var(--muted);font-weight:400}
  .file input{position:absolute;opacity:0;width:1px;height:1px}
  .ctl{display:block;padding:4px 0}
  .ctl span{display:flex;justify-content:space-between}
  output{color:var(--accent);font-variant-numeric:tabular-nums}
  input[type=range]{width:100%;height:36px;accent-color:var(--accent);touch-action:pan-y}
  .seek input{flex:1;min-width:0}
  #status{min-height:20px;padding:2px 10px;text-align:center;font-size:13px;color:var(--muted)}
  footer{padding:8px 12px calc(10px + env(safe-area-inset-bottom));border-top:1px solid var(--line);background:var(--panel)}
  #done{margin-bottom:8px}
  #video{position:fixed;width:1px;height:1px;opacity:0;pointer-events:none;left:0;bottom:0}
  #overlay{position:fixed;inset:0;z-index:10;background:rgba(10,11,13,.95);display:flex;flex-direction:column;justify-content:center;gap:14px;padding:32px;text-align:center}
  progress{width:100%;height:18px;accent-color:var(--accent)}
  [hidden]{display:none!important}
</style>
</head>
<body>
<main>
  <div class="stage">
    <div class="screen">
      <canvas id="canvas" width="16" height="9"></canvas>
      <div id="empty">Toque em 📁 Arquivos para escolher um vídeo</div>
    </div>
    <div class="seek">
      <button id="play" disabled aria-label="Play">▶</button>
      <button id="pause" disabled aria-label="Pause">❚❚</button>
      <span id="now">0:00</span>
      <input type="range" id="seek" min="0" max="1" step="0.01" value="0" disabled aria-label="Posição do vídeo">
      <span id="total">0:00</span>
    </div>
  </div>

  <nav role="tablist">
    <button role="tab" data-tab="tabFiles" aria-selected="true">📁 Arquivos</button>
    <button role="tab" data-tab="tabImage" aria-selected="false">🎨 Imagem</button>
    <button role="tab" data-tab="tabAudio" aria-selected="false">🎵 Áudio</button>
  </nav>

  <section class="panel" id="tabFiles">
    <div class="row">
      <label class="btn file"><b>🎬</b>Vídeo<small id="videoName">Toque para escolher</small>
        <input type="file" id="videoFile" accept="video/*"></label>
      <label class="btn file"><b>🎵</b>Música<small id="musicName">Toque para escolher</small>
        <input type="file" id="musicFile" accept="audio/*"></label>
    </div>
  </section>

  <section class="panel" id="tabImage" hidden>
    <label class="ctl"><span>Brilho <output>0</output></span><input type="range" class="filter" id="bright" min="-100" max="100" value="0"></label>
    <label class="ctl"><span>Contraste <output>100</output></span><input type="range" class="filter" id="contrast" min="0" max="200" value="100"></label>
    <label class="ctl"><span>Nitidez <output>0</output></span><input type="range" class="filter" id="sharp" min="0" max="100" value="0"></label>
    <button class="btn" id="reset">↺ Resetar Filtros</button>
  </section>

  <section class="panel" id="tabAudio" hidden>
    <label class="ctl"><span>Som do vídeo <output>100</output></span><input type="range" id="volVideo" min="0" max="150" value="100"></label>
    <label class="ctl"><span>Música de fundo <output>50</output></span><input type="range" id="volMusic" min="0" max="150" value="50"></label>
  </section>

  <p id="status" role="status"></p>
  <footer>
    <div class="row" id="done" hidden>
      <button class="btn" id="share">Compartilhar</button>
      <button class="btn" id="download">Baixar MP4</button>
    </div>
    <button class="btn primary" id="export" disabled>⬆ Exportar e Compartilhar</button>
  </footer>
</main>

<div id="overlay" hidden role="dialog" aria-label="Exportando vídeo">
  <strong id="stage">Preparando…</strong>
  <progress id="bar" max="100" value="0"></progress>
  <span id="pct">0%</span>
  <small>Mantenha a tela ligada e esta aba aberta.</small>
  <button class="btn" id="cancel">Cancelar</button>
</div>

<video id="video" playsinline webkit-playsinline preload="auto"></video>

<script src="https://cdn.jsdelivr.net/npm/mp4-muxer@5.2.2/build/mp4-muxer.min.js"></script>
<script>
const $ = id => document.getElementById(id);
const video = $('video'), canvas = $('canvas');
const say = msg => $('status').textContent = msg;

/* ---------- WebGL ---------- */
const gl = canvas.getContext('webgl', { preserveDrawingBuffer: true });
let uni = {};
let exporting = false, cancelled = false;
let videoBlob, musicBlob, result;

const VERT = `
attribute vec2 aPos;
varying vec2 vUv;
void main(){ vUv = aPos * .5 + .5; gl_Position = vec4(aPos, 0., 1.); }`;

// Nitidez: kernel 3x3  [ 0 -s  0 | -s 1+4s -s | 0 -s  0 ]
const FRAG = `
precision mediump float;
varying vec2 vUv;
uniform sampler2D uTex;
uniform vec2 uTexel;
uniform float uBright, uContrast, uSharp;
vec3 px(float x, float y){ return texture2D(uTex, vUv + vec2(x, y) * uTexel).rgb; }
void main(){
  vec3 c = px(0.,0.) * (1. + 4. * uSharp)
         - (px(-1.,0.) + px(1.,0.) + px(0.,-1.) + px(0.,1.)) * uSharp;
  c = (c - .5) * uContrast + .5 + uBright;
  gl_FragColor = vec4(clamp(c, 0., 1.), 1.);
}`;

function initGL() {
  const prog = gl.createProgram();
  [[gl.VERTEX_SHADER, VERT], [gl.FRAGMENT_SHADER, FRAG]].forEach(([type, src]) => {
    const s = gl.createShader(type);
    gl.shaderSource(s, src);
    gl.compileShader(s);
    if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(s));
    gl.attachShader(prog, s);
  });
  gl.linkProgram(prog);
  gl.useProgram(prog);

  gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer());
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1,-1, 1,-1, -1,1, 1,1]), gl.STATIC_DRAW);
  const aPos = gl.getAttribLocation(prog, 'aPos');
  gl.enableVertexAttribArray(aPos);
  gl.vertexAttribPointer(aPos, 2, gl.FLOAT, false, 0, 0);

  gl.bindTexture(gl.TEXTURE_2D, gl.createTexture());
  gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true);
  // CLAMP_TO_EDGE permite vídeos de qualquer tamanho
  [[gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE], [gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE],
   [gl.TEXTURE_MIN_FILTER, gl.LINEAR], [gl.TEXTURE_MAG_FILTER, gl.LINEAR]]
    .forEach(([k, v]) => gl.texParameteri(gl.TEXTURE_2D, k, v));

  ['uTexel','uBright','uContrast','uSharp'].forEach(n => uni[n] = gl.getUniformLocation(prog, n));
}

function draw() {
  if (!gl || video.readyState < 2) return;
  gl.viewport(0, 0, canvas.width, canvas.height);
  gl.uniform2f(uni.uTexel, 1 / canvas.width, 1 / canvas.height);
  gl.uniform1f(uni.uBright, $('bright').value / 200);
  gl.uniform1f(uni.uContrast, $('contrast').value / 100);
  gl.uniform1f(uni.uSharp, $('sharp').value / 100);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, video);
  gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
}

if (gl) {
  initGL();
  canvas.addEventListener('webglcontextlost', e => e.preventDefault());
  canvas.addEventListener('webglcontextrestored', () => { initGL(); draw(); });
} else say('Este navegador não tem suporte a WebGL.');

/* ---------- Web Audio ---------- */
let audioCtx, gainVideo, gainMusic, master;

function setupAudio() {
  const AC = window.AudioContext || window.webkitAudioContext;
  if (audioCtx || !AC) return;
  audioCtx = new AC();
  master = audioCtx.createGain();
  master.connect(audioCtx.destination);
  gainVideo = audioCtx.createGain();
  gainMusic = audioCtx.createGain();
  audioCtx.createMediaElementSource(video).connect(gainVideo).connect(master);
  gainMusic.connect(master);
  updateVolumes();
}

async function initAudio() {
  setupAudio();
  if (audioCtx && audioCtx.state !== 'running') await audioCtx.resume();
}

function updateVolumes() {
  [['volVideo', gainVideo], ['volMusic', gainMusic]].forEach(([id, node]) => {
    $(id).previousElementSibling.querySelector('output').textContent = $(id).value;
    if (node) node.gain.value = $(id).value / 100;
  });
}
$('volVideo').oninput = $('volMusic').oninput = updateVolumes;

/* ---------- Música (Web Audio) sincronizada com o vídeo ---------- */
let musicBuffer, musicNode, startedAt = 0, startOffset = 0, musicLoad = 0;

function stopMusic() {
  if (!musicNode) return;
  musicNode.stop();
  musicNode.disconnect();
  musicNode = null;
}

// um AudioBufferSourceNode só toca uma vez: cria outro a cada início
function startMusic() {
  stopMusic();
  if (!musicBuffer || video.paused || video.seeking || video.ended) return;
  musicNode = audioCtx.createBufferSource();
  musicNode.buffer = musicBuffer;
  musicNode.loop = true;
  musicNode.connect(gainMusic);
  startOffset = video.currentTime % musicBuffer.duration;
  startedAt = audioCtx.currentTime;
  musicNode.start(0, startOffset);
}

function syncMusic() {
  if (!musicNode) return;
  const len = musicBuffer.duration;
  const position = (startOffset + audioCtx.currentTime - startedAt) % len;
  let diff = Math.abs(position - video.currentTime % len);
  diff = Math.min(diff, len - diff);
  if (diff > 0.25) startMusic();
}

async function play() {
  try {
    await initAudio();
    if (video.ended) video.currentTime = 0;
    await video.play(); // a música começa no evento 'playing'
  } catch (e) { say('Não foi possível tocar. Toque em Play novamente.'); }
}

function pause() { video.pause(); stopMusic(); }

function loop() {
  if (video.paused || video.ended) return;
  draw();
  updateTime();
  syncMusic();
  requestAnimationFrame(loop);
}

video.addEventListener('playing', () => {
  startMusic();
  requestAnimationFrame(loop);
});
['pause','waiting','seeking','ended'].forEach(ev => video.addEventListener(ev, stopMusic));
video.addEventListener('seeked', () => { if (exporting) return; startMusic(); draw(); updateTime(); });
document.addEventListener('visibilitychange', () => { if (document.hidden) pause(); });

/* ---------- Arquivos ---------- */
function loadFile(el, file) {
  if (el.src) URL.revokeObjectURL(el.src);
  el.src = URL.createObjectURL(file);
  el.load();
}

$('videoFile').onchange = e => {
  const file = e.target.files[0];
  if (!file) return;
  pause(); initAudio(); say('');
  $('videoName').textContent = file.name;
  videoBlob = file; result = null; $('done').hidden = true;
  ['play','pause','seek','export'].forEach(id => $(id).disabled = true);
  loadFile(video, file);
};

$('musicFile').onchange = async e => {
  const file = e.target.files[0];
  if (!file) return;
  pause(); setupAudio();
  const id = ++musicLoad; // ignora leituras antigas se o usuário trocar de música
  musicBuffer = musicBlob = null; result = null; $('done').hidden = true;
  $('musicName').textContent = file.name;
  say('Carregando música…');
  try {
    const data = await file.arrayBuffer();
    const buffer = await audioCtx.decodeAudioData(data);
    if (id !== musicLoad) return;
    musicBuffer = buffer; musicBlob = file;
    say(`Música carregada: duração ${fmt(buffer.duration)}.`);
    startMusic();
  } catch (err) {
    if (id !== musicLoad) return;
    console.error(err);
    $('musicName').textContent = 'Toque para escolher';
    say(`Não foi possível decodificar a música (${err?.name || 'erro'}).`);
  }
};

video.addEventListener('loadedmetadata', () => {
  // limita a 1280 px para manter a prévia fluida no celular
  const k = Math.min(1, 1280 / Math.max(video.videoWidth, video.videoHeight));
  canvas.width = Math.round(video.videoWidth * k);
  canvas.height = Math.round(video.videoHeight * k);
  $('seek').max = video.duration;
  $('total').textContent = fmt(video.duration);
  ['play','pause','seek','export'].forEach(id => $(id).disabled = false);
  $('empty').hidden = true;
});
video.addEventListener('loadeddata', () => { video.currentTime = 0.001; draw(); }); // 1º quadro
video.addEventListener('error', () => say('Formato de vídeo não suportado. Tente um MP4 (H.264).'));

/* ---------- Interface ---------- */
const fmt = s => `${Math.floor(s / 60)}:${String(Math.floor(s % 60)).padStart(2, '0')}`;
function updateTime() {
  $('seek').value = video.currentTime;
  $('now').textContent = fmt(video.currentTime);
}

function updateFilters() {
  document.querySelectorAll('.filter').forEach(i =>
    i.previousElementSibling.querySelector('output').textContent = i.value);
  draw();
}
document.querySelectorAll('.filter').forEach(i => i.oninput = updateFilters);
$('reset').onclick = () => {
  document.querySelectorAll('.filter').forEach(i => i.value = i.defaultValue);
  updateFilters();
};

$('seek').oninput = e => video.currentTime = +e.target.value;
$('play').onclick = play;
$('pause').onclick = pause;

/* ---------- Abas ---------- */
const tabs = document.querySelectorAll('[role=tab]');
tabs.forEach(tab => tab.onclick = () => tabs.forEach(t => {
  t.setAttribute('aria-selected', t === tab);
  $(t.dataset.tab).hidden = t !== tab;
}));

/* ---------- Exportação MP4 ---------- */
const FPS = 30, RATE = 48000;

function progress(value, label) {
  $('bar').value = value;
  $('pct').textContent = Math.floor(value) + '%';
  if (label) $('stage').textContent = label;
}
function checkCancel() { if (cancelled) throw new Error('Exportação cancelada.'); }

// avc1.42001f (nível 3.1) aceita no máximo 3600 macroblocos (ex.: 1280x720)
function exportSize(w, h) {
  let k = Math.min(1, 1280 / Math.max(w, h)), W, H;
  do {
    W = Math.max(2, Math.floor(w * k / 2) * 2);
    H = Math.max(2, Math.floor(h * k / 2) * 2);
    k *= 0.99;
  } while (Math.ceil(W / 16) * Math.ceil(H / 16) > 3600);
  return [W, H];
}

function seekTo(t) {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => reject(new Error('O vídeo demorou demais para avançar.')), 10000);
    video.addEventListener('seeked', () => { clearTimeout(timer); resolve(); }, { once: true });
    video.currentTime = t;
  });
}

async function mixAudio(duration) {
  const ctx = new OfflineAudioContext(2, Math.ceil(duration * RATE), RATE);
  let count = 0;
  async function add(blob, volume, loop, name) {
    if (!blob || volume === 0) return;
    let buffer;
    try { buffer = await ctx.decodeAudioData(await blob.arrayBuffer()); }
    catch (e) {
      // um vídeo pode simplesmente não ter áudio: pergunta antes de seguir
      if (!confirm(`Não consegui ler o áudio ${name} (ele pode não existir). Exportar sem ele?`))
        throw new Error('Exportação cancelada.');
      return;
    }
    const source = ctx.createBufferSource(), gain = ctx.createGain();
    source.buffer = buffer;
    source.loop = loop;
    gain.gain.value = volume;
    source.connect(gain).connect(ctx.destination);
    source.start(0);
    count++;
  }
  await add(videoBlob, $('volVideo').value / 100, false, 'do vídeo');
  await add(musicBlob, $('volMusic').value / 100, true, 'da música');
  return count ? ctx.startRendering() : null;
}

async function waitQueue(encoder) {
  while (encoder.encodeQueueSize > 4) {
    await new Promise(r => setTimeout(r, 5));
    checkCancel();
  }
}

async function exportarMP4() {
  if (exporting || !videoBlob) return;
  if (!window.VideoEncoder || !window.AudioEncoder)
    return say('Este navegador não suporta WebCodecs. Atualize-o ou use o Chrome (via HTTPS).');
  if (!window.Mp4Muxer) return say('A biblioteca mp4-muxer não carregou. Verifique a internet.');
  if (!gl || gl.isContextLost()) return say('WebGL indisponível. Recarregue a página.');
  const duration = video.duration;
  if (!isFinite(duration) || !duration) return say('Não foi possível obter a duração do vídeo.');

  pause();
  exporting = true; cancelled = false; result = null;
  const previous = { time: video.currentTime, w: canvas.width, h: canvas.height };
  let videoEncoder, audioEncoder, wakeLock, failure;
  $('done').hidden = true;
  $('overlay').hidden = false;
  say('');
  progress(0, 'Mixando o áudio…');

  try {
    try { wakeLock = await navigator.wakeLock?.request('screen'); } catch (e) {}
    const mix = await mixAudio(duration);
    checkCancel();

    const [width, height] = exportSize(video.videoWidth, video.videoHeight);
    const videoConfig = { codec: 'avc1.42001f', width, height, framerate: FPS,
      bitrate: 8_000_000, latencyMode: 'quality', avc: { format: 'avc' } };
    const audioConfig = { codec: 'mp4a.40.2', sampleRate: RATE, numberOfChannels: 2, bitrate: 192_000 };
    if (!(await VideoEncoder.isConfigSupported(videoConfig)).supported)
      throw new Error('Este aparelho não codifica H.264 com essa configuração.');
    if (mix && !(await AudioEncoder.isConfigSupported(audioConfig)).supported)
      throw new Error('Este navegador não codifica áudio AAC.');

    const muxer = new Mp4Muxer.Muxer({
      target: new Mp4Muxer.ArrayBufferTarget(),
      video: { codec: 'avc', width, height, frameRate: FPS },
      ...(mix && { audio: { codec: 'aac', sampleRate: RATE, numberOfChannels: 2 } }),
      fastStart: 'in-memory',
      firstTimestampBehavior: 'offset'
    });
    const onError = e => failure = e;

    videoEncoder = new VideoEncoder({ output: (c, m) => muxer.addVideoChunk(c, m), error: onError });
    videoEncoder.configure(videoConfig);
    canvas.width = width;
    canvas.height = height;

    const total = Math.max(1, Math.ceil(duration * FPS));
    for (let i = 0; i < total; i++) {
      checkCancel();
      if (failure) throw failure;
      await seekTo(Math.min((i + 0.5) / FPS, duration - 0.001));
      if (gl.isContextLost()) throw new Error('O WebGL foi interrompido.');
      draw(); // quadro já com brilho, contraste e nitidez
      const frame = new VideoFrame(canvas, {
        timestamp: Math.round(i * 1e6 / FPS), duration: Math.round(1e6 / FPS) });
      videoEncoder.encode(frame, { keyFrame: i % (FPS * 2) === 0 });
      frame.close();
      await waitQueue(videoEncoder);
      progress((i + 1) / total * 90, 'Renderizando o vídeo…');
    }
    await videoEncoder.flush();

    if (mix) {
      audioEncoder = new AudioEncoder({ output: (c, m) => muxer.addAudioChunk(c, m), error: onError });
      audioEncoder.configure(audioConfig);
      const left = mix.getChannelData(0), right = mix.getChannelData(1);
      for (let i = 0; i < mix.length; i += 4096) {
        checkCancel();
        if (failure) throw failure;
        const n = Math.min(4096, mix.length - i);
        const data = new Float32Array(n * 2);
        data.set(left.subarray(i, i + n), 0);
        data.set(right.subarray(i, i + n), n);
        const chunk = new AudioData({ format: 'f32-planar', sampleRate: RATE,
          numberOfChannels: 2, numberOfFrames: n, timestamp: Math.round(i * 1e6 / RATE), data });
        audioEncoder.encode(chunk);
        chunk.close();
        await waitQueue(audioEncoder);
        progress(90 + (i + n) / mix.length * 10, 'Codificando o áudio…');
      }
      await audioEncoder.flush();
    }

    if (failure) throw failure;
    checkCancel();
    muxer.finalize();
    result = new File([muxer.target.buffer], 'meu-video.mp4', { type: 'video/mp4' });
    progress(100, 'Pronto!');
  } catch (err) {
    console.error(err);
    say(err.message || 'Falha na exportação.');
  } finally {
    [videoEncoder, audioEncoder].forEach(e => { if (e && e.state !== 'closed') e.close(); });
    wakeLock?.release().catch(() => {});
    canvas.width = previous.w;
    canvas.height = previous.h;
    exporting = false;
    video.currentTime = previous.time;
    $('overlay').hidden = true;
  }

  if (result) {
    $('done').hidden = false;
    await entregar();
  }
}

const podeCompartilhar = () => !!(result && navigator.canShare?.({ files: [result] }));

async function entregar() {
  $('share').hidden = !podeCompartilhar();
  if (!podeCompartilhar()) return baixar();
  try {
    await navigator.share({ files: [result], title: 'Meu Vídeo' });
    say('Vídeo compartilhado.');
  } catch (err) {
    // após uma renderização longa, o navegador exige um novo toque
    say('Vídeo pronto. Toque em Compartilhar ou em Baixar MP4.');
  }
}

function baixar() {
  const a = document.createElement('a');
  a.href = URL.createObjectURL(result);
  a.download = result.name;
  document.body.appendChild(a);
  a.click();
  a.remove();
  setTimeout(() => URL.revokeObjectURL(a.href), 60000);
  say('Download do MP4 iniciado.');
}

$('export').onclick = exportarMP4;
$('share').onclick = entregar;
$('download').onclick = baixar;
$('cancel').onclick = () => { cancelled = true; $('stage').textContent = 'Cancelando…'; };
</script>
</body>
</html>

