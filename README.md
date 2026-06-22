<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Signature Paints — Painters Worth Naming</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300..700;1,9..144,400..600&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>

  :root{
    --canvas:#FAF6EF;
    --ink:#14241B;
    --sage:#3F5A47;
    --sage-soft:#5C7A66;
    --brass:#C9A24B;
    --brass-deep:#A9803A;
    --stone:#E8E1D3;
    --stone-deep:#DCD2BC;
    --white:#FFFDF9;

    --serif: "Fraunces", serif;
    --sans: "Inter", sans-serif;
    --mono: "JetBrains Mono", monospace;

    --maxw: 1180px;
    --ease: cubic-bezier(.22,.61,.36,1);
  }

  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--canvas);
    color:var(--ink);
    font-family:var(--sans);
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }

  ::selection{background:var(--brass); color:var(--ink);}

  a{color:inherit; text-decoration:none;}
  img{max-width:100%; display:block;}

  :focus-visible{
    outline:2px solid var(--brass-deep);
    outline-offset:3px;
    border-radius:2px;
  }

  .wrap{max-width:var(--maxw); margin:0 auto; padding:0 32px;}

  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.01ms !important; animation-iteration-count:1 !important; transition-duration:0.01ms !important; scroll-behavior:auto !important;}
  }

  /* ---------- TYPE UTILITIES ---------- */
  .eyebrow{
    font-family:var(--mono);
    font-size:11px;
    letter-spacing:.16em;
    text-transform:uppercase;
    color:var(--sage);
    display:flex;
    align-items:center;
    gap:10px;
  }
  .eyebrow::before{
    content:"";
    width:18px; height:1px;
    background:var(--brass-deep);
    display:inline-block;
  }

  h1,h2,h3{font-family:var(--serif); font-weight:600; line-height:1.05; letter-spacing:-0.01em;}

  /* ---------- NAV ---------- */
  header{
    position:fixed; top:0; left:0; right:0;
    z-index:100;
    background:rgba(250,246,239,0.82);
    backdrop-filter:blur(10px);
    border-bottom:1px solid rgba(20,36,27,0.08);
    transition:background .3s var(--ease);
  }
  nav{
    max-width:var(--maxw); margin:0 auto;
    padding:18px 32px;
    display:flex; align-items:center; justify-content:space-between;
  }
  .logo{
    display:flex; align-items:center; gap:10px;
    font-family:var(--serif); font-weight:600; font-size:20px;
    letter-spacing:-0.01em;
  }
  .logo .mark{
    width:30px; height:30px;
    flex-shrink:0;
  }
  .logo .mark path{
    stroke:var(--brass-deep);
    stroke-width:7;
    fill:none;
    stroke-linecap:round;
    stroke-dasharray:300;
    stroke-dashoffset:300;
    animation:drawmark 1.6s var(--ease) .3s forwards;
  }
  @keyframes drawmark{ to{ stroke-dashoffset:0; } }

  .navlinks{display:flex; align-items:center; gap:36px;}
  .navlinks a{
    font-size:14px; font-weight:500; color:var(--ink);
    position:relative; padding:4px 0;
  }
  .navlinks a:not(.cta-small)::after{
    content:""; position:absolute; left:0; bottom:0;
    width:0; height:1.5px; background:var(--brass-deep);
    transition:width .25s var(--ease);
  }
  .navlinks a:not(.cta-small):hover::after{width:100%;}

  .cta-small{
    background:var(--sage); color:var(--canvas);
    padding:10px 20px; border-radius:3px;
    font-size:13.5px; font-weight:500;
    transition:background .25s var(--ease), transform .25s var(--ease);
  }
  .cta-small:hover{background:goldenrod; transform:translateY(-1px);}

  .navtoggle{display:none;}

  /* ---------- HERO ---------- */
  .hero{
    position:relative;
    padding:168px 0 90px;
    overflow:hidden;
  }
  .hero-grid{
    display:grid;
    grid-template-columns:1.1fr 0.9fr;
    gap:64px;
    align-items:center;
  }
  .hero-copy .eyebrow{margin-bottom:22px;}
  .hero h1{
    font-size:clamp(40px,5.4vw,68px);
    margin-bottom:24px;
  }
  .hero h1 em{
    font-style:italic;
    font-weight:400;
    color:var(--sage);
    position:relative;
    white-space:nowrap;
  }
  .stroke-underline{
    position:absolute;
    left:-2%; bottom:-6px;
    width:104%; height:18px;
  }
  .stroke-underline path{
    stroke:var(--brass);
    stroke-width:9;
    fill:none;
    stroke-linecap:round;
    stroke-dasharray:400;
    stroke-dashoffset:400;
    animation:drawmark 1s var(--ease) 1.1s forwards;
  }

  .hero p.lede{
    font-size:17px;
    line-height:1.65;
    color:var(--ink);
    opacity:.78;
    max-width:480px;
    margin-bottom:36px;
  }

  .hero-ctas{display:flex; align-items:center; gap:22px; margin-bottom:48px;}

  .btn-primary{
    background:var(--ink); color:var(--canvas);
    padding:15px 28px; border-radius:3px;
    font-weight:500; font-size:14.5px;
    display:inline-flex; align-items:center; gap:10px;
    transition:background .25s var(--ease), transform .25s var(--ease), box-shadow .25s var(--ease);
    box-shadow:0 1px 0 rgba(0,0,0,0.05);
  }
  .btn-primary:hover{background:var(--sage); transform:translateY(-2px); box-shadow:0 10px 24px -10px rgba(20,36,27,.5);}
  .btn-primary svg{width:15px; height:15px; transition:transform .25s var(--ease);}
  .btn-primary:hover svg{transform:translateX(3px);}

  .btn-ghost{
    font-weight:500; font-size:14.5px;
    display:inline-flex; align-items:center; gap:8px;
    border-bottom:1px solid var(--ink);
    padding-bottom:2px;
  }

  .hero-trust{
    display:flex; gap:30px; flex-wrap:wrap;
  }
  .hero-trust .stat{font-family:var(--mono);}
  .hero-trust .stat b{
    display:block; font-family:var(--serif); font-size:26px; font-weight:600; color:var(--ink);
  }
  .hero-trust .stat span{
    font-size:10.5px; letter-spacing:.1em; text-transform:uppercase; color:var(--sage);
  }

  /* swatch deck visual */
  .swatch-deck{
    position:relative;
    height:520px;
  }
  .chip{
    position:absolute;
    width:190px; height:260px;
    border-radius:4px;
    box-shadow:0 24px 50px -20px rgba(20,36,27,0.35);
    padding:18px;
    display:flex; flex-direction:column; justify-content:space-between;
    opacity:0;
    transform:translateY(40px) rotate(0deg);
    animation:chiprise .8s var(--ease) forwards;
  }
  .chip .code{font-family:var(--mono); font-size:11px; letter-spacing:.06em;}
  .chip .name{font-family:var(--serif); font-size:17px; font-weight:600;}
  .chip.c1{
    background:var(--sage); color:var(--white);
    top:40px; left:20px;
    transform:translateY(40px) rotate(-7deg);
    animation-delay:.5s;
    z-index:2;
  }
  .chip.c2{
    background:var(--brass); color:var(--ink);
    top:120px; left:170px;
    transform:translateY(40px) rotate(5deg);
    animation-delay:.7s;
    z-index:3;
  }
  .chip.c3{
    background:var(--ink); color:var(--stone);
    top:230px; left:40px;
    transform:translateY(40px) rotate(-3deg);
    animation-delay:.9s;
    z-index:1;
  }
  @keyframes chiprise{
    to{opacity:1; transform:translateY(0) rotate(var(--rot,0deg));}
  }
  .chip.c1{--rot:-7deg;}
  .chip.c2{--rot:5deg;}
  .chip.c3{--rot:-3deg;}

  .chip-dot{
    width:14px; height:14px; border-radius:50%;
    border:1.5px solid currentColor;
    opacity:.6;
  }

  /* ---------- SWATCH STRIP DIVIDER ---------- */
  .strip{
    display:flex;
    height:14px;
    width:100%;
  }
  .strip div{flex:1;}

  /* ---------- SERVICES ---------- */
  .services{
    padding:120px 0 110px;
    background:var(--white);
    border-top:1px solid rgba(20,36,27,.08);
    border-bottom:1px solid rgba(20,36,27,.08);
  }
  .section-head{
    display:flex; justify-content:space-between; align-items:flex-end;
    gap:40px;
    margin-bottom:64px;
  }
  .section-head h2{font-size:clamp(30px,3.4vw,42px); max-width:560px;}
  .section-head p{
    max-width:320px; font-size:14.5px; line-height:1.6; opacity:.7; padding-bottom:4px;
  }

  .svc-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:1px;
    background:rgba(20,36,27,.1);
    border:1px solid rgba(20,36,27,.1);
  }
  .svc-card{
    background:var(--white);
    padding:34px 26px 30px;
    position:relative;
    overflow:hidden;
    transition:background .3s var(--ease);
  }
  .svc-card::before{
    content:"";
    position:absolute; top:0; left:0; right:0; height:5px;
    background:var(--swatch-color);
    transform:scaleX(0); transform-origin:left;
    transition:transform .4s var(--ease);
  }
  .svc-card:hover::before{transform:scaleX(1);}
  .svc-card:hover{background:var(--canvas);}

  .svc-card .code{
    font-family:var(--mono); font-size:11px; color:var(--sage); letter-spacing:.05em; margin-bottom:22px; display:block;
  }
  .svc-icon{width:34px; height:34px; margin-bottom:20px;}
  .svc-icon path, .svc-icon circle, .svc-icon rect{
    stroke:var(--ink); stroke-width:1.6; fill:none; stroke-linecap:round; stroke-linejoin:round;
  }
  .svc-card h3{font-size:19px; margin-bottom:10px; font-weight:600;}
  .svc-card p{font-size:14px; line-height:1.6; opacity:.68;}

  /* ---------- PROCESS ---------- */
  .process{
    padding:120px 0;
  }
  .process-grid{
    display:grid;
    grid-template-columns:0.8fr 1.2fr;
    gap:70px;
  }
  .process-list{counter-reset:step;}
  .pstep{
    display:grid;
    grid-template-columns:64px 1fr;
    gap:22px;
    padding:30px 0;
    border-top:1px solid rgba(20,36,27,.12);
    position:relative;
  }
  .process-list .pstep:last-child{border-bottom:1px solid rgba(20,36,27,.12);}
  .pstep .pnum{
    font-family:var(--mono); font-size:13px; color:var(--brass-deep); padding-top:3px;
  }
  .pstep h3{font-size:21px; margin-bottom:8px;}
  .pstep p{font-size:14.5px; line-height:1.65; opacity:.7; max-width:440px;}

  .process-visual{
    position:relative;
    border-radius:6px;
    overflow:hidden;
    background:var(--sage);
    min-height:520px;
  }
  .process-visual .wash{
    position:absolute; inset:0;
    background:linear-gradient(180deg, rgba(20,36,27,.05), rgba(20,36,27,.45));
  }
  .process-visual img{
    width:100%; height:100%; object-fit:cover;
    position:absolute; inset:0;
  }
  .process-visual .caption{
    position:absolute; bottom:0; left:0; right:0;
    padding:28px;
    color:var(--white);
  }
  .process-visual .caption .eyebrow{color:var(--brass);}
  .process-visual .caption .eyebrow::before{background:var(--brass);}
  .process-visual .caption p{
    font-family:var(--serif); font-size:22px; margin-top:10px; max-width:340px; line-height:1.3;
  }

  /* ---------- BEFORE/AFTER ---------- */
  .compare-section{
    padding:120px 0;
    background:var(--ink);
    color:var(--canvas);
  }
  .compare-section .section-head h2{color:var(--canvas);}
  .compare-section .section-head p{color:var(--canvas); opacity:.6;}
  .compare-section .eyebrow{color:var(--brass);}
  .compare-section .eyebrow::before{background:var(--brass);}

  .ba-wrap{
    position:relative;
    max-width:840px;
    margin:0 auto;
    border-radius:8px;
    overflow:hidden;
    box-shadow:0 40px 80px -30px rgba(0,0,0,.6);
    aspect-ratio:16/9;
    cursor:ew-resize;
    user-select:none;
    touch-action:none;
  }
  .ba-wrap img{
    width:100%; height:100%; object-fit:cover;
    position:absolute; inset:0;
    pointer-events:none;
  }
  .ba-after{ }
  .ba-before-clip{
    position:absolute; inset:0;
    overflow:hidden;
    width:50%;
  }
  .ba-before-clip img{width:200%; max-width:none;}
  .ba-handle{
    position:absolute; top:0; bottom:0; left:50%;
    width:2px; background:var(--canvas);
    transform:translateX(-1px);
  }
  .ba-grip{
    position:absolute; top:50%; left:50%;
    width:46px; height:46px; border-radius:50%;
    background:var(--canvas);
    transform:translate(-50%,-50%);
    display:flex; align-items:center; justify-content:center;
    box-shadow:0 6px 18px rgba(0,0,0,.3);
  }
  .ba-grip svg{width:18px; height:18px;}
  .ba-grip svg path{stroke:var(--ink); stroke-width:2; fill:none; stroke-linecap:round;}
  .ba-tag{
    position:absolute; padding:6px 12px; border-radius:3px;
    font-family:var(--mono); font-size:11px; letter-spacing:.08em; text-transform:uppercase;
    top:18px;
  }
  .ba-tag.before{left:18px; background:rgba(0,0,0,.55); color:#fff;}
  .ba-tag.after{right:18px; background:var(--brass); color:var(--ink);}
  .ba-hint{
    text-align:center; margin-top:18px; font-size:13px; opacity:.55; font-family:var(--mono);
  }

  /* ---------- TESTIMONIALS ---------- */
  .testimonials{
    padding:120px 0;
    background:var(--white);
    border-top:1px solid rgba(20,36,27,.08);
  }
  .t-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:28px;
  }
  .t-card{
    background:var(--canvas);
    border:1px solid rgba(20,36,27,.1);
    border-radius:4px;
    padding:30px 26px;
    position:relative;
    transition:transform .3s var(--ease), box-shadow .3s var(--ease);
  }
  .t-card:hover{transform:translateY(-6px); box-shadow:0 24px 40px -24px rgba(20,36,27,.25);}
  .t-card .quote-mark{
    font-family:var(--serif); font-size:54px; color:var(--brass); line-height:1; margin-bottom:6px; display:block;
  }
  .t-card p.body{font-size:15px; line-height:1.65; margin-bottom:22px; min-height:130px;}
  .t-foot{display:flex; align-items:center; justify-content:space-between; border-top:1px solid rgba(20,36,27,.1); padding-top:16px;}
  .t-foot .who b{display:block; font-size:14px;}
  .t-foot .who span{font-size:12.5px; opacity:.6;}
  .t-foot .swab{width:26px; height:26px; border-radius:50%; flex-shrink:0;}

  /* ---------- CTA BAND ---------- */
  .cta-band{
    padding:110px 0;
    text-align:center;
    position:relative;
  }
  .cta-band h2{
    font-size:clamp(32px,4.6vw,54px);
    max-width:760px;
    margin:0 auto 28px;
  }
  .cta-band .lede{font-size:16px; opacity:.7; max-width:480px; margin:0 auto 40px;}
  .cta-band .btn-primary{padding:17px 34px; font-size:15px;}

  /* ---------- FOOTER ---------- */
  footer{
    background:var(--ink); color:var(--canvas);
    padding:80px 0 36px;
  }
  .foot-grid{
    display:grid;
    grid-template-columns:1.4fr 1fr 1fr 1fr;
    gap:40px;
    padding-bottom:60px;
    border-bottom:1px solid rgba(250,246,239,.12);
  }
  .foot-logo{
    font-family:var(--serif); font-weight:600; font-size:22px; margin-bottom:16px; display:flex; align-items:center; gap:10px;
  }
  .foot-logo .mark path{stroke:var(--brass);}
  .foot-about{font-size:13.5px; line-height:1.7; opacity:.6; max-width:280px;}
  .foot-col h4{
    font-family:var(--mono); font-size:11px; letter-spacing:.1em; text-transform:uppercase; opacity:.55; margin-bottom:18px;
  }
  .foot-col a, .foot-col p{
    display:block; font-size:14px; margin-bottom:11px; opacity:.85;
  }
  .foot-col a{transition:opacity .2s, color .2s;}
  .foot-col a:hover{opacity:1; color:var(--brass);}
  .foot-bottom{
    display:flex; justify-content:space-between; align-items:center; padding-top:28px; font-size:12.5px; opacity:.5;
  }

  /* ---------- SCROLL REVEAL ---------- */
  .reveal{
    opacity:0; transform:translateY(26px);
    transition:opacity .7s var(--ease), transform .7s var(--ease);
  }
  .reveal.is-visible{opacity:1; transform:translateY(0);}

  /* ---------- RESPONSIVE ---------- */
  @media (max-width: 980px){
    .hero-grid{grid-template-columns:1fr; gap:50px;}
    .swatch-deck{height:380px; max-width:420px; margin:0 auto;}
    .process-grid{grid-template-columns:1fr; gap:40px;}
    .process-visual{min-height:340px;}
    .svc-grid{grid-template-columns:repeat(2,1fr);}
    .t-grid{grid-template-columns:1fr; gap:18px;}
    .foot-grid{grid-template-columns:1fr 1fr; gap:32px;}
  }

  @media (max-width: 720px){
    .wrap{padding:0 20px;}
    .navlinks{
      position:fixed; top:64px; left:0; right:0; bottom:0;
      background:var(--canvas);
      flex-direction:column; justify-content:flex-start;
      padding:40px 32px; gap:26px;
      transform:translateX(100%);
      transition:transform .35s var(--ease);
    }
    .navlinks.open{transform:translateX(0);}
    .navlinks a{font-size:18px;}
    .navtoggle{
      display:flex; flex-direction:column; gap:5px; justify-content:center; align-items:center;
      width:34px; height:34px; background:none; border:none; cursor:pointer; z-index:101;
    }
    .navtoggle span{width:22px; height:1.5px; background:var(--ink); transition:transform .25s, opacity .25s;}
    .navtoggle.open span:nth-child(1){transform:translateY(6.5px) rotate(45deg);}
    .navtoggle.open span:nth-child(2){opacity:0;}
    .navtoggle.open span:nth-child(3){transform:translateY(-6.5px) rotate(-45deg);}
    .hero{padding:140px 0 60px;}
    .section-head{flex-direction:column; align-items:flex-start; gap:16px;}
    .svc-grid{grid-template-columns:1fr;}
    .foot-grid{grid-template-columns:1fr;}
    .hero-trust{gap:24px;}
  }
