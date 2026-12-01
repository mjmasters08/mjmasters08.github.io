<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
        <title>Your Name — Lighting Design</title>
        <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Jost:wght@400;500&family=Figtree:wght@300;400;600&display=swap">
        <style>
            :root {
                --bg: #f6f2ea;
                --fg: #1b1814;
                --mut: #6b645a;
                --card: #ffffff;
                --line: #ddd5c6;
                --accent: #b8741a;
                box-sizing: border-box;
                padding-top: env(safe-area-inset-top,0px);
                padding-bottom: env(safe-area-inset-bottom,0px)
            }

            @media (prefers-color-scheme: dark) {
                :root:not([data-theme="light"]) {
                    --bg:#0b0a0e;
                    --fg: #f3ede2;
                    --mut: #9a9387;
                    --card: #15131a;
                    --line: #2a2630;
                    --accent: #ffc15e
                }
            }

            :root[data-theme="dark"] {
                --bg: #0b0a0e;
                --fg: #f3ede2;
                --mut: #9a9387;
                --card: #15131a;
                --line: #2a2630;
                --accent: #ffc15e
            }

            html {
                scroll-behavior: smooth;
                scroll-padding-top: 70px;
                height: 100%
            }

            * {
                box-sizing: border-box
            }

            body {
                margin: 0;
                background: var(--bg);
                color: var(--fg);
                font-family: "Proxima Nova",Figtree,system-ui,sans-serif;
                font-weight: 300;
                line-height: 1.6;
                overflow-x: hidden
            }

            h1,h2,h3 {
                font-family: "Futura PT",Futura,Jost,"Century Gothic",sans-serif;
                font-weight: 500;
                letter-spacing: .06em;
                text-transform: uppercase;
                margin: 0
            }

            a {
                color: inherit
            }

            nav {
                position: fixed;
                top: 0;
                left: 0;
                right: 0;
                z-index: 20;
                display: flex;
                justify-content: space-between;
                align-items: center;
                padding: calc(14px + env(safe-area-inset-top,0px)) 5vw 14px;
                background: linear-gradient(#0b0a0eee,#0b0a0e00);
                color: #f3ede2
            }

            nav b {
                font-family: "Futura PT",Futura,Jost,"Century Gothic",sans-serif;
                font-size: 1.3rem;
                font-weight: 500;
                letter-spacing: .12em
            }

            nav div a {
                margin-left: 22px;
                text-decoration: none;
                font-size: .8rem;
                letter-spacing: .15em;
                text-transform: uppercase;
                opacity: .8
            }

            nav div a:hover {
                opacity: 1;
                color: #ffc15e
            }

            #hero {
                position: relative;
                min-height: 100vh;
                display: grid;
                place-items: center;
                text-align: center;
                background: #07060a;
                color: #f3ede2;
                overflow: hidden
            }

            #hero .beam {
                position: absolute;
                top: -10%;
                left: calc(var(--x)*1%);
                width: 36vmin;
                height: 130%;
                background: linear-gradient(rgba(var(--c),.55),transparent 85%);
                clip-path: polygon(46% 0,54% 0,100% 100%,0 100%);
                transform-origin: 50% 0;
                animation: sway var(--d) ease-in-out infinite alternate;
                mix-blend-mode: screen;
                filter: blur(5px)
            }

            @keyframes sway {
                from {
                    transform: rotate(-22deg)
                }

                to {
                    transform: rotate(22deg)
                }
            }

            #hero::after {
                content: "";
                position: absolute;
                inset: 0;
                background: radial-gradient(circle 240px at var(--mx,50%) var(--my,50%),rgba(255,230,170,.22),transparent 70%);
                pointer-events: none
            }

            #hero .in {
                position: relative;
                z-index: 2;
                padding: 0 6vw
            }

            #hero h1 {
                font-size: clamp(2.4rem,9vw,7rem);
                line-height: 1.05;
                letter-spacing: .08em
            }

            #hero h1 span {
                display: inline-block;
                opacity: 0;
                transform: translateY(40px);
                animation: up .9s forwards
            }

            @keyframes up {
                to {
                    opacity: 1;
                    transform: none
                }
            }

            #hero p {
                letter-spacing: .35em;
                text-transform: uppercase;
                font-size: .8rem;
                color: #ffc15e;
                opacity: 0;
                animation: up 1s 1.2s forwards
            }

            .btn {
                display: inline-block;
                margin-top: 28px;
                padding: 12px 28px;
                border: 1px solid #ffc15e;
                color: #ffc15e;
                text-decoration: none;
                letter-spacing: .2em;
                font-size: .75rem;
                text-transform: uppercase;
                transition: .3s;
                cursor: pointer;
                background: none;
                font-family: inherit
            }

            .btn:hover {
                background: #ffc15e;
                color: #07060a
            }

            section.s {
                padding: 100px 5vw;
                max-width: 1200px;
                margin: auto
            }

            h2 {
                font-size: clamp(1.9rem,5vw,3.4rem);
                margin-bottom: 10px
            }

            .lead {
                color: var(--mut);
                max-width: 560px;
                margin: 0 0 36px
            }

            .rv {
                opacity: 0;
                transform: translateY(34px);
                transition: opacity .8s,transform .8s
            }

            .rv.on {
                opacity: 1;
                transform: none
            }

            .chips {
                display: flex;
                gap: 10px;
                flex-wrap: wrap;
                margin-bottom: 28px
            }

            .chip {
                border: 1px solid var(--line);
                background: none;
                color: var(--fg);
                padding: 7px 18px;
                border-radius: 99px;
                cursor: pointer;
                font: inherit;
                font-size: .8rem
            }

            .chip.on {
                background: var(--accent);
                color: #0b0a0e;
                border-color: var(--accent)
            }

            #grid {
                display: grid;
                grid-template-columns: repeat(auto-fill,minmax(260px,1fr));
                gap: 20px
            }

            .card {
                position: relative;
                background: var(--card);
                border: 1px solid var(--line);
                cursor: pointer;
                overflow: hidden;
                transition: transform .4s,opacity .4s
            }

            .card:hover {
                transform: translateY(-6px)
            }

            .card .art {
                height: 200px;
                position: relative;
                overflow: hidden
            }

            .card .art::after {
                content: "";
                position: absolute;
                top: 0;
                left: -60%;
                width: 40%;
                height: 100%;
                background: linear-gradient(90deg,transparent,rgba(255,255,255,.35),transparent);
                transform: skewX(-20deg);
                transition: left .8s
            }

            .card:hover .art::after {
                left: 130%
            }

            .card .t {
                padding: 16px 18px
            }

            .card h3 {
                font-size: 1.25rem
            }

            .card small {
                color: var(--mut);
                letter-spacing: .1em;
                text-transform: uppercase;
                font-size: .68rem
            }

            .hide {
                display: none
            }

            #board {
                background: #07060a;
                color: #f3ede2;
                max-width: none;
                padding: 90px 5vw
            }

            #board .w {
                max-width: 1100px;
                margin: auto
            }

            .dk {
                display: grid;
                grid-template-columns: 1.4fr 1fr;
                gap: 30px;
                align-items: center
            }

            #stage {
                height: 340px;
                position: relative;
                overflow: hidden;
                border: 1px solid #2a2630;
                background: radial-gradient(ellipse 70% 90% at 50% 0,rgba(var(--r),var(--g),var(--b),var(--i)),transparent 80%),#0d0c11;
                transition: background .1s
            }

            #stage svg {
                position: absolute;
                bottom: 0;
                left: 0;
                width: 100%;
                height: 60%
            }

            .cs {
                display: flex;
                flex-direction: column;
                gap: 14px
            }

            .cl {
                max-height: 300px;
                overflow: auto;
                border: 1px solid #2a2630
            }

            .cue {
                display: grid;
                grid-template-columns: 70px 1fr auto;
                gap: 10px;
                padding: 10px 12px;
                border-bottom: 1px solid #2a2630;
                font-size: .85rem;
                color: #9a9387;
                transition: .3s
            }

            .cue b {
                font-family: "Futura PT",Futura,Jost,sans-serif;
                font-weight: 500;
                letter-spacing: .1em;
                color: #ffc15e
            }

            .cue em {
                font-style: normal;
                font-size: .7rem
            }

            .cue.on {
                background: #ffc15e22;
                color: #f3ede2
            }

            .cue.done {
                opacity: .45
            }

            .cr {
                display: flex;
                align-items: center;
                gap: 16px;
                flex-wrap: wrap
            }

            .cr .btn {
                margin: 0;
                padding: 16px 46px;
                font-size: 1.1rem
            }

            #cn {
                font-size: .75rem;
                letter-spacing: .15em;
                text-transform: uppercase;
                color: #9a9387
            }

            .ctl label {
                display: flex;
                justify-content: space-between;
                font-size: .75rem;
                letter-spacing: .15em;
                text-transform: uppercase;
                margin-top: 14px
            }

            .ctl input {
                width: 100%;
                accent-color: #ffc15e
            }

            .pre {
                display: flex;
                gap: 8px;
                flex-wrap: wrap;
                margin-top: 18px
            }

            .pre .chip {
                color: #f3ede2;
                border-color: #3a3540
            }

            .stats {
                display: grid;
                grid-template-columns: repeat(auto-fit,minmax(140px,1fr));
                gap: 20px;
                margin-top: 40px;
                text-align: center
            }

            .stats b {
                display: block;
                font-family: "Futura PT",Futura,Jost,"Century Gothic",sans-serif;
                font-size: 3rem;
                color: var(--accent);
                font-weight: 500
            }

            .about {
                display: grid;
                grid-template-columns: 1fr 1fr;
                gap: 40px
            }

            .about>div:first-child {
                aspect-ratio: 4/5;
                background: linear-gradient(160deg,#2a1f3d,#b8741a);
                display: grid;
                place-items: center;
                color: #f3ede2;
                font-size: .8rem;
                letter-spacing: .2em;
                text-transform: uppercase
            }

            footer {
                text-align: center;
                padding: 70px 5vw 50px;
                border-top: 1px solid var(--line)
            }

            footer a.big {
                font-family: "Futura PT",Futura,Jost,"Century Gothic",sans-serif;
                letter-spacing: .04em;
                font-size: clamp(1.5rem,4.5vw,2.8rem);
                text-decoration: none;
                color: var(--accent)
            }

            #modal {
                position: fixed;
                inset: 0;
                z-index: 50;
                background: #000c;
                display: none;
                place-items: center;
                padding: 20px;
                backdrop-filter: blur(6px)
            }

            #modal.open {
                display: grid
            }

            #modal .box {
                background: var(--card);
                max-width: 560px;
                width: 100%;
                max-height: 90vh;
                overflow: auto;
                animation: up .4s
            }

            #modal .art {
                height: 220px
            }

            #modal .b {
                padding: 24px
            }

            #modal dl {
                display: grid;
                grid-template-columns: auto 1fr;
                gap: 6px 18px;
                font-size: .9rem
            }

            #modal dt {
                color: var(--mut)
            }

            #modal dd {
                margin: 0
            }

            #detail {
                position: fixed;
                inset: 0;
                z-index: 60;
                background: var(--bg);
                color: var(--fg);
                overflow: auto;
                display: none;
                padding: calc(16px + env(safe-area-inset-top,0px)) 5vw 60px
            }

            #detail.open {
                display: block;
                animation: up .5s
            }

            #detail .dw {
                max-width: 1100px;
                margin: 30px auto
            }

            #back {
                position: sticky;
                top: 0;
                margin: 0;
                background: var(--bg);
                color: var(--accent);
                border-color: var(--accent)
            }

            .dhero {
                height: 42vh;
                min-height: 240px;
                display: flex;
                align-items: flex-end;
                padding: 30px;
                color: #f3ede2;
                margin-bottom: 24px
            }

            .dhero h2 {
                font-size: clamp(1.9rem,6vw,3.8rem);
                line-height: 1.05
            }

            .dhero small {
                letter-spacing: .2em;
                text-transform: uppercase;
                font-size: .7rem;
                color: #ffc15e
            }

            .meta {
                display: grid;
                grid-template-columns: auto 1fr;
                gap: 4px 20px;
                font-size: .9rem;
                margin: 0 0 20px
            }

            .meta dt {
                color: var(--mut)
            }

            .meta dd {
                margin: 0
            }

            .gal {
                display: grid;
                grid-template-columns: repeat(auto-fill,minmax(220px,1fr));
                grid-auto-rows: 150px;
                gap: 12px;
                grid-auto-flow: dense
            }

            .ph {
                position: relative;
                cursor: zoom-in;
                opacity: 0;
                animation: up .7s forwards;
                overflow: hidden;
                transition: transform .4s
            }

            .ph:hover {
                transform: scale(1.02)
            }

            .ph:nth-child(4n+1) {
                grid-row: span 2
            }

            .ph:nth-child(5n+2) {
                grid-column: span 2
            }

            .ph span {
                position: absolute;
                left: 10px;
                bottom: 8px;
                font-size: .65rem;
                letter-spacing: .12em;
                text-transform: uppercase;
                color: #f3ede2cc
            }

            #lb {
                position: fixed;
                inset: 0;
                z-index: 70;
                background: #000e;
                display: none;
                place-content: center;
                justify-items: center;
                padding: 20px;
                cursor: zoom-out;
                color: #f3ede2;
                text-align: center
            }

            #lb.open {
                display: grid
            }

            .lbi {
                width: min(90vw,900px);
                height: 70vh
            }

            @media(max-width: 760px) {
                .dk,.about {
                    grid-template-columns:1fr
                }

                nav div a {
                    margin-left: 12px;
                    font-size: .65rem
                }
            }

            @media(prefers-reduced-motion:reduce) {
                * {
                    animation-duration: .01s!important;
                    transition: none!important
                }
            }
        </style>
    </head>
    <body>
        <nav>
            <b>YN</b>
            <div>
                <a href="#work">Lighting Design</a>
                <a href="#board">Call the Show</a>
                <a href="#about">About</a>
                <a href="#contact">Contact</a>
            </div>
        </nav>
        <header id="hero">
            <div class="beam" style="--x:8;--c:255,200,120;--d:6s"></div>
            <div class="beam" style="--x:30;--c:120,170,255;--d:8s"></div>
            <div class="beam" style="--x:52;--c:255,120,160;--d:7s"></div>
            <div class="beam" style="--x:72;--c:170,255,190;--d:9s"></div>
            <div class="in">
                <h1 id="name"></h1>
                <p>Lighting Designer · Theatre · Dance · Opera</p>
                <a class="btn" href="#work">Enter the Stage</a>
            </div>
        </header>
        <section class="s" id="work">
            <h2 class="rv">Lighting Design</h2>
            <p class="lead rv">Productions I’ve lit. Pick a tab, then open any production for its full photo gallery.</p>
            <div class="chips rv" id="chips"></div>
            <div id="grid"></div>
        </section>
        <section class="s" id="board" style="max-width:none">
            <div class="w">
                <h2 class="rv">Call the Show</h2>
                <p class="lead rv" style="color:#9a9387">You’re the stage manager. Press GO (or the space bar) to call each cue and watch the lighting change.</p>
                <div class="dk rv">
                    <div id="stage">
                        <svg viewBox="0 0 400 200" preserveAspectRatio="xMidYMax meet">
                            <g fill="#000" opacity=".92">
                                <circle cx="200" cy="80" r="14"/>
                                <path d="M180 200 L186 98 Q200 90 214 98 L220 200Z"/>
                                <path d="M60 200 L60 120 L75 120 L75 200Z M330 200 L330 90 L345 90 L345 200Z"/>
                            </g>
                        </svg>
                    </div>
                    <div class="cs">
                        <div class="cl" id="cl"></div>
                        <div class="cr">
                            <button class="btn" id="go">GO</button>
                            <span id="cn"></span>
                        </div>
                    </div>
                </div>
            </div>
        </section>
        <section class="s" id="about">
            <div class="about">
                <div class="rv">Portrait</div>
                <div class="rv">
                    <h2>About</h2>
                    <p class="lead">Replace this with your story: how you found lighting, your training, the kind of stories you love to tell with light, and the venues and companies you’ve worked with.</p>
                    <p style="color:var(--mut)">I design with light as a storyteller: shaping time, mood and focus so the audience feels the scene before they understand it.</p>
                    <div class="stats">
                        <div>
                            <b data-n="40">0</b>Productions
                        </div>
                        <div>
                            <b data-n="12">0</b>Venues
                        </div>
                        <div>
                            <b data-n="6">0</b>Years
                        </div>
                    </div>
                </div>
            </div>
        </section>
        <footer id="contact">
            <p style="color:var(--mut);letter-spacing:.2em;text-transform:uppercase;font-size:.75rem">Let’s light something</p>
            <a class="big" href="mailto:you@example.com">you@example.com</a>
            <p style="color:var(--mut);font-size:.8rem;margin-top:30px">
                © <span id="yr"></span> Your Name · Lighting Design
            </p>
        </footer>
        <div id="detail">
            <button class="btn" id="back">← Back to Lighting Design</button>
            <div class="dw" id="dc"></div>
        </div>
        <div id="lb"></div>
        <script>
            const NAME = "Your Name";
            const WORKS = [{
                t: "Midsummer Night’s Dream",
                c: "Proscenium Theatre",
                y: 2025,
                v: "University Playhouse",
                r: "Lighting Designer",
                n: "Moonlit forest built from layered blue and amber washes, with slow cross-fades marking the lovers’ confusion.",
                g: ["#1b2a5c", "#4fd1a5"]
            }, {
                t: "Swan Lake (Reimagined)",
                c: "Dance",
                y: 2025,
                v: "Civic Dance Hall",
                r: "Lighting Designer",
                n: "Hard side light to sculpt the dancers, with a single cold top-light for the final act.",
                g: ["#0d1b3a", "#9ed0ff"]
            }, {
                t: "La Bohème",
                c: "Proscenium Theatre",
                y: 2024,
                v: "Grand Opera House",
                r: "Assistant LD",
                n: "Warm practical-driven garret scenes against a harsh winter exterior.",
                g: ["#5c2a1b", "#ffc15e"]
            }, {
                t: "The Glass Menagerie",
                c: "Black Box Theatre",
                y: 2024,
                v: "Underground Studio",
                r: "Lighting Designer",
                n: "Intimate memory-play lighting with soft practicals and delicate candlelit shifts.",
                g: ["#3d1052", "#ff4f9a"]
            }, {
                t: "Macbeth",
                c: "Black Box Theatre",
                y: 2023,
                v: "Studio Black Box",
                r: "Lighting Designer",
                n: "Single-source blood-red isolation and flickering candle gobos.",
                g: ["#3a0a0a", "#e0402a"]
            }, {
                t: "Urban Pulse",
                c: "Dance",
                y: 2023,
                v: "Warehouse Space",
                r: "Lighting Designer",
                n: "LED strip architecture and rhythmic chases in an unconventional venue.",
                g: ["#0a2f2f", "#6bffd8"]
            }, {
                t: "Echoes Tour Opening Night",
                c: "Misc.",
                y: 2024,
                v: "Riverside Arena",
                r: "Programmer / Operator",
                n: "Cue-heavy concert with 600+ cues timed to timecode.",
                g: ["#3d1052", "#ff4f9a"]
            }];
            // hero title
            const nm = document.getElementById('name');
            [...NAME].forEach( (ch, i) => {
                const s = document.createElement('span');
                s.textContent = ch === ' ' ? '\u00A0' : ch;
                s.style.animationDelay = (.2 + i * .07) + 's';
                nm.appendChild(s)
            }
            );
            document.getElementById('yr').textContent = new Date().getFullYear();
            // cursor spotlight
            const hero = document.getElementById('hero');
            hero.addEventListener('pointermove', e => {
                const r = hero.getBoundingClientRect();
                hero.style.setProperty('--mx', (e.clientX - r.left) + 'px');
                hero.style.setProperty('--my', (e.clientY - r.top) + 'px')
            }
            );
            // work grid
            const grid = document.getElementById('grid')
              , chips = document.getElementById('chips');
            const cats = ['Selected Work', 'Proscenium Theatre', 'Black Box Theatre', 'Dance', 'Misc.'];
            cats.forEach( (c, i) => {
                const b = document.createElement('button');
                b.className = 'chip' + (i ? '' : ' on');
                b.textContent = c;
                b.onclick = () => {
                    chips.querySelectorAll('.chip').forEach(x => x.classList.remove('on'));
                    b.classList.add('on');
                    grid.querySelectorAll('.card').forEach(k => k.classList.toggle('hide', c !== 'Selected Work' && k.dataset.c !== c))
                }
                ;
                chips.appendChild(b)
            }
            );
            WORKS.forEach( (w, i) => {
                const d = document.createElement('div');
                d.className = 'card rv';
                d.dataset.c = w.c;
                d.style.transitionDelay = (i % 3) * .1 + 's';
                d.innerHTML = `<div class="art" style="background:radial-gradient(ellipse at 50% 0,${w.g[1]}cc,transparent 70%),${w.g[0]}"></div><div class="t"><small>${w.c} · ${w.y}</small><h3>${w.t}</h3></div>`;
                d.onclick = () => {
                    location.hash = 'show-' + i
                }
                ;
                grid.appendChild(d)
            }
            );
            // project detail page (hash route #show-N)
            const D = document.getElementById('detail')
              , DC = document.getElementById('dc')
              , LB = document.getElementById('lb');
            const CAP = ['Wide of the stage', 'Opening look', 'Key scene', 'Detail: practicals', 'Transition cue', 'Backstage focus', 'Climactic moment', 'Side-light study', 'Curtain call', 'Plot detail'];
            const tile = (w, k) => `radial-gradient(ellipse at ${(k * 37) % 100}% ${(k * 23) % 60}%,${w.g[1]}${k % 2 ? 'cc' : '99'},transparent 65%),linear-gradient(${k * 40}deg,transparent 55%,${w.g[1]}33),${w.g[0]}`;
            let cw = null
              , ck = 0;
            function showD(i) {
                const w = WORKS[i];
                cw = w;
                DC.innerHTML = `<div class="dhero" style="background:${tile(w, 0)}"><div><small>${w.c} · ${w.y}</small><h2>${w.t}</h2></div></div><dl class="meta"><dt>Role</dt><dd>${w.r}</dd><dt>Venue</dt><dd>${w.v}</dd><dt>Year</dt><dd>${w.y}</dd></dl><p class="lead">${w.n} Replace this with a longer design statement: the director’s vision, your concept, key cues and challenges.</p><div class="gal">${CAP.map( (c, k) => `<div class="ph" data-k="${k}" style="background:${tile(w, k + 1)};animation-delay:${k * .07}s"><span>${c}</span></div>`).join('')}</div>`;
                D.classList.add('open');
                D.scrollTop = 0;
                document.body.style.overflow = 'hidden';
                DC.querySelectorAll('.ph').forEach(p => p.onclick = () => openLB(+p.dataset.k))
            }
            function hideD() {
                D.classList.remove('open');
                LB.classList.remove('open');
                document.body.style.overflow = ''
            }
            function openLB(k) {
                ck = (k + CAP.length) % CAP.length;
                LB.innerHTML = `<div class="lbi" style="background:${tile(cw, ck + 1)}"></div><p>${CAP[ck]} · ${ck + 1}/${CAP.length}</p>`;
                LB.classList.add('open')
            }
            LB.onclick = () => LB.classList.remove('open');
            document.getElementById('back').onclick = () => {
                location.hash = 'work'
            }
            ;
            function route() {
                const m = location.hash.match(/^#show-(\d+)$/);
                if (m && WORKS[+m[1]])
                    showD(+m[1]);
                else
                    hideD()
            }
            addEventListener('hashchange', route);
            route();
            addEventListener('keydown', e => {
                if (e.key === 'Escape') {
                    if (LB.classList.contains('open'))
                        LB.classList.remove('open');
                    else if (D.classList.contains('open'))
                        location.hash = 'work'
                }
                if (LB.classList.contains('open')) {
                    if (e.key === 'ArrowRight')
                        openLB(ck + 1);
                    if (e.key === 'ArrowLeft')
                        openLB(ck - 1)
                }
            }
            );
            // cue sheet player
            const st = document.getElementById('stage');
            const cur = {
                r: 255,
                g: 200,
                b: 140,
                i: 25
            };
            function paint() {
                for (const k in cur)
                    st.style.setProperty('--' + k, k === 'i' ? cur[k] / 100 : Math.round(cur[k]))
            }
            const CUES = [{
                n: 'LX 1',
                s: 'House to half — curtain warmer on',
                l: [255, 200, 140, 45],
                f: 3
            }, {
                n: 'LX 2',
                s: 'House out. Blackout.',
                l: [0, 0, 0, 0],
                f: 2
            }, {
                n: 'LX 3',
                s: 'Curtain up — dawn through the window',
                l: [255, 170, 110, 55],
                f: 6
            }, {
                n: 'LX 4',
                s: 'Full noon wash as the door opens',
                l: [255, 250, 235, 95],
                f: 2
            }, {
                n: 'LX 5',
                s: 'Sunset — “We should have left by now.”',
                l: [190, 80, 140, 60],
                f: 7
            }, {
                n: 'LX 6',
                s: 'Moonlight, cold and still',
                l: [40, 70, 190, 45],
                f: 4
            }, {
                n: 'LX 7',
                s: 'Storm builds — lightning flashes',
                l: [60, 80, 160, 30],
                f: 3,
                fx: 1
            }, {
                n: 'LX 8',
                s: 'Blackout. End of play.',
                l: [0, 0, 0, 0],
                f: 3
            }];
            const CL = document.getElementById('cl')
              , GO = document.getElementById('go')
              , CN = document.getElementById('cn');
            let ci = -1, tw, vis = false;
            CL.innerHTML = CUES.map(c => `<div class="cue"><b>${c.n}</b><span>${c.s}</span><em>${c.f}s</em></div>`).join('');
            const rows = CL.querySelectorAll('.cue');
            function fade(look, ms, done) {
                cancelAnimationFrame(tw);
                const from = {
                    ...cur
                }
                  , to = {
                    r: look[0],
                    g: look[1],
                    b: look[2],
                    i: look[3]
                };
                let t0 = null;
                const step = ts => {
                    t0 = t0 || ts;
                    const p = Math.min((ts - t0) / ms, 1)
                      , e = p < .5 ? 2 * p * p : 1 - Math.pow(-2 * p + 2, 2) / 2;
                    for (const k in cur)
                        cur[k] = from[k] + (to[k] - from[k]) * e;
                    paint();
                    if (p < 1)
                        tw = requestAnimationFrame(step);
                    else if (done)
                        done()
                }
                ;
                tw = requestAnimationFrame(step)
            }
            function label() {
                GO.textContent = ci >= CUES.length - 1 ? 'RESET' : 'GO';
                CN.textContent = ci >= CUES.length - 1 ? 'End of show' : 'Standby ' + CUES[ci + 1].n
            }
            function go() {
                if (ci >= CUES.length - 1) {
                    ci = -1;
                    rows.forEach(r => r.className = 'cue');
                    CL.scrollTop = 0;
                    fade([255, 200, 140, 25], 800);
                    label();
                    return
                }
                ci++;
                const c = CUES[ci];
                rows.forEach( (r, k) => r.className = 'cue' + (k < ci ? ' done' : k === ci ? ' on' : ''));
                rows[ci].scrollIntoView({
                    block: 'nearest',
                    behavior: 'smooth'
                });
                const main = () => fade(c.l, c.f * 1000);
                if (c.fx) {
                    const W = [235, 242, 255, 100];
                    fade(W, 60, () => fade(c.l, 260, () => fade(W, 60, () => fade(c.l, 1200, main))))
                } else
                    main();
                label()
            }
            GO.onclick = () => {
                go();
                GO.blur()
            }
            ;
            new IntersectionObserver(es => {
                vis = es[0].isIntersecting
            }
            ,{
                threshold: .35
            }).observe(document.getElementById('board'));
            addEventListener('keydown', e => {
                if (e.code === 'Space' && vis && !D.classList.contains('open')) {
                    e.preventDefault();
                    if (!e.repeat)
                        go()
                }
            }
            );
            addEventListener('keyup', e => {
                if (e.code === 'Space' && vis)
                    e.preventDefault()
            }
            );
            paint();
            label();
            // reveal + counters
            const io = new IntersectionObserver(es => es.forEach(e => {
                if (e.isIntersecting) {
                    e.target.classList.add('on');
                    e.target.querySelectorAll('[data-n]').forEach(c => {
                        const n = +c.dataset.n;
                        let s = null;
                        const f = ts => {
                            s = s || ts;
                            const p = Math.min((ts - s) / 1400, 1);
                            c.textContent = Math.round(n * p);
                            if (p < 1)
                                requestAnimationFrame(f)
                        }
                        ;
                        requestAnimationFrame(f)
                    }
                    );
                    io.unobserve(e.target)
                }
            }
            ),{
                threshold: .15
            });
            document.querySelectorAll('.rv').forEach(el => io.observe(el));
        </script>
    </body>
</html>
