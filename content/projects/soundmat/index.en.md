---
title: "SoundMat"
date: 2026-10-20
draft: false
---

{{< html >}}
<style>
  /* ---- 这一页新加的（草图，之后交给 blog-bot 进主题） ---- */
  :root { --accent: #c9782e; --faint: color-mix(in srgb, var(--fg) 55%, transparent); }
  .content-container > * { margin-bottom: 64px; }
  .content-container > h1 { margin-bottom: 0; }
  .lead { font-weight: 500; }
  .note { font-size: 14px; line-height: 24px; color: var(--faint); }

  /* hero：左字居中，右主图 */
  .hero { display: grid; grid-template-columns: 1fr 62%; gap: 32px; align-items: center; }
  .hero__text p { margin: 0; }
  .hero__text .big { font-size: 18px; font-weight: 500; margin-bottom: 12px; }
  .hero img { display: block; width: 100%; border-radius: var(--radius); }

  /* 比 800 宽的块 */
  .wide { width: min(1040px, calc(100vw - 48px)); position: relative; left: 50%; transform: translateX(-50%); }

  /* 两个交互 */
  .play { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; }
  /* color-scheme 和小部件自己的一致，深色模式下浏览器才不给 iframe 铺白底 */
  .play__item iframe { display: block; width: 100%; aspect-ratio: 500 / 548; border: 0; background: transparent; color-scheme: light; }
  .play__item p { margin: 12px 0 0; }
  .play-intro { text-align: center; max-width: 600px; margin-inline: auto; }
  .play-intro p { margin: 0; }

  /* 两张示意图并排 */
  .pair { display: grid; grid-template-columns: 1fr 1fr; gap: 48px; align-items: start; }
  .pair h3, .block-title { font-size: 16px; font-weight: 500; margin: 0 0 4px; }
  .pair .sub { margin: 0 0 20px; }
  svg.dia { display: block; width: 100%; height: auto; color: var(--fg); font-family: var(--sans); }
  svg.dia text { fill: currentColor; font-size: 14px; }
  svg.dia .soft { fill: var(--faint); }
  svg.dia .ln { stroke: currentColor; fill: none; stroke-width: 1.2; }
  svg.dia .ln2 { stroke: var(--faint); fill: none; stroke-width: 1; }
  svg.dia .acc { stroke: var(--accent); }
  svg.dia .accf { fill: var(--accent); }
  svg.dia .felt { fill: color-mix(in srgb, #d9cfbd 70%, var(--bg)); }
  svg.dia .bg { fill: var(--bg); }

  /* 从放石头到发声 */
  .steps { list-style: none; margin: 0; padding: 0; position: relative; }
  .steps li { display: grid; grid-template-columns: 72px 1fr; gap: 16px; align-items: center; margin-bottom: 18px; }
  .steps li:last-child { margin-bottom: 0; }
  .steps .ic { width: 72px; height: 56px; }
  .steps p { margin: 0; }
  .steps .n { color: var(--faint); font-size: 14px; margin-right: 6px; }

  /* 理念 */
  .quote { max-width: 560px; margin-inline: auto; text-align: center; }
  .quote p { margin: 0; }
  .quote .q { text-wrap: balance; font-size: 18px; line-height: 32px; font-weight: 500; }
  .quote .note { margin-top: 12px; }

  /* 时间线 */
  .tl { position: relative; display: grid; grid-template-columns: repeat(8, 1fr); height: 200px; }
  .tl::before { content: ""; position: absolute; left: 0; right: 9%; top: 100px; border-top: 1px solid var(--fg); }
  .tl::after { content: ""; position: absolute; left: 91%; right: 0; top: 100px; border-top: 1px dashed var(--faint); }
  .tl__i { position: relative; }
  .tl__i::before { content: ""; position: absolute; left: 0; top: 96px; width: 9px; height: 9px; border-radius: 50%; background: var(--fg); }
  .tl__i.future::before { background: var(--bg); border: 1px solid var(--faint); }
  .tl__i.key::before { background: var(--accent); width: 11px; height: 11px; top: 95px; }
  .tl__i > div { position: absolute; left: 0; width: 140%; font-size: 14px; line-height: 20px; padding-left: 0; }
  .tl__i.up > div { bottom: 116px; }
  .tl__i.down > div { top: 116px; }
  .tl__i.up::after, .tl__i.down::after { content: ""; position: absolute; left: 4px; border-left: 1px solid var(--line); }
  .tl__i.up::after { top: 66px; height: 30px; }
  .tl__i.down::after { top: 105px; height: 8px; }
  .tl b { display: block; font-weight: 500; font-size: 14px; }
  .tl span { color: var(--faint); }

  /* 照片 */
  .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .grid3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 16px; }
  .ph img, .full img { display: block; width: 100%; border-radius: var(--radius); cursor: zoom-in; }
  .ph img { aspect-ratio: 4 / 3; object-fit: cover; }
  .ph p { margin: 8px 0 0; }
  figure { margin: 0; }
  figcaption { font-size: 14px; line-height: 24px; color: var(--faint); margin-top: 8px; }
  video { display: block; width: 100%; border-radius: var(--radius); background: #000; }

  .section-head p { margin: 0; }

  @media (max-width: 760px) {
    .hero, .play, .pair, .grid3 { grid-template-columns: 1fr; }
    .hero__text { order: 2; }
    .tl { grid-template-columns: 1fr; height: auto; padding-left: 20px; }
    .tl::before { left: 4px; right: auto; top: 6px; bottom: 6px; border-top: 0; border-left: 1px solid var(--fg); }
    .tl::after { display: none; }
    .tl__i { padding: 0 0 18px 0; }
    .tl__i::before { left: -20px; top: 6px; }
    .tl__i.key::before { top: 5px; left: -21px; }
    .tl__i > div { position: static; width: auto; }
    .tl__i.up::after, .tl__i.down::after { display: none; }
  }
</style>
<!-- ① 放置石头，音乐生长 -->
<div class="hero">
  <div class="hero__text">
    <p class="big">Place stones. Music grows.</p>
    <p>A sound installation. Pressure sensors hide under a round felt mat: where you put the stones, and how many, changes the music in the room. You don't need to know music. Anyone can play.</p>
  </div>
  <img src="/projects/soundmat/img/hero.jpg" alt="SoundMat on the grass">
</div>

<!-- ② 两个可以玩的垫子 -->
<div class="play-intro">
  <p class="lead">Try it.</p>
  <p>Click the mat to place a stone, click again to take it away. There are two ways to play.</p>
</div>

<div class="wide play">
  <div class="play__item">
    <iframe src="/projects/soundmat/widgets/en/ambient.html" title="SoundMat ambient mode" loading="lazy" allow="autoplay"></iframe>
    <p><b>Ambient mode</b>　No beat. Each ring is a kind of sound: birdsong, bells and rain on the outside, then melody and harmony, and bass at the center. Put a stone down and that layer starts to play. However you place them, it sounds good.</p>
  </div>
  <div class="play__item">
    <iframe src="/projects/soundmat/widgets/en/jam.html" title="SoundMat jam mode" loading="lazy" allow="autoplay"></iframe>
    <p><b>Jam mode</b>　A beam of light sweeps around the center and plays a note whenever it passes a stone: melody toward the edge, bass toward the middle, with drums and chords running underneath. A few people placing stones around it are writing a tune together.</p>
  </div>
</div>

<!-- ③ 它长什么样、怎么发声 -->
<div class="pair">
  <div>
    <h3>What it's made of</h3>
    <p class="note sub">About the size of a round table: 60 cm across.</p>
    <svg class="dia" viewBox="0 0 400 380" role="img" aria-label="SoundMat layers">
      <!-- 毛毡 -->
      <ellipse class="felt" cx="130" cy="50" rx="115" ry="30"/>
      <ellipse class="ln" cx="130" cy="50" rx="115" ry="30"/>
      <ellipse class="ln2" cx="130" cy="50" rx="78" ry="20"/>
      <ellipse class="ln2" cx="130" cy="50" rx="40" ry="10"/>
      <ellipse cx="105" cy="44" rx="11" ry="5" fill="currentColor" opacity=".55"/>
      <ellipse cx="165" cy="55" rx="9" ry="4" fill="currentColor" opacity=".4"/>
      <ellipse cx="140" cy="36" rx="7" ry="3.5" fill="currentColor" opacity=".7"/>
      <!-- 感应层 -->
      <g transform="translate(0,90)">
        <ellipse class="bg" cx="130" cy="50" rx="115" ry="30"/>
        <ellipse class="ln acc" cx="130" cy="50" rx="115" ry="30"/>
        <ellipse class="ln2" cx="130" cy="50" rx="100" ry="26"/>
        <ellipse class="ln2" cx="130" cy="50" rx="85" ry="22"/>
        <ellipse class="ln2" cx="130" cy="50" rx="70" ry="18"/>
        <ellipse class="ln2" cx="130" cy="50" rx="55" ry="14"/>
        <ellipse class="ln2" cx="130" cy="50" rx="40" ry="10"/>
        <ellipse class="ln2" cx="130" cy="50" rx="25" ry="6.5"/>
        <g class="ln2">
          <line x1="130" y1="50" x2="245" y2="50"/><line x1="130" y1="50" x2="15" y2="50"/>
          <line x1="130" y1="50" x2="130" y2="20"/><line x1="130" y1="50" x2="130" y2="80"/>
          <line x1="130" y1="50" x2="211" y2="29"/><line x1="130" y1="50" x2="49" y2="71"/>
          <line x1="130" y1="50" x2="211" y2="71"/><line x1="130" y1="50" x2="49" y2="29"/>
        </g>
      </g>
      <!-- 木板 + 灯环 -->
      <g transform="translate(0,170)">
        <ellipse class="bg" cx="130" cy="50" rx="115" ry="30"/>
        <ellipse class="ln" cx="130" cy="50" rx="115" ry="30"/>
        <ellipse cx="130" cy="50" rx="108" ry="27" fill="none" stroke="var(--accent)" stroke-width="2.5" stroke-dasharray="1 5" stroke-linecap="round"/>
      </g>
      <!-- 碗形外壳 -->
      <g transform="translate(0,250)">
        <path class="ln bg" d="M15 40 L55 105 A75 18 0 0 0 205 105 L245 40"/>
        <ellipse class="ln" cx="130" cy="40" rx="115" ry="30" fill="none"/>
        <rect class="ln2" x="95" y="55" width="30" height="20" rx="3"/>
        <rect class="ln2" x="135" y="58" width="22" height="16" rx="3"/>
        <path class="ln2" d="M125 65 L135 66"/>
      </g>
      <!-- 引线和标签 -->
      <g class="ln2"><path d="M248 50 H268"/><path d="M248 140 H268"/><path d="M248 220 H268"/><path d="M248 300 H268"/></g>
      <text x="274" y="46">Felt</text><text class="soft" x="274" y="64">the side you touch</text>
      <text x="274" y="136">Pressure sensor</text><text class="soft" x="274" y="154">8 rings, 224 cells</text>
      <text x="274" y="216">Board, light ring</text><text class="soft" x="274" y="234">108 LEDs</text>
      <text x="274" y="296">Bowl-shaped shell</text><text class="soft" x="274" y="314">electronics inside</text>
    </svg>
  </div>

  <div>
    <h3>When you put a stone down</h3>
    <p class="note sub">All of it happens in real time.</p>
    <ol class="steps">
      <li>
        <svg class="dia ic" viewBox="0 0 72 56"><ellipse class="felt" cx="36" cy="42" rx="32" ry="9"/><ellipse class="ln" cx="36" cy="42" rx="32" ry="9"/><ellipse cx="36" cy="22" rx="9" ry="5.5" fill="currentColor" opacity=".6"/><path class="ln2" d="M36 30 V36 M33 33 L36 36 L39 33"/></svg>
        <p><span class="n">1</span>A stone goes on the felt.</p>
      </li>
      <li>
        <svg class="dia ic" viewBox="0 0 72 56"><ellipse class="ln" cx="36" cy="30" rx="32" ry="12"/><ellipse class="ln2" cx="36" cy="30" rx="22" ry="8"/><ellipse class="ln2" cx="36" cy="30" rx="12" ry="4.5"/><path class="ln2" d="M36 30 L68 30 M36 30 L36 18 M36 30 L60 21"/><path d="M57 22.5 L66 26 L67 30 L58 30 Z" fill="var(--accent)" opacity=".85"/></svg>
        <p><span class="n">2</span>The sensor layer underneath is pressed and knows which ring and cell it is in, and how heavy it is.</p>
      </li>
      <li>
        <svg class="dia ic" viewBox="0 0 72 56"><rect class="ln" x="18" y="14" width="36" height="28" rx="4"/><path class="ln2" d="M24 14 V9 M32 14 V9 M40 14 V9 M48 14 V9 M24 42 V47 M32 42 V47 M40 42 V47 M48 42 V47"/><path d="M33 34 V22 L42 20 V31" class="ln acc"/><circle cx="31" cy="34" r="2.6" class="accf"/><circle cx="40" cy="31" r="2.6" class="accf"/></svg>
        <p><span class="n">3</span>A small computer inside picks a sound for that spot and synthesizes it on the fly.</p>
      </li>
      <li>
        <svg class="dia ic" viewBox="0 0 72 56"><rect class="ln" x="14" y="12" width="22" height="34" rx="3"/><circle class="ln" cx="25" cy="34" r="6"/><circle class="ln" cx="25" cy="20" r="3"/><path class="ln2" d="M44 22 Q49 29 44 36 M50 17 Q58 29 50 41 M56 12 Q67 29 56 46"/></svg>
        <p><span class="n">4</span>The speakers in the room play it, and the light next to the stone flashes at the same moment.</p>
      </li>
    </ol>
  </div>
</div>

<!-- ④ 理念 -->
<div class="quote">
  <p class="q">“There’s a strange thing over there with lots of stones on it. What would I hear if I moved one?”</p>
  <p class="note">We wanted people walking past it in a lobby or a gallery to get curious.</p>
</div>

<figure class="full"><img src="/projects/soundmat/img/stones.jpg" alt="A few people placing stones around SoundMat"></figure>

<div class="quote">
  <p class="q">We hope people find the joy in music and sound.</p>
  <p class="note">No instrument needed, and there’s no wrong move. You can listen closely, or let it be the background of the space.</p>
</div>

<!-- ⑤ 怎么造出来的 -->
<div class="section-head">
  <p class="lead">How it was made</p>
  <p>From an idea to something we could carry out onto the grass: the first version took two months, and it has kept changing since.</p>
</div>

<div class="tl">
  <div class="tl__i up key"><div><b>Apr 8</b><span>The idea: play music with stones</span></div></div>
  <div class="tl__i down"><div><b>April</b><span>A small test sensor pad</span></div></div>
  <div class="tl__i up"><div><b>May</b><span>Sensor layer, circuits, shell</span></div></div>
  <div class="tl__i down"><div><b>Late May</b><span>Sound and software</span></div></div>
  <div class="tl__i up key"><div><b>Jun 4</b><span>First shown in class</span></div></div>
  <div class="tl__i down"><div><b>After</b><span>Work continues in a DXARTS lab</span></div></div>
  <div class="tl__i up key"><div><b>October</b><span>The film shoot</span></div></div>
  <div class="tl__i down future"><div><b>Next</b><span>Keep going</span></div></div>
</div>

<div>
  <h3 class="block-title">What's inside</h3>
  <p class="note" style="margin:0 0 24px">Sensing, computing, sound and light, all running off one power cord.</p>
  <svg class="dia" viewBox="0 0 800 250" role="img" aria-label="SoundMat internal system">
    <defs><marker id="ar" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L8 4 L0 8" fill="none" stroke="currentColor" stroke-width="1.2"/></marker></defs>
    <!-- 盒子 -->
    <g>
      <rect class="ln" x="1" y="30" width="150" height="74" rx="8"/>
      <text x="16" y="60">Pressure sensor</text><text class="soft" x="16" y="84">224 cells</text>
      <rect class="ln" x="216" y="30" width="150" height="74" rx="8"/>
      <text x="231" y="60">ESP32</text><text class="soft" x="231" y="84">20–30 scans/s</text>
      <rect class="ln acc" x="431" y="30" width="190" height="74" rx="8"/>
      <text x="446" y="60">Raspberry Pi</text><text class="soft" x="446" y="84">picks and plays sound</text>
      <rect class="ln" x="686" y="30" width="113" height="74" rx="8"/>
      <text x="701" y="60">Speakers</text><text class="soft" x="701" y="84">in the room</text>
      <rect class="ln" x="216" y="160" width="150" height="74" rx="8"/>
      <text x="231" y="190">Light ring</text><text class="soft" x="231" y="214">108 LEDs</text>
      <rect class="ln2" x="431" y="160" width="190" height="74" rx="8" stroke-dasharray="4 4"/>
      <text x="446" y="190">Power, 20 V</text><text class="soft" x="446" y="214">for the boards and LEDs</text>
    </g>
    <!-- 箭头 -->
    <g class="ln" marker-end="url(#ar)">
      <path d="M155 67 H210"/>
      <path d="M370 58 H425"/>
      <path d="M625 67 H680"/>
      <path d="M291 108 V154"/>
    </g>
    <path class="ln2" d="M425 78 H372" marker-end="url(#ar)"/>
    <text class="soft" x="378" y="96" style="font-size:12px">LEDs</text>
    <text class="soft" x="378" y="50" style="font-size:12px">data</text>
  </svg>
</div>

<div class="grid3">
  <figure class="ph"><img src="/projects/soundmat/img/sensor-build.jpg" alt=""><figcaption>The sensor layer: conductive fabric cut into rings and strips, with a pressure-sensitive film in between.</figcaption></figure>
  <figure class="ph"><img src="/projects/soundmat/img/board.jpg" alt=""><figcaption>Circuits soldered on perfboard. An ESP32 and multiplexers read the cells one by one.</figcaption></figure>
  <figure class="ph"><img src="/projects/soundmat/img/making-inside.jpg" alt=""><figcaption>Into the bowl-shaped shell, with the felt on top.</figcaption></figure>
</div>

<!-- ⑥ 拍摄的照片 -->
<figure class="full"><img src="/projects/soundmat/img/leaves.jpg" alt=""></figure>
<div class="grid2">
  <figure class="ph"><img src="/projects/soundmat/img/waiting.jpg" alt=""></figure>
  <figure class="ph"><img src="/projects/soundmat/img/together.jpg" alt=""></figure>
</div>
<div class="grid2">
  <figure class="ph"><img src="/projects/soundmat/img/ring.jpg" alt=""></figure>
  <figure class="ph"><img src="/projects/soundmat/img/hands-dark.jpg" alt=""></figure>
</div>

<!-- ⑦ 视频 -->
<figure>
  <video controls preload="none" poster="/projects/soundmat/img/poster.jpg" src="https://media.mukii.space/soundmat/soundmat-film-20261023.mp4"></video>
  <figcaption>October 2026, DXARTS Media Lab, University of Washington.</figcaption>
</figure>

<p>Made with Po-Yu Chen, Fay Ma and Sora Kim. The full design and build documentation: <a href="https://mukii.space/soundmat/en/">mukii.space/soundmat/en</a></p>


<script>
  // 两个垫子：一个开始播放，另一个停；网页切深浅色时告诉垫子
  const frames = [...document.querySelectorAll('.play iframe')];
  window.addEventListener('message', (e) => {
    if (e.data && e.data.soundmat === 'playing') {
      frames.forEach(f => { if (f.contentWindow !== e.source) f.contentWindow.postMessage({ soundmat: 'stop' }, '*'); });
    }
  });
  const theme = () => {
    const t = document.documentElement.dataset.theme;
    return t || (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
  };
  const send = () => frames.forEach(f => f.contentWindow && f.contentWindow.postMessage({ theme: theme() }, '*'));
  new MutationObserver(send).observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme'] });
  frames.forEach(f => f.addEventListener('load', send));
</script>
{{< /html >}}