</style>
</head>
<body>

<header>
  <nav>
    <div class="logo">
      <svg class="mark" viewBox="0 0 40 40" fill="none">
        <path d="M6 30 C10 10, 14 32, 18 14 C22 28, 26 8, 30 26 C32 30, 34 24, 36 22"/>
      </svg>
      Signature Paints
    </div>
    <button class="navtoggle" id="navtoggle" aria-label="Toggle menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
    <div class="navlinks" id="navlinks">
      <a href="#services">Services</a>
      <a href="#process">Process</a>
      <a href="#work">Our Work</a>
      <a href="#reviews">Reviews</a>
      <a href="#contact" class="cta-small">Get a quote</a>
    </div>
  </nav>
</header>

<section class="hero">
  <div class="wrap hero-grid">
    <div class="hero-copy">
      <span class="eyebrow">Residential &amp; Exterior Painting</span>
      <h1>
        A house worth<br>
        <span style="position:relative; display:inline-block;">
          <em>finishing</em>
          <svg class="stroke-underline" viewBox="0 0 300 18" preserveAspectRatio="none">
            <path d="M3 11 C 60 4, 150 16, 297 7"/>
          </svg>
        </span><br>
        deserves a signature.
      </h1>
      <p class="lede">We paint interiors and exteriors the way a craftsman signs a finished piece — with care, precision, and a finish that holds up to a closer look. No rushed coats, no shortcuts on prep.</p>
      <div class="hero-ctas">
        <a href="#contact" class="btn-primary">
          Get your free estimate
          <svg viewBox="0 0 16 16" fill="none"><path d="M3 8H13M13 8L9 4M13 8L9 12" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </a>
        <a href="#work" class="btn-ghost">See our work</a>
      </div>
      <div class="hero-trust">
        <div class="stat"><b>12 yrs</b><span>In Business</span></div>
        <div class="stat"><b>740+</b><span>Homes Painted</span></div>
        <div class="stat"><b>4.9 / 5</b><span>Average Rating</span></div>
        <div class="stat"><b>5 yr</b><span>Workmanship Warranty</span></div>
      </div>
    </div>

    <div class="swatch-deck" aria-hidden="true">
      <div class="chip c1">
        <div class="chip-dot"></div>
        <div><span class="code">SP-014</span><div class="name">Heritage Sage</div></div>
      </div>
      <div class="chip c2">
        <div class="chip-dot"></div>
        <div><span class="code">SP-027</span><div class="name">Brushed Brass</div></div>
      </div>
      <div class="chip c3">
        <div class="chip-dot"></div>
        <div><span class="code">SP-002</span><div class="name">Ink Charcoal</div></div>
      </div>
    </div>
  </div>
