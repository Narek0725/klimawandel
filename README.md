<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>1.5°C | Die Grenze</title>
    
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@400;500;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
    
    <style>
        /* --- CSS VARIABLES & THEME --- */
        :root {
            --bg-color: #020817;
            --danger: #ff4438;
            --ice: #38bdf8;
            --hope: #22c55e;
            --text-main: #ffffff;
            --text-muted: rgba(255, 255, 255, 0.6);
            --glass-bg: rgba(255, 255, 255, 0.03);
            --glass-border: rgba(255, 255, 255, 0.08);
            --font-display: 'Bebas Neue', sans-serif;
            --font-data: 'Space Mono', monospace;
            --font-body: 'DM Sans', sans-serif;
        }

        /* --- GLOBAL RESET & BASE --- */
        * { margin: 0; padding: 0; box-sizing: border-box; cursor: none; }
        
        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: var(--font-body);
            overflow-x: hidden;
            transition: background-color 1s ease;
        }

        body.hope-mode {
            --bg-color: #011a0e;
            --danger: #22c55e;
        }

        /* --- NOISE & PARTICLES --- */
        .noise {
            position: fixed; top: 0; left: 0; width: 100vw; height: 100vh;
            pointer-events: none; z-index: 9999; opacity: 0.05; mix-blend-mode: overlay;
            background: url('data:image/svg+xml;utf8,%3Csvg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg"%3E%3Cfilter id="noiseFilter"%3E%3CfeTurbulence type="fractalNoise" baseFrequency="0.65" numOctaves="3" stitchTiles="stitch"/%3E%3C/filter%3E%3Crect width="100%25" height="100%25" filter="url(%23noiseFilter)"/%3E%3C/svg%3E');
        }
        #particles-canvas { position: fixed; top: 0; left: 0; width: 100vw; height: 100vh; z-index: 0; pointer-events: none; }

        /* --- CUSTOM CURSOR --- */
        .cursor {
            position: fixed; top: 0; left: 0; width: 20px; height: 20px;
            background: var(--danger); border-radius: 50%; mix-blend-mode: screen;
            pointer-events: none; z-index: 10000; transform: translate(-50%, -50%);
            transition: width 0.2s, height 0.2s, background 0.3s;
        }
        .cursor.hovering { width: 60px; height: 60px; background: transparent; border: 1px solid var(--text-main); }

        /* --- PRELOADER --- */
        #preloader {
            position: fixed; inset: 0; background: var(--bg-color); z-index: 100000;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
        }
        #preloader h1 { font-family: var(--font-display); font-size: 5rem; letter-spacing: 5px; color: var(--danger); }
        .loading-bar { width: 200px; height: 2px; background: rgba(255,255,255,0.1); margin-top: 20px; overflow: hidden; }
        .loading-progress { width: 0%; height: 100%; background: var(--danger); }

        /* --- TYPOGRAPHY --- */
        h1, h2, h3 { font-family: var(--font-display); text-transform: uppercase; font-weight: normal; }
        .huge-text { font-size: clamp(5rem, 15vw, 15rem); line-height: 0.8; }
        .data-text { font-family: var(--font-data); color: var(--danger); }
        .glass-panel { background: var(--glass-bg); backdrop-filter: blur(12px); border: 1px solid var(--glass-border); border-radius: 16px; padding: 2rem; }

        /* --- SECTIONS --- */
        section { position: relative; width: 100vw; min-height: 100vh; z-index: 1; padding: 5vw; display: flex; flex-direction: column; justify-content: center; }

        /* 1. HERO */
        #hero { overflow: hidden; justify-content: flex-end; padding-bottom: 10vh; }
        #canvas-container { position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: -1; }
        .hero-content { max-width: 800px; }
        .hero-title { color: var(--text-main); margin-bottom: 1rem; }
        .hero-subtitle { font-size: 2rem; color: var(--danger); font-family: var(--font-data); }
        .live-co2 { position: absolute; top: 5vw; right: 5vw; text-align: right; }
        .live-co2 span { display: block; font-size: clamp(3rem, 5vw, 6rem); font-family: var(--font-data); color: var(--danger); }
        .live-co2 p { font-family: var(--font-display); font-size: 1.5rem; color: var(--text-muted); }

        /* 2. DASHBOARD */
        #dashboard h2 { font-size: clamp(3rem, 8vw, 6rem); margin-bottom: 3rem; }
        .dashboard-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; }
        .chart-container { position: relative; height: 250px; width: 100%; }

        /* 3. SIMULATION */
        #simulation { align-items: center; text-align: center; }
        .sim-container { width: 100%; max-width: 1000px; }
        input[type=range] { -webkit-appearance: none; width: 100%; background: transparent; margin: 3rem 0; }
        input[type=range]::-webkit-slider-thumb { -webkit-appearance: none; height: 30px; width: 30px; border-radius: 50%; background: var(--danger); cursor: pointer; margin-top: -14px; box-shadow: 0 0 20px var(--danger); }
        input[type=range]::-webkit-slider-runnable-track { width: 100%; height: 2px; cursor: pointer; background: var(--text-muted); }
        .sim-visual { position: relative; height: 400px; width: 100%; margin-top: 2rem; border-radius: 20px; overflow: hidden; background: #000; display: flex; align-items: center; justify-content: center; }
        #sim-map { width: 80%; height: auto; transition: all 0.5s ease; fill: var(--text-muted); }
        .sim-stats { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; margin-top: 2rem; font-family: var(--font-data); font-size: 1.5rem; }

        /* 4. CAUSES (Horizontal) */
        #causes-wrapper { height: 100vh; display: flex; flex-wrap: nowrap; overflow: hidden; }
        .cause-panel { flex: 0 0 100vw; height: 100vh; display: flex; align-items: center; justify-content: center; padding: 5vw; }
        .cause-card { width: 100%; max-width: 800px; display: flex; gap: 4rem; align-items: center; }
        .cause-icon { font-size: 10rem; line-height: 1; }
        .cause-info h3 { font-size: 4rem; margin-bottom: 1rem; color: var(--danger); }
        .cause-info p { font-size: 1.2rem; line-height: 1.6; color: var(--text-muted); }

        /* 5. CONSEQUENCES */
        #consequences .story-item { min-height: 80vh; display: flex; align-items: center; }
        #consequences .story-item:nth-child(even) { justify-content: flex-end; text-align: right; }
        .story-content { max-width: 600px; }
        .story-number { font-size: 8rem; font-family: var(--font-display); color: var(--danger); opacity: 0.2; position: absolute; z-index: -1; transform: translateY(-30%); }

        /* 6. SOLUTIONS */
        #solutions h2 { font-size: clamp(3rem, 8vw, 6rem); color: var(--hope); }
        .solutions-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 2rem; margin-top: 4rem; }
        @media(max-width: 900px) { .solutions-grid { grid-template-columns: 1fr; } }
        .calculator { margin-top: 5rem; text-align: center; }
        .calc-options { display: flex; justify-content: center; gap: 2rem; margin: 2rem 0; flex-wrap: wrap; }
        .calc-btn { background: transparent; border: 1px solid var(--hope); color: var(--text-main); padding: 1rem 2rem; border-radius: 30px; font-family: var(--font-data); transition: all 0.3s; }
        .calc-btn.active { background: var(--hope); color: #000; }
        #impact-result { font-size: 5rem; font-family: var(--font-data); color: var(--hope); text-shadow: 0 0 20px rgba(34,197,94,0.5); }

        /* 7. CTA */
        #cta { text-align: center; align-items: center; background: radial-gradient(circle at center, rgba(255,68,56,0.1) 0%, transparent 70%); }
        .clock { font-size: clamp(3rem, 10vw, 8rem); font-family: var(--font-data); color: var(--danger); margin: 3rem 0; letter-spacing: -2px; }
        .btn-group { display: flex; gap: 2rem; justify-content: center; }
        .btn { padding: 1.5rem 3rem; font-family: var(--font-display); font-size: 1.5rem; text-decoration: none; border-radius: 4px; transition: transform 0.3s; }
        .btn-primary { background: var(--danger); color: white; }
        .btn-outline { background: transparent; border: 2px solid var(--text-main); color: var(--text-main); }
        .btn:hover { transform: translateY(-5px); }
    </style>
</head>
<body>

    <!-- Scripts / Libraries -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdn.jsdelivr.net/gh/studio-freight/lenis@1.0.29/bundled/lenis.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/countup.js/2.0.0/countUp.min.js"></script>

    <!-- UI Elements -->
    <div class="cursor" id="cursor"></div>
    <div class="noise"></div>
    <canvas id="particles-canvas"></canvas>

    <div id="preloader">
        <h1>SYSTEM INIT</h1>
        <div class="loading-bar"><div class="loading-progress" id="load-prog"></div></div>
    </div>

    <!-- MAIN SCROLL CONTAINER -->
    <main id="smooth-wrapper">
        <div id="smooth-content">

            <!-- 1. HERO -->
            <section id="hero">
                <div id="canvas-container"></div>
                <div class="live-co2">
                    <p>ATMOSPHÄRISCHES CO₂</p>
                    <span id="co2-counter">425.00</span>
                    <p style="font-size: 1rem; margin-top: -10px;">PPM (LIVE SCHÄTZUNG)</p>
                </div>
                <div class="hero-content">
                    <h1 class="huge-text hero-title">Die Erde<br>Brennt</h1>
                    <div class="hero-subtitle">1.5°C. Die Grenze. Wir haben sie überschritten.</div>
                </div>
            </section>

            <!-- 2. DASHBOARD -->
            <section id="dashboard">
                <h2>Die Zahlen lügen nicht</h2>
                <div class="dashboard-grid">
                    <div class="glass-panel">
                        <h3 style="margin-bottom: 1rem; color: var(--danger)">Globale Temperatur (°C)</h3>
                        <div class="chart-container"><canvas id="chartTemp"></canvas></div>
                    </div>
                    <div class="glass-panel">
                        <h3 style="margin-bottom: 1rem; color: var(--ice)">Arktisches Eis (Mio km²)</h3>
                        <div class="chart-container"><canvas id="chartIce"></canvas></div>
                    </div>
                    <div class="glass-panel">
                        <h3 style="margin-bottom: 1rem; color: var(--danger)">CO₂ Emissionen (Gt)</h3>
                        <div class="chart-container"><canvas id="chartCO2"></canvas></div>
                    </div>
                    <div class="glass-panel">
                        <h3 style="margin-bottom: 1rem; color: var(--ice)">Meeresspiegel (mm)</h3>
                        <div class="chart-container"><canvas id="chartSea"></canvas></div>
                    </div>
                </div>
            </section>

            <!-- 3. SIMULATION -->
            <section id="simulation">
                <div class="sim-container glass-panel">
                    <h2>Was passiert, wenn...</h2>
                    <p style="font-family: var(--font-data); font-size: 2rem; color: var(--danger); margin-top: 1rem;">
                        +<span id="sim-temp-val">1.5</span> °C Erwärmung
                    </p>
                    <input type="range" id="sim-slider" min="1.0" max="4.0" step="0.1" value="1.5">
                    
                    <div class="sim-visual">
                        <!-- Abstract World Map SVG -->
                        <svg id="sim-map" viewBox="0 0 1000 500" xmlns="http://www.w3.org/2000/svg">
                            <path d="M200,100 Q250,50 300,100 T400,150 T500,100 T600,150 T700,100 T800,200 T700,300 T600,250 T500,350 T400,300 T300,400 T200,350 T100,250 Z" />
                            <path d="M800,300 Q850,250 900,300 T950,400 T850,450 T750,400 Z" opacity="0.7"/>
                            <circle cx="250" cy="150" r="20" fill="var(--danger)" class="hotspot" />
                            <circle cx="650" cy="200" r="15" fill="var(--danger)" class="hotspot" />
                            <circle cx="450" cy="300" r="25" fill="var(--danger)" class="hotspot" />
                        </svg>
                    </div>
                    
                    <div class="sim-stats">
                        <div>Klimaflüchtlinge: <br><span id="sim-refugees" style="color: var(--danger)">250</span> Millionen</div>
                        <div>Artensterben: <br><span id="sim-species" style="color: var(--danger)">14</span>%</div>
                    </div>
                </div>
            </section>

            <!-- 4. CAUSES (Horizontal Scroll) -->
            <section id="causes-section" style="padding: 0;">
                <div id="causes-wrapper">
                    <div class="cause-panel">
                        <div class="cause-card glass-panel">
                            <div class="cause-icon">🏭</div>
                            <div class="cause-info">
                                <h3>Fossile Energie</h3>
                                <p>Kohle, Öl und Gas sind mit über 75% der globalen Treibhausgasemissionen die Haupttreiber der Erderwärmung. Der unersättliche Energiehunger der Industrie zerstört unsere Atmosphäre in Echtzeit.</p>
                            </div>
                        </div>
                    </div>
                    <div class="cause-panel">
                        <div class="cause-card glass-panel">
                            <div class="cause-icon">🚗</div>
                            <div class="cause-info">
                                <h3>Transport</h3>
                                <p>Der globale Verkehrssektor ist fast ausschließlich von fossilen Brennstoffen abhängig. Milliarden von Fahrzeugen pumpen sekündlich giftiges CO₂ in die Luft, die wir atmen.</p>
                            </div>
                        </div>
                    </div>
                    <div class="cause-panel">
                        <div class="cause-card glass-panel">
                            <div class="cause-icon">🥩</div>
                            <div class="cause-info">
                                <h3>Landwirtschaft</h3>
                                <p>Massentierhaltung produziert gigantische Mengen Methan – ein Gas, das über 20 Jahre hinweg 80-mal klimaschädlicher ist als CO₂. Für Weideflächen brennen die Regenwälder.</p>
                            </div>
                        </div>
                    </div>
                    <div class="cause-panel">
                        <div class="cause-card glass-panel">
                            <div class="cause-icon">🪓</div>
                            <div class="cause-info">
                                <h3>Abholzung</h3>
                                <p>Die Lungen der Erde verschwinden. Jede Minute wird Wald in der Größe von 27 Fußballfeldern vernichtet. Ohne Bäume fehlt uns der wichtigste natürliche CO₂-Filter.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 5. CONSEQUENCES -->
            <section id="consequences">
                <div class="story-item">
                    <div class="story-number">01</div>
                    <div class="story-content glass-panel">
                        <h3>Der Ozean erstickt</h3>
                        <p style="margin-top: 1rem; color: var(--text-muted)">Wenn das Wasser wärmer wird, sterben die Korallenriffe. 99% aller Riffe werden bei 2°C Erwärmung aufhören zu existieren. Ein gesamtes Ökosystem bricht zusammen.</p>
                    </div>
                </div>
                <div class="story-item">
                    <div class="story-number">02</div>
                    <div class="story-content glass-panel">
                        <h3>Tödliche Hitze</h3>
                        <p style="margin-top: 1rem; color: var(--text-muted)">Zonen um den Äquator werden unbewohnbar. Die menschliche Physiologie kann bei extremen Kombinationen aus Hitze und Luftfeuchtigkeit nicht überleben. Milliarden müssen fliehen.</p>
                    </div>
                </div>
                <div class="story-item">
                    <div class="story-number">03</div>
                    <div class="story-content glass-panel">
                        <h3>Das Eis bricht</h3>
                        <p style="margin-top: 1rem; color: var(--text-muted)">Gletscher weltweit schmelzen in Rekordgeschwindigkeit. Wenn das Grönlandeis kippt, steigt der Meeresspiegel um 7 Meter. Küstenmetropolen von Miami bis Shanghai werden versinken.</p>
                    </div>
                </div>
            </section>

            <!-- 6. SOLUTIONS -->
            <section id="solutions">
                <h2>Es gibt noch Hoffnung</h2>
                <div class="solutions-grid">
                    <div class="glass-panel" style="border-top: 4px solid var(--hope)">
                        <h3>Erneuerbare</h3>
                        <p style="margin-top: 1rem; color: var(--text-muted)">Solar- und Windenergie sind heute billiger als fossile Brennstoffe. Der Wechsel ist wirtschaftlich und existenziell zwingend.</p>
                    </div>
                    <div class="glass-panel" style="border-top: 4px solid var(--hope)">
                        <h3>Natur basierend</h3>
                        <p style="margin-top: 1rem; color: var(--text-muted)">Wiederaufforstung, Moorschutz und regenerative Landwirtschaft können gigantische Mengen CO₂ aus der Atmosphäre binden.</p>
                    </div>
                    <div class="glass-panel" style="border-top: 4px solid var(--hope)">
                        <h3>Technologie</h3>
                        <p style="margin-top: 1rem; color: var(--text-muted)">Direct Air Capture und smarte Stromnetze helfen uns, die Restemissionen zu managen und Effizienz zu maximieren.</p>
                    </div>
                </div>

                <div class="calculator glass-panel">
                    <h3>Dein Impact Calculator</h3>
                    <div class="calc-options">
                        <button class="calc-btn" data-val="1.5">Kein Fleisch</button>
                        <button class="calc-btn" data-val="2.1">Ökostrom</button>
                        <button class="calc-btn" data-val="2.8">Kein Auto</button>
                        <button class="calc-btn" data-val="1.2">Regional kaufen</button>
                    </div>
                    <p style="font-family: var(--font-data); text-transform: uppercase;">Eingespartes CO₂ pro Jahr (Tonnen):</p>
                    <div id="impact-result">0.0</div>
                </div>
            </section>

            <!-- 7. CTA -->
            <section id="cta">
                <h1 class="huge-text">Zeit läuft ab</h1>
                <p style="font-size: 1.5rem; color: var(--text-muted)">Zeit bis das 1.5°C CO₂-Budget aufgebraucht ist:</p>
                <div class="clock" id="countdown">04 : 312 : 14 : 22 : 59</div>
                <div class="btn-group">
                    <a href="#" class="btn btn-primary hover-trigger">Handle Jetzt</a>
                    <a href="#" class="btn btn-outline hover-trigger">Datenquelle (IPCC)</a>
                </div>
            </section>

        </div>
    </main>

    <script>
        // --- 1. SYSTEM INIT & PRELOADER ---
        document.addEventListener("DOMContentLoaded", () => {
            gsap.registerPlugin(ScrollTrigger);

            // Preloader Animation
            let prog = 0;
            let int = setInterval(() => {
                prog += Math.random() * 20;
                if(prog >= 100) {
                    prog = 100;
                    clearInterval(int);
                    gsap.to("#preloader", { yPercent: -100, duration: 1.2, ease: "power4.inOut", delay: 0.5 });
                    initAnimations();
                }
                document.getElementById('load-prog').style.width = prog + "%";
            }, 100);

            // Custom Cursor
            const cursor = document.getElementById('cursor');
            document.addEventListener('mousemove', e => {
                gsap.to(cursor, { x: e.clientX, y: e.clientY, duration: 0.1, ease: "power2.out" });
            });
            document.querySelectorAll('a, button, input, .hover-trigger').forEach(el => {
                el.addEventListener('mouseenter', () => cursor.classList.add('hovering'));
                el.addEventListener('mouseleave', () => cursor.classList.remove('hovering'));
            });

            // Smooth Scroll (Lenis)
            const lenis = new Lenis({ duration: 1.2, easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)) });
            function raf(time) { lenis.raf(time); requestAnimationFrame(raf); }
            requestAnimationFrame(raf);
            lenis.on('scroll', ScrollTrigger.update);
            gsap.ticker.add((time)=>{ lenis.raf(time * 1000) });
            gsap.ticker.lagSmoothing(0, 0);

            // Global Background Particles
            initParticles();
        });

        function initAnimations() {
            // --- 2. THREE.JS EARTH (Point Cloud) ---
            const canvasContainer = document.getElementById('canvas-container');
            const scene = new THREE.Scene();
            const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
            const renderer = new THREE.WebGLRenderer({ alpha: true, antialias: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            canvasContainer.appendChild(renderer.domElement);

            // Create a procedural sphere of particles
            const geometry = new THREE.BufferGeometry();
            const particlesCount = 4000;
            const posArray = new Float32Array(particlesCount * 3);
            const colorsArray = new Float32Array(particlesCount * 3);
            
            for(let i = 0; i < particlesCount * 3; i+=3) {
                // Sphere math
                const r = 5;
                const theta = 2 * Math.PI * Math.random();
                const phi = Math.acos(2 * Math.random() - 1);
                
                const x = r * Math.sin(phi) * Math.cos(theta);
                const y = r * Math.sin(phi) * Math.sin(theta);
                const z = r * Math.cos(phi);
                
                posArray[i] = x; posArray[i+1] = y; posArray[i+2] = z;

                // Color based on Y position (equator is hotter/redder)
                let temp = 1 - Math.abs(y/r); // 1 at equator, 0 at poles
                colorsArray[i] = 0.2 + temp;       // R
                colorsArray[i+1] = 0.5 - temp*0.4; // G
                colorsArray[i+2] = 1.0 - temp;     // B
            }
            
            geometry.setAttribute('position', new THREE.BufferAttribute(posArray, 3));
            geometry.setAttribute('color', new THREE.BufferAttribute(colorsArray, 3));
            
            const material = new THREE.PointsMaterial({ size: 0.05, vertexColors: true, transparent: true, opacity: 0.8 });
            const earth = new THREE.Points(geometry, material);
            scene.add(earth);
            
            camera.position.z = 12;
            if(window.innerWidth < 768) camera.position.z = 18; // Mobile adjustment
            camera.position.x = 4; // Shift right

            // Animation Loop
            const animateEarth = () => {
                requestAnimationFrame(animateEarth);
                earth.rotation.y += 0.002;
                earth.rotation.x += 0.0005;
                renderer.render(scene, camera);
            }
            animateEarth();

            // Resize handler
            window.addEventListener('resize', () => {
                camera.aspect = window.innerWidth / window.innerHeight;
                camera.updateProjectionMatrix();
                renderer.setSize(window.innerWidth, window.innerHeight);
            });

            // Hero Parallax
            gsap.to(earth.position, {
                y: -5,
                ease: "none",
                scrollTrigger: { trigger: "#hero", start: "top top", end: "bottom top", scrub: true }
            });

            // --- 3. CO2 COUNTER ---
            import('https://cdnjs.cloudflare.com/ajax/libs/countup.js/2.0.0/countUp.min.js').then(() => {
                const co2Count = new countUp.CountUp('co2-counter', 425.12, { decimalPlaces: 2, duration: 4, useEasing: true });
                if (!co2Count.error) co2Count.start();
            });

            // Hero Text Animation
            gsap.from(".hero-title", { y: 100, opacity: 0, duration: 1.5, ease: "power4.out" });
            gsap.from(".hero-subtitle", { y: 50, opacity: 0, duration: 1.5, delay: 0.3, ease: "power4.out" });

            // --- 4. CHART.JS DASHBOARD ---
            Chart.defaults.color = 'rgba(255,255,255,0.6)';
            Chart.defaults.font.family = "'Space Mono', monospace";
            
            const chartOptions = { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } }, scales: { x: { grid: { color: 'rgba(255,255,255,0.05)' } }, y: { grid: { color: 'rgba(255,255,255,0.05)' } } } };

            const initCharts = () => {
                new Chart(document.getElementById('chartTemp'), { type: 'line', data: { labels: ['1850','1900','1950','2000','2023'], datasets: [{ data: [-0.1, -0.2, 0.1, 0.6, 1.4], borderColor: '#ff4438', tension: 0.4, borderWidth: 3 }] }, options: chartOptions });
                new Chart(document.getElementById('chartIce'), { type: 'line', data: { labels: ['1980','1990','2000','2010','2023'], datasets: [{ data: [7.5, 6.8, 6.0, 4.9, 4.2], borderColor: '#38bdf8', backgroundColor: 'rgba(56,189,248,0.2)', fill: true, tension: 0.4 }] }, options: chartOptions });
                new Chart(document.getElementById('chartCO2'), { type: 'line', data: { labels: ['1950','1970','1990','2010','2023'], datasets: [{ data: [5, 15, 22, 33, 37], borderColor: '#ff4438', borderDash: [5, 5], tension: 0.1 }] }, options: chartOptions });
                new Chart(document.getElementById('chartSea'), { type: 'bar', data: { labels: ['1993','2000','2010','2023'], datasets: [{ data: [0, 25, 55, 100], backgroundColor: '#38bdf8' }] }, options: chartOptions });
            };

            ScrollTrigger.create({ trigger: "#dashboard", start: "top 70%", onEnter: () => initCharts(), once: true });
            gsap.from(".dashboard-grid .glass-panel", { y: 50, opacity: 0, duration: 0.8, stagger: 0.2, scrollTrigger: { trigger: "#dashboard", start: "top 70%" } });

            // --- 5. SIMULATION SLIDER ---
            const slider = document.getElementById('sim-slider');
            const tempVal = document.getElementById('sim-temp-val');
            const mapPaths = document.querySelectorAll('#sim-map path');
            const hotspots = document.querySelectorAll('.hotspot');
            const refStat = document.getElementById('sim-refugees');
            const specStat = document.getElementById('sim-species');

            slider.addEventListener('input', (e) => {
                const val = parseFloat(e.target.value);
                tempVal.innerText = val.toFixed(1);
                
                // Change Map Color
                const mapColor = gsap.utils.interpolate("rgba(255,255,255,0.6)", "#ff4438", (val-1)/(4-1));
                mapPaths.forEach(p => p.style.fill = mapColor);
                
                // Hotspots scaling
                hotspots.forEach(h => h.setAttribute('r', val * 15));

                // Stats Update
                refStat.innerText = Math.floor(250 * ((val)/1.5));
                specStat.innerText = Math.floor(14 * ((val)/1.5));
            });

            // --- 6. CAUSES HORIZONTAL SCROLL ---
            const causesWrapper = document.getElementById('causes-wrapper');
            const panels = gsap.utils.toArray('.cause-panel');
            
            gsap.to(panels, {
                xPercent: -100 * (panels.length - 1),
                ease: "none",
                scrollTrigger: {
                    trigger: "#causes-section",
                    pin: true,
                    scrub: 1,
                    snap: 1 / (panels.length - 1),
                    end: () => "+=" + causesWrapper.offsetWidth
                }
            });

            // --- 7. CONSEQUENCES FADE UP ---
            gsap.utils.toArray('.story-item').forEach(item => {
                gsap.from(item.querySelector('.story-content'), {
                    y: 100, opacity: 0, duration: 1,
                    scrollTrigger: { trigger: item, start: "top 70%" }
                });
            });

            // --- 8. SOLUTIONS & THEME SWITCH ---
            ScrollTrigger.create({
                trigger: "#solutions",
                start: "top 50%",
                end: "bottom 50%",
                onEnter: () => document.body.classList.add('hope-mode'),
                onLeaveBack: () => document.body.classList.remove('hope-mode')
            });

            // Calculator Logic
            let totalImpact = 0;
            const impactDisplay = new countUp.CountUp('impact-result', 0, { decimalPlaces: 1, duration: 1.5 });
            
            document.querySelectorAll('.calc-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    this.classList.toggle('active');
                    const val = parseFloat(this.getAttribute('data-val'));
                    if(this.classList.contains('active')) totalImpact += val;
                    else totalImpact -= val;
                    impactDisplay.update(totalImpact);
                });
            });

            // --- 9. CTA CLOCK ---
            // Simulating a countdown from roughly 4 years
            let timeRemaining = 4 * 365 * 24 * 60 * 60; 
            const clockEl = document.getElementById('countdown');
            setInterval(() => {
                timeRemaining--;
                const y = Math.floor(timeRemaining / (365*24*60*60));
                const d = Math.floor((timeRemaining % (365*24*60*60)) / (24*60*60));
                const h = Math.floor((timeRemaining % (24*60*60)) / (60*60));
                const m = Math.floor((timeRemaining % (60*60)) / 60);
                const s = Math.floor(timeRemaining % 60);
                clockEl.innerText = `0${y} : ${d.toString().padStart(3,'0')} : ${h.toString().padStart(2,'0')} : ${m.toString().padStart(2,'0')} : ${s.toString().padStart(2,'0')}`;
            }, 1000);
        }

        // --- BACKGROUND PARTICLES (Lightweight Custom Canvas) ---
        function initParticles() {
            const canvas = document.getElementById('particles-canvas');
            const ctx = canvas.getContext('2d');
            canvas.width = window.innerWidth; canvas.height = window.innerHeight;
            
            const particles = [];
            for(let i=0; i<100; i++) {
                particles.push({
                    x: Math.random() * canvas.width,
                    y: Math.random() * canvas.height,
                    size: Math.random() * 2,
                    speedY: Math.random() * -0.5 - 0.1,
                    alpha: Math.random() * 0.5
                });
            }

            function drawParticles() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                // Check if in hope mode for particle color
                const isHope = document.body.classList.contains('hope-mode');
                ctx.fillStyle = isHope ? 'rgba(34,197,94,0.5)' : 'rgba(255,255,255,0.3)';
                
                particles.forEach(p => {
                    ctx.beginPath();
                    ctx.arc(p.x, p.y, p.size, 0, Math.PI*2);
                    ctx.fill();
                    p.y += p.speedY;
                    if(p.y < 0) { p.y = canvas.height; p.x = Math.random() * canvas.width; }
                });
                requestAnimationFrame(drawParticles);
            }
            drawParticles();

            window.addEventListener('resize', () => {
                canvas.width = window.innerWidth; canvas.height = window.innerHeight;
            });
        }
    </script>
</body>
</html>
