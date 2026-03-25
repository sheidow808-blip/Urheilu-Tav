# Urheilu-Tav<!DOCTYPE html>
<html lang="fi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DNA Urheilu-Hub Pro</title>
    <style>
        :root {
            /* DNA Brändivärit */
            --dna-pink: #ff0066; --dna-blue-dark: #001a33; --dna-blue-mid: #002d59;
            --mtv-blue: #0033a0; --viaplay-gold: #ffd000; --ruutu-red: #e30613; --yle-blue: #1a88cc;
            --text-light: #ffffff;
            /* Animaation nopeudet */
            --speed-outer: 80s; --speed-mid: 60s; --speed-inner: 40s;
        }

        body {
            font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
            background-color: var(--dna-blue-dark);
            color: var(--text-light);
            display: flex; justify-content: center; align-items: center;
            min-height: 100vh; margin: 0; overflow: hidden;
            background-image: radial-gradient(circle, var(--dna-blue-mid) 0%, var(--dna-blue-dark) 70%);
        }

        .hub-container {
            position: relative; width: 800px; height: 800px;
            display: flex; justify-content: center; align-items: center;
        }

        /* DNA Keskus */
        .center-dna {
            width: 140px; height: 140px; background: var(--dna-pink);
            border-radius: 50%; display: flex; justify-content: center; align-items: center;
            font-weight: 900; font-size: 1.8rem; color: white;
            box-shadow: 0 0 50px rgba(255, 0, 102, 0.7); z-index: 100;
            animation: pulse 4s infinite ease-in-out;
            cursor: pointer;
        }

        /* Kehät */
        .package-orbit {
            position: absolute; border-radius: 50%;
            border: 2px solid rgba(255,255,255,0.1);
            display: flex; justify-content: center; align-items: center;
            transition: border-color 0.3s;
        }
        .package-orbit:hover { border-color: rgba(255,255,255,0.3); animation-play-state: paused; /* Pysäyttää pyörimisen hoverilla */ }

        /* 1. ULKOKEHÄ (Viaplay, Myötäpäivään) */
        .viaplay-orbit {
            width: 700px; height: 700px; z-index: 10;
            animation: rotate-cw var(--speed-outer) linear infinite;
        }

        /* 2. KESKIKEHÄ (MTV, Vastapäivään) */
        .mtv-orbit {
            width: 500px; height: 500px; z-index: 20;
            animation: rotate-ccw var(--speed-mid) linear infinite;
        }

        /* 3. SISÄKEHÄ (Ruutu & YLE, Myötäpäivään) */
        .ruutu-orbit {
            width: 320px; height: 320px; z-index: 30;
            animation: rotate-cw var(--speed-inner) linear infinite;
        }

        /* Lajitunnisteet */
        .sport-tag {
            position: absolute; padding: 10px 20px; border-radius: 25px;
            font-size: 0.9rem; font-weight: bold; display: flex; align-items: center; gap: 8px;
            white-space: nowrap; box-shadow: 0 4px 15px rgba(0,0,0,0.5);
            /* Käänteinen animaatio pitää tekstin suorassa */
            animation: inherit; animation-direction: reverse;
            transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            transform-style: preserve-3d; /* Hover-efektiä varten */
        }

        /* Hover-efekti lajille: Pysähtyy, suurenee ja kääntyy */
        .sport-tag:hover {
            transform: scale(1.2) rotateY(10deg);
            z-index: 200;
            box-shadow: 0 10px 30px rgba(0,0,0,0.7);
        }
        
        /* Tarkemmat tiedot hoverilla */
        .sport-tag .details {
            display: none; font-size: 0.75rem; opacity: 0.8; font-weight: normal; margin-top: 2px;
        }
        .sport-tag:hover .details { display: block; }

        /* Värit ja sijainnit (5, 4, 3 kpl) */
        .v-tag { background: var(--viaplay-gold); color: black; }
        .m-tag { background: var(--mtv-blue); color: white; }
        .r-tag { background: var(--ruutu-red); color: white; }
        .y-tag { background: var(--yle-blue); color: white; }

        /* Viaplay lajit (5 kpl) */
        .pos1 { top: 0%; left: 50%; transform: translate(-50%, -50%); } 
        .pos2 { top: 30%; right: 0%; transform: translate(50%, -50%); }
        .pos3 { bottom: 30%; right: 0%; transform: translate(50%, 50%); }
        .pos4 { bottom: 0%; left: 50%; transform: translate(-50%, 50%); }
        .pos5 { top: 50%; left: 0%; transform: translate(-50%, -50%); }

        /* MTV lajit (4 kpl) */
        .m1 { top: -20px; left: 50%; transform: translateX(-50%); }
        .m2 { right: -20px; top: 50%; transform: translateY(-50%); }
        .m3 { bottom: -20px; left: 50%; transform: translateX(-50%); }
        .m4 { left: -20px; top: 50%; transform: translateY(-50%); }

        /* Ruutu & YLE (3 kpl) */
        .r1 { top: -15px; left: 50%; transform: translateX(-50%); }
        .r2 { bottom: 10px; right: -10px; transform: translate(50%, 50%); }
        .y1 { bottom: 10px; left: -10px; transform: translate(-50%, 50%); }

        /* Selite */
        .legend {
            position: fixed; bottom: 20px; left: 20px;
            background: rgba(0,26,51,0.8); padding: 15px;
            border-radius: 12px; font-size: 0.8rem; border: 1px solid rgba(255,255,255,0.1);
            backdrop-filter: blur(5px); z-index: 150;
        }
        .legend-item { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; }
        .dot { width: 14px; height: 14px; border-radius: 50%; }

        /* Animaatiot */
        @keyframes rotate-cw { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        @keyframes rotate-ccw { from { transform: rotate(0deg); } to { transform: rotate(-360deg); } }
        @keyframes pulse {
            0% { box-shadow: 0 0 40px rgba(255, 0, 102, 0.6); transform: scale(1); }
            50% { box-shadow: 0 0 60px rgba(255, 0, 102, 0.9); transform: scale(1.04); }
            100% { box-shadow: 0 0 40px rgba(255, 0, 102, 0.6); transform: scale(1); }
        }

        /* Mobiilimukautus */
        @media (max-width: 850px) {
            .hub-container { transform: scale(0.5); }
            .legend { transform: scale(0.8); left: 10px; bottom: 10px; }
        }
    </style>
</head>
<body>

<div class="hub-container">
    <div class="center-dna">DNA</div>

    <div class="package-orbit viaplay-orbit">
        <div class="sport-tag v-tag pos1">🏎️ Formula 1<div class="details">V sport 1, Viaplay</div></div>
        <div class="sport-tag v-tag pos2">🏒 NHL<div class="details">V sport urheilu</div></div>
        <div class="sport-tag v-tag pos3">⚽ Valioliiga<div class="details">V sport premium</div></div>
        <div class="sport-tag v-tag pos4">🎾 Tennis & Golf<div class="details">ATP, PGA Tour</div></div>
        <div class="sport-tag v-tag pos5">⛷️ Talviurheilu<div class="details">Maailmancup</div></div>
    </div>

    <div class="package-orbit mtv-orbit">
        <div class="sport-tag m-tag m1">🏒 SM-Liiga<div class="details">MTV Katsomo+</div></div>
        <div class="sport-tag m-tag m2">⚽ Mestarien liiga<div class="details">C More Sport</div></div>
        <div class="sport-tag m-tag m3">🏁 Rallin MM<div class="details">MTV Katsomo+</div></div>
        <div class="sport-tag m-tag m4">🏀 Koripallo & NFL<div class="details">NBA, NFL</div></div>
    </div>

    <div class="package-orbit ruutu-orbit">
        <div class="sport-tag r-tag r1">⚽ Veikkausliiga<div class="details">Ruutu+</div></div>
        <div class="sport-tag r-tag r2">⚾ Pesäpallo<div class="details">Ruutu+ Urheilu</div></div>
        <div class="sport-tag y-tag y1">🇫🇮 YLE Urheilu<div class="details">Hiihto, Jalkapallo-EM</div></div>
    </div>

    <div class="legend">
        <div class="legend-item"><div class="dot" style="background:var(--viaplay-gold)"></div> V premium / Viaplay</div>
        <div class="legend-item"><div class="dot" style="background:var(--mtv-blue)"></div> MTV Katsomo+ Urheilu</div>
        <div class="legend-item"><div class="dot" style="background:var(--ruutu-red)"></div> Ruutu+ Urheilu</div>
        <div class="legend-item"><div class="dot" style="background:var(--yle-blue)"></div> YLE (DNA:n verkon kautta)</div>
    </div>
</div>

</body>
</html>