</section>

<div class="strip" aria-hidden="true">
  <div style="background:#3F5A47"></div>
  <div style="background:#C9A24B"></div>
  <div style="background:#14241B"></div>
  <div style="background:#DCD2BC"></div>
  <div style="background:#5C7A66"></div>
  <div style="background:#A9803A"></div>
</div>

<section class="services" id="services">
  <div class="wrap">
    <div class="section-head reveal">
      <h2>Every job, prepped and painted like it's our own house.</h2>
      <p>Pick a service or bundle them — every estimate is written out clearly before we pick up a brush.</p>
    </div>
    <div class="svc-grid">

      <div class="svc-card reveal" style="--swatch-color:#3F5A47">
        <span class="code">SP-01</span>
        <svg class="svc-icon" viewBox="0 0 34 34"><path d="M7 27L23 11M23 11L20 6L28 8L26 16L23 11Z"/><path d="M7 27C5 29 5 31 7 31C9 31 11 29 9 27"/></svg>
        <h3>Interior Painting</h3>
        <p>Walls, ceilings, trim and cabinetry — smooth, durable finishes with clean lines at every edge.</p>
      </div>

      <div class="svc-card reveal" style="--swatch-color:#C9A24B">
        <span class="code">SP-02</span>
        <svg class="svc-icon" viewBox="0 0 34 34"><path d="M5 18L17 6L29 18"/><path d="M9 16V29H25V16"/><path d="M14 29V21H20V29"/></svg>
        <h3>Exterior Painting</h3>
        <p>Siding, brick, stucco and trim, painted with coatings built to handle weather and time.</p>
      </div>

      <div class="svc-card reveal" style="--swatch-color:#14241B">
        <span class="code">SP-03</span>
        <svg class="svc-icon" viewBox="0 0 34 34"><rect x="6" y="6" width="22" height="22" rx="2"/><path d="M6 22L13 15L19 21L28 12"/></svg>
        <h3>Color Consultation</h3>
        <p>One-on-one guidance to choose a palette that suits your light, your rooms, and your taste.</p>
      </div>

      <div class="svc-card reveal" style="--swatch-color:#A9803A">
        <span class="code">SP-04</span>
        <svg class="svc-icon" viewBox="0 0 34 34"><path d="M6 28C6 28 10 16 17 16C24 16 28 28 28 28"/><circle cx="17" cy="9" r="4"/></svg>
        <h3>Fence &amp; Deck Staining</h3>
        <p>Sanded, sealed and stained to protect the wood and bring back its original character.</p>
      </div>

      <div class="svc-card reveal" style="--swatch-color:#5C7A66">
        <span class="code">SP-05</span>
        <svg class="svc-icon" viewBox="0 0 34 34"><path d="M8 6H26V26H8V6Z"/><path d="M8 13H26"/><path d="M14 6V26"/></svg>
        <h3>Wallpaper Removal</h3>
        <p>Old paper stripped cleanly, walls patched and primed so the new coat goes on flawless.</p>
      </div>

      <div class="svc-card reveal" style="--swatch-color:#C9A24B">
        <span class="code">SP-06</span>
        <svg class="svc-icon" viewBox="0 0 34 34"><path d="M9 25L25 9"/><path d="M14 9H25V20"/></svg>
        <h3>Drywall &amp; Patch Repair</h3>
        <p>Holes, cracks and water stains repaired and blended invisibly before any paint goes on.</p>
      </div>

      <div class="svc-card reveal" style="--swatch-color:#3F5A47">
        <span class="code">SP-07</span>
        <svg class="svc-icon" viewBox="0 0 34 34"><path d="M17 4V30"/><path d="M9 11H25"/><path d="M9 23H25"/></svg>
        <h3>Cabinet Refinishing</h3>
        <p>Kitchen and bath cabinetry sprayed for a factory-smooth, lasting finish.</p>
      </div>

      <div class="svc-card reveal" style="--swatch-color:#14241B">
        <span class="code">SP-08</span>
        <svg class="svc-icon" viewBox="0 0 34 34"><path d="M6 17C6 17 10 9 17 9C24 9 28 17 28 17C28 17 24 25 17 25C10 25 6 17 6 17Z"/><circle cx="17" cy="17" r="3.4"/></svg>
        <h3>Commercial Painting</h3>
        <p>Offices, retail and multi-unit properties painted on a schedule that respects your hours.</p>
      </div>

    </div>
  </div>
</section>

<section class="process" id="process">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow" style="margin-bottom:14px; display:inline-flex;">How We Work</span>
    </div>
    <div class="process-grid">
      <div class="process-list reveal">
        <div class="pstep">
          <span class="pnum">01</span>
          <div><h3>Walkthrough &amp; Estimate</h3><p>We inspect the space in person, talk through finishes and colors, and send a written estimate within 48 hours.</p></div>
        </div>
        <div class="pstep">
          <span class="pnum">02</span>
          <div><h3>Prep &amp; Protection</h3><p>Furniture covered, surfaces sanded and patched, edges taped — the unglamorous work that makes the finish last.</p></div>
        </div>
        <div class="pstep">
          <span class="pnum">03</span>
          <div><h3>Painting</h3><p>Two coats minimum, applied by hand-picked crews who treat your home like one they'd want to come back to.</p></div>
        </div>
        <div class="pstep">
          <span class="pnum">04</span>
          <div><h3>Walkthrough &amp; Sign-Off</h3><p>We walk every room with you before we call it done, and stand behind it with a 5-year warranty.</p></div>
        </div>
      </div>

      <div class="process-visual reveal">
        <img src="https://images.unsplash.com/photo-1562259949-e8e7689d7828?w=900&q=80" alt="Painter applying paint to an interior wall with a roller" loading="lazy">
        <div class="wash"></div>
        <div class="caption">
          <span class="eyebrow">Signature Standard</span>
          <p>Every coat inspected before the next one goes on.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="compare-section" id="work">
  <div class="wrap">
    <div class="section-head reveal">
      <div>
        <span class="eyebrow">Before &amp; After</span>
        <h2 style="margin-top:14px;">Drag the line. See the difference.</h2>
      </div>
      <p>One coat of attention to detail changes everything.</p>
    </div>

    <div class="ba-wrap reveal" id="baSlider">
      <img class="ba-after" src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?w=1200&q=80" alt="Freshly painted bright living room, after">
      <div class="ba-before-clip" id="baClip">
        <img src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?w=1200&q=80" alt="Worn outdated living room, before">
      </div>
      <span class="ba-tag before">Before</span>
      <span class="ba-tag after">After</span>
      <div class="ba-handle" id="baHandle">
        <div class="ba-grip">
          <svg viewBox="0 0 18 18"><path d="M6 4L2 9L6 14M12 4L16 9L12 14"/></svg>
        </div>
      </div>
    </div>
    <p class="ba-hint">← drag to compare →</p>
  </div>
</section>

<section class="testimonials" id="reviews">
  <div class="wrap">
    <div class="section-head reveal">
      <h2>What homeowners say after the last coat dries.</h2>
      <p>Real words from real walls, decks, and front doors.</p>
    </div>
    <div class="t-grid">

      <div class="t-card reveal">
        <span class="quote-mark">“</span>
        <p class="body">They prepped like it was their own home — patched every nail hole, taped every edge. The living room looks like a different house.</p>
        <div class="t-foot">
          <div class="who"><b>Jonathan</b><span>Canada, Brampton</span></div>
          <div class="swab" style="background:#3F5A47"></div>
        </div>
      </div>

      <div class="t-card reveal">
        <span class="quote-mark">“</span>
        <p class="body">Exterior held up through two monsoons without a single bubble or peel. Worth every rupee, and the crew cleaned up better than they found it.</p>
        <div class="t-foot">
          <div class="who"><b>Arjun Mehta</b><span>Gurgaon, NCR</span></div>
          <div class="swab" style="background:#C9A24B"></div>
        </div>
      </div>

      <div class="t-card reveal">
        <span class="quote-mark">“</span>
        <p class="body">The color consult alone was worth booking them. They talked me out of a shade that would've clashed with my floor — and they were right.</p>
        <div class="t-foot">
          <div class="who"><b>Lisa</b><span>Canada, Montreal</span></div>
          <div class="swab" style="background:#14241B"></div>
        </div>
      </div>

    </div>
  </div>
</section>

<section class="cta-band" id="contact">
  <div class="wrap">
    <span class="eyebrow" style="justify-content:center;">Ready When You Are</span>
    <h2 style="margin-top:18px;">Let's give your home a finish worth signing.</h2>
    <p class="lede">Estimates are free, written, and usually in your inbox within two days.</p>
    <a href="mailto:abcd1234@gmail.com" class="btn-primary">
      Call +91 8098-XXXXXX
      <svg viewBox="0 0 16 16" fill="none"><path d="M3 8H13M13 8L9 4M13 8L9 12" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
    </a>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="foot-grid">
      <div>
        <div class="foot-logo">
          <svg class="mark" viewBox="0 0 40 40" fill="none" width="28" height="28">
            <path d="M6 30 C10 10, 14 32, 18 14 C22 28, 26 8, 30 26 C32 30, 34 24, 36 22" stroke-width="7" stroke="currentColor" fill="none" stroke-linecap="round"/>
          </svg>
          Signature Paints
        </div>
        <p class="foot-about">Residential and commercial painting, finished the way a craftsman signs their best work. Licensed, insured, and backed by a 5-year warranty on every job.</p>
      </div>
      <div class="foot-col">
        <h4>Company</h4>
        <a href="#services">Services</a>
        <a href="#process">Our Process</a>
        <a href="#work">Our Work</a>
        <a href="#reviews">Reviews</a>
      </div>
      <div class="foot-col">
        <h4>Contact</h4>
        <p>abcd1234@gmail.com</p>
        <p>+91 8098-XXXXXX</p>
        <p>Mon–Sat, 9am–7pm</p>
      </div>
      <div class="foot-col">
        <h4>Service Area</h4>
        <p>Delhi NCR</p>
        <p>Gurgaon</p>
        <p>Noida</p>
        <p>Canada</p>
      </div>
    </div>
    <div class="foot-bottom">
      <span>© 2026 Signature Paints. All rights reserved.</span>
      <span>Licensed &amp; Insured</span>
    </div>
  </div>
</footer>

<script>
  // mobile nav
  const navtoggle = document.getElementById('navtoggle');
  const navlinks = document.getElementById('navlinks');
  navtoggle.addEventListener('click', () => {
    const open = navlinks.classList.toggle('open');
    navtoggle.classList.toggle('open');
    navtoggle.setAttribute('aria-expanded', open);
  });
  navlinks.querySelectorAll('a').forEach(a => a.addEventListener('click', () => {
    navlinks.classList.remove('open');
    navtoggle.classList.remove('open');
  }));

  // scroll reveal
  const revealEls = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible');
        io.unobserve(entry.target);
      }
    });
  }, { threshold: 0.15 });
  revealEls.forEach(el => io.observe(el));

  // before/after slider
  const baWrap = document.getElementById('baSlider');
  const baClip = document.getElementById('baClip');
  const baHandle = document.getElementById('baHandle');
  let dragging = false;

  function setPos(clientX){
    const rect = baWrap.getBoundingClientRect();
    let pct = ((clientX - rect.left) / rect.width) * 100;
    pct = Math.max(0, Math.min(100, pct));
    baClip.style.width = pct + '%';
    baHandle.style.left = pct + '%';
  }

  baWrap.addEventListener('pointerdown', (e) => { dragging = true; setPos(e.clientX); });
  window.addEventListener('pointermove', (e) => { if(dragging) setPos(e.clientX); });
  window.addEventListener('pointerup', () => dragging = false);
  baWrap.addEventListener('touchstart', (e) => setPos(e.touches[0].clientX));
  baWrap.addEventListener('touchmove', (e) => setPos(e.touches[0].clientX));

  // header bg shift on scroll
  const header = document.querySelector('header');
  window.addEventListener('scroll', () => {
    if(window.scrollY > 20){
      header.style.boxShadow = '0 4px 24px -12px rgba(20,36,27,0.15)';
    } else {
      header.style.boxShadow = 'none';
    }
  });
</script>

</body>
</html>
