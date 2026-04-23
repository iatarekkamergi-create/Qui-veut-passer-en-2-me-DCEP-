# Qui-veut-passer-en-2-me-DCEP-
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Qui veut passer en 2ème DCEP ?</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Roboto:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: 'Roboto', sans-serif;
            background: linear-gradient(135deg, #0a0a2e 0%, #1a1a4e 50%, #0a0a2e 100%);
            min-height: 100vh;
            color: #fff;
            overflow-x: hidden;
        }
        .bg-image {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: url('https://image.qwenlm.ai/public_source/f1bf07b9-431d-42fe-a92d-ad5fb8918619/1082c46f9-3cf2-4942-b3c8-d8d1542e8772.png') center/cover;
            opacity: 0.1; z-index: -1;
        }
        .container { max-width: 1100px; margin: 0 auto; padding: 15px; }
        header { text-align: center; padding: 20px 0 10px; }
        .logo-circle {
            width: 140px; height: 140px; margin: 0 auto 15px;
            border-radius: 50%; border: 3px solid #ffd700;
            box-shadow: 0 0 25px rgba(255,215,0,0.4); overflow: hidden;
            background: white; animation: glowPulse 3s ease-in-out infinite;
        }
        .logo-circle img { width: 100%; height: 100%; object-fit: cover; }
        @keyframes glowPulse {
            0%,100%{box-shadow:0 0 25px rgba(255,215,0,0.4)}
            50%{box-shadow:0 0 45px rgba(255,215,0,0.7)}
        }
        h1 {
            font-family: 'Orbitron', sans-serif; font-size: 2.2rem; color: #ffd700;
            text-shadow: 0 0 20px rgba(255,215,0,0.5), 0 0 40px rgba(255,215,0,0.3);
            margin-bottom: 8px; letter-spacing: 2px; line-height: 1.3;
        }
        .game-subtitle {
            font-family: 'Orbitron', sans-serif; font-size: 1rem;
            color: #87ceeb; font-weight: 300; margin-bottom: 6px;
        }
        .tagline { color: #aaa; font-size: 0.95rem; font-style: italic; }
        .screen { display: none; animation: fadeIn 0.5s ease; }
        .screen.active { display: block; }
        /* Login */
        .login-box {
            background: linear-gradient(145deg, rgba(30,30,80,0.92), rgba(20,20,60,0.96));
            border-radius: 20px; padding: 40px; max-width: 480px; margin: 40px auto;
            border: 2px solid #ffd700; box-shadow: 0 0 40px rgba(255,215,0,0.3); text-align: center;
        }
        .login-box h2 { font-family: 'Orbitron', sans-serif; color: #ffd700; margin-bottom: 25px; font-size: 1.6rem; }
        .input-group { margin-bottom: 22px; }
        .input-group label { display: block; margin-bottom: 8px; color: #87ceeb; font-size: 1rem; }
        .input-group input {
            width: 100%; padding: 14px 18px; font-size: 1.1rem; border: 2px solid #4a4a8a;
            border-radius: 10px; background: rgba(255,255,255,0.1); color: #fff; transition: all 0.3s;
        }
        .input-group input::placeholder { color: rgba(255,255,255,0.4); }
        .input-group input:focus { outline: none; border-color: #ffd700; box-shadow: 0 0 20px rgba(255,215,0,0.3); }
        .btn {
            background: linear-gradient(145deg, #ffd700, #ffaa00); color: #0a0a2e; border: none;
            padding: 14px 38px; font-size: 1.1rem; font-weight: 700; border-radius: 50px;
            cursor: pointer; transition: all 0.3s; font-family: 'Orbitron', sans-serif;
            text-transform: uppercase; letter-spacing: 1px; margin: 5px;
        }
        .btn:hover { transform: translateY(-3px); box-shadow: 0 10px 30px rgba(255,215,0,0.5); }
        .btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }
        .btn-sm { padding: 10px 20px; font-size: 0.85rem; }
        .btn-sec { background: linear-gradient(145deg, #4a4a8a, #3a3a6a); color: #fff; }
        .btn-sec:hover { box-shadow: 0 10px 30px rgba(74,74,138,0.5); }
        .btn-danger { background: linear-gradient(145deg, #dc3545, #c82333); color: #fff; }
        /* Game */
        .game-wrap { display: flex; gap: 20px; align-items: flex-start; }
        .game-main { flex: 1; min-width: 0; }
        .game-top-bar {
            display: flex; justify-content: space-between; align-items: center;
            margin-bottom: 20px; padding: 16px 20px; background: rgba(30,30,80,0.8);
            border-radius: 15px; border: 1px solid #4a4a8a; flex-wrap: wrap; gap: 12px;
        }
        .g-info { font-size: 1.1rem; color: #87ceeb; }
        .g-info span { color: #ffd700; font-weight: 700; }
        .g-score { font-family: 'Orbitron', sans-serif; font-size: 1.3rem; color: #ffd700; }
        .timer-track { width: 100%; height: 7px; background: rgba(255,255,255,0.08); border-radius: 4px; margin-top: 12px; overflow: hidden; }
        .timer-fill { height: 100%; background: linear-gradient(90deg, #ffd700, #ffaa00); border-radius: 4px; transition: width 1s linear; }
        .timer-fill.danger { background: linear-gradient(90deg, #ff6b35, #dc3545); }
        .timer-label { text-align: center; font-family: 'Orbitron', sans-serif; color: #ffd700; margin-top: 4px; font-size: 1rem; }
        .q-box {
            background: linear-gradient(145deg, rgba(30,30,80,0.95), rgba(20,20,60,0.98));
            border-radius: 20px; padding: 35px; margin-bottom: 25px;
            border: 2px solid #4a4a8a; box-shadow: 0 0 30px rgba(0,0,0,0.5);
        }
        .q-num { font-family: 'Orbitron', sans-serif; color: #87ceeb; font-size: 1.1rem; margin-bottom: 12px; }
        .q-text { font-size: 1.3rem; line-height: 1.6; color: #fff; }
        .answers-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; margin-bottom: 25px; }
        .ans-btn {
            background: linear-gradient(145deg, rgba(50,50,100,0.8), rgba(40,40,90,0.9));
            border: 2px solid #4a4a8a; border-radius: 14px; padding: 22px; font-size: 1.05rem;
            color: #fff; cursor: pointer; transition: all 0.3s; text-align: left; font-family: 'Roboto', sans-serif;
        }
        .ans-btn:hover:not(:disabled):not(.hidden-a) {
            border-color: #ffd700; background: linear-gradient(145deg, rgba(70,70,120,0.9), rgba(60,60,110,0.95)); transform: translateY(-2px);
        }
        .ans-btn.ok { background: linear-gradient(145deg, #28a745, #1e7e34)!important; border-color: #28a745!important; animation: popAnim 0.5s ease; }
        .ans-btn.no { background: linear-gradient(145deg, #dc3545, #c82333)!important; border-color: #dc3545!important; animation: shakeAnim 0.5s ease; }
        .ans-btn:disabled { cursor: not-allowed; opacity: 0.6; }
        .ans-btn.hidden-a { opacity: 0.12; pointer-events: none; }
        .ans-letter { font-family: 'Orbitron', sans-serif; color: #ffd700; font-weight: 700; margin-right: 10px; }
        /* Lifelines */
        .lifelines-row { display: flex; justify-content: center; gap: 20px; margin-bottom: 25px; flex-wrap: wrap; }
        .life-btn {
            background: linear-gradient(145deg, rgba(100,100,150,0.8), rgba(80,80,130,0.9));
            border: 2px solid #6a6a9a; border-radius: 50%; width: 65px; height: 65px;
            font-size: 0.85rem; color: #fff; cursor: pointer; transition: all 0.3s;
            display: flex; align-items: center; justify-content: center; font-weight: 700;
        }
        .life-btn:hover:not(:disabled) { border-color: #ffd700; transform: scale(1.1); }
        .life-btn.used { opacity: 0.25; cursor: not-allowed; background: #333; border-color: #555; }
        /* Money Ladder */
        .ladder-panel {
            position: fixed; right: 15px; top: 50%; transform: translateY(-50%);
            background: rgba(30,30,80,0.92); border-radius: 15px; padding: 18px 12px;
            border: 2px solid #4a4a8a; max-height: 85vh; overflow-y: auto; z-index: 10;
        }
        .ladder-row {
            padding: 7px 14px; margin: 3px 0; border-radius: 5px;
            font-family: 'Orbitron', sans-serif; font-size: 0.72rem; text-align: right;
            transition: all 0.3s; white-space: nowrap;
        }
        .ladder-row.now { background: #ffd700; color: #0a0a2e; font-weight: 700; }
        .ladder-row.done { color: #28a745; }
        .ladder-row.safe-marker { border-left: 3px solid #ffd700; padding-left: 11px; }
        /* Result */
        .res-box { text-align: center; padding: 40px; }
        .res-icon { font-size: 4.5rem; margin-bottom: 15px; }
        .res-title { font-family: 'Orbitron', sans-serif; font-size: 2.2rem; color: #ffd700; margin-bottom: 18px; }
        .res-score {
            font-size: 2.8rem; color: #28a745; font-family: 'Orbitron', sans-serif;
            margin-bottom: 25px; text-shadow: 0 0 20px rgba(40,167,69,0.5);
        }
        .res-msg { font-size: 1.2rem; color: #87ceeb; margin-bottom: 35px; line-height: 1.6; white-space: pre-line; }
        /* Dashboard */
        .dash-box {
            background: linear-gradient(145deg, rgba(30,30,80,0.95), rgba(20,20,60,0.98));
            border-radius: 20px; padding: 35px; margin: 40px auto; max-width: 850px;
            border: 2px solid #ffd700; box-shadow: 0 0 40px rgba(255,215,0,0.3);
        }
        .dash-box h2 { font-family: 'Orbitron', sans-serif; color: #ffd700; text-align: center; margin-bottom: 25px; font-size: 1.8rem; }
        .dash-actions { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin-bottom: 18px; }
        .lb-table { width: 100%; border-collapse: collapse; margin-bottom: 25px; }
        .lb-table th {
            background: linear-gradient(145deg, #ffd700, #ffaa00); color: #0a0a2e; padding: 13px;
            font-family: 'Orbitron', sans-serif; font-weight: 700; text-align: left; font-size: 0.85rem;
        }
        .lb-table td { padding: 13px; border-bottom: 1px solid #4a4a8a; font-size: 1rem; }
        .lb-table tr:hover { background: rgba(255,215,0,0.08); }
        .r1 { color: #ffd700; font-weight: 700; }
        .r2 { color: #c0c0c0; font-weight: 700; }
        .r3 { color: #cd7f32; font-weight: 700; }
        /* Info */
        .info-sec {
            background: linear-gradient(145deg, rgba(30,30,80,0.95), rgba(20,20,60,0.98));
            border-radius: 20px; padding: 35px; margin: 25px auto; max-width: 850px;
            border: 2px solid #4a4a8a; box-shadow: 0 0 40px rgba(0,0,0,0.5);
        }
        .info-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 25px; }
        .info-card {
            background: rgba(255,255,255,0.05); border-radius: 15px; padding: 22px;
            border: 1px solid #4a4a8a; text-align: center; transition: all 0.3s;
        }
        .info-card:hover { transform: translateY(-4px); border-color: #ffd700; box-shadow: 0 10px 30px rgba(255,215,0,0.2); }
        .info-icon { font-size: 2.2rem; margin-bottom: 12px; }
        .info-card h3 { font-family: 'Orbitron', sans-serif; color: #ffd700; margin-bottom: 8px; font-size: 1.1rem; }
        .info-card p { color: #87ceeb; line-height: 1.5; font-size: 0.95rem; }
        .designers { color: #fff; font-weight: 500; }
        /* Rules */
        .rules-sec {
            background: linear-gradient(145deg, rgba(40,40,100,0.95), rgba(30,30,80,0.98));
            border-radius: 20px; padding: 35px; margin: 25px auto; max-width: 850px;
            border: 2px solid #ffd700; box-shadow: 0 0 40px rgba(255,215,0,0.2);
        }
        .rules-sec h2 {
            font-family: 'Orbitron', sans-serif; color: #ffd700; text-align: center;
            margin-bottom: 25px; font-size: 1.8rem; text-shadow: 0 0 10px rgba(255,215,0,0.3);
        }
        .rules-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 18px; }
        .rule-item {
            background: rgba(0,0,0,0.3); border-radius: 10px; padding: 18px; border-left: 4px solid #ffd700;
        }
        .rule-item h4 { font-family: 'Orbitron', sans-serif; color: #87ceeb; margin-bottom: 8px; font-size: 0.95rem; }
        .rule-item p { color: #fff; line-height: 1.5; font-size: 0.9rem; }
        .rule-num {
            display: inline-block; background: #ffd700; color: #0a0a2e; width: 28px; height: 28px;
            border-radius: 50%; text-align: center; line-height: 28px; font-weight: 700;
            margin-right: 8px; font-family: 'Orbitron', sans-serif; font-size: 0.8rem;
        }
        /* Modal */
        .modal-overlay {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8); z-index: 1000; align-items: center; justify-content: center;
        }
        .modal-overlay.on { display: flex; }
        .modal-box {
            background: linear-gradient(145deg, rgba(30,30,80,0.98), rgba(20,20,60,0.98));
            border-radius: 20px; padding: 35px; max-width: 480px; border: 2px solid #ffd700;
            text-align: center; margin: 20px;
        }
        .modal-box h3 { font-family: 'Orbitron', sans-serif; color: #ffd700; margin-bottom: 18px; }
        .modal-box p { font-size: 1.1rem; margin-bottom: 25px; color: #87ceeb; white-space: pre-line; }
        .modal-extra { margin-bottom: 20px; }
        /* Notification */
        .notif {
            position: fixed; top: 18px; right: 18px;
            background: linear-gradient(145deg, #28a745, #1e7e34); color: white;
            padding: 13px 22px; border-radius: 10px; font-weight: 700;
            transform: translateX(200%); transition: transform 0.3s ease; z-index: 2000; font-size: 0.95rem;
        }
        .notif.show { transform: translateX(0); }
        .notif.err { background: linear-gradient(145deg, #dc3545, #c82333); }
        /* Stats bar */
        .stats-bar {
            background: rgba(30,30,80,0.6); border-radius: 10px; padding: 14px;
            margin-bottom: 18px; display: flex; justify-content: space-around; flex-wrap: wrap; gap: 10px;
        }
        .st-item { text-align: center; }
        .st-val { font-family: 'Orbitron', sans-serif; font-size: 1.3rem; color: #ffd700; }
        .st-lbl { font-size: 0.85rem; color: #87ceeb; }
        /* Audience bar */
        .aud-bar { height: 28px; margin: 8px 0; border-radius: 5px; overflow: hidden; display: flex; }
        .aud-bar div { display: flex; align-items: center; justify-content: center; font-size: 0.75rem; font-weight: 700; }
        /* Animations */
        @keyframes fadeIn { from { opacity: 0; transform: translateY(18px); } to { opacity: 1; transform: translateY(0); } }
        @keyframes fadeInDown { from { opacity: 0; transform: translateY(-25px); } to { opacity: 1; transform: translateY(0); } }
        @keyframes popAnim { 0%,100%{transform:scale(1)} 50%{transform:scale(1.04)} }
        @keyframes shakeAnim { 0%,100%{transform:translateX(0)} 25%{transform:translateX(-8px)} 75%{transform:translateX(8px)} }
        /* Responsive */
        @media(max-width:768px) {
            h1 { font-size: 1.6rem; }
            .answers-grid { grid-template-columns: 1fr; }
            .ladder-panel { display: none !important; }
            .game-top-bar { flex-direction: column; gap: 10px; }
            .login-box { padding: 28px 18px; margin: 20px; }
            .q-box { padding: 22px; }
            .q-text { font-size: 1.1rem; }
            .dash-box { padding: 18px; }
            .info-sec, .rules-sec { padding: 22px; margin: 18px; }
            .game-wrap { flex-direction: column; }
            .logo-circle { width: 120px; height: 120px; }
        }
        .back-btn {
            position: absolute; top: 15px; left: 15px; background: rgba(74,74,138,0.5);
            border: 1px solid #4a4a8a; color: #87ceeb; padding: 7px 14px; border-radius: 8px;
            cursor: pointer; font-size: 0.85rem; transition: all 0.3s; z-index: 5;
        }
        .back-btn:hover { border-color: #ffd700; color: #ffd700; }
        .hdr-wrap { position: relative; }
    </style>
</head>
<body>
    <div class="bg-image"></div>

    <!-- ========== ACCUEIL ========== -->
    <div id="scr-home" class="screen active">
        <div class="container">
            <div class="hdr-wrap">
                <header>
                    <div class="logo-circle">
                        <img src="https://image.qwenlm.ai/public_source/fa1021b8-7c41-46ae-b615-af6236f6623a/1173942ab-c342-458d-8b42-398f417618f1.png" alt="Logo">
                    </div>
                    <h1>Qui veut passer en 2ème DCEP ?</h1>
                    <p class="game-subtitle">Faculté de Pharmacie de Monastir</p>
                    <p class="tagline">Prouvez que vous êtes prêt(e) pour la 4ème année !</p>
                </header>
            </div>
            <div class="info-sec">
                <div class="info-grid">
                    <div class="info-card">
                        <div class="info-icon">🎯</div>
                        <h3>Public Cible</h3>
                        <p>Étudiants en<br><strong style="color:#ffd700;font-size:1.15rem">1ère DCEP</strong><br>Préparant la 2ème DCEP</p>
                    </div>
                    <div class="info-card">
                        <div class="info-icon">👥</div>
                        <h3>Conçu par</h3>
                        <p class="designers"><strong>Kamergi Tarek</strong><br>&<br><strong>EL Kara Feriel</strong></p>
                    </div>
                    <div class="info-card">
                        <div class="info-icon">🏆</div>
                        <h3>Objectif</h3>
                        <p>Réviser les fondamentaux du programme de <strong style="color:#ffd700">1ère DCEP</strong></p>
                    </div>
                </div>
            </div>
            <div class="rules-sec">
                <h2>📋 RÈGLES DU JEU</h2>
                <div class="rules-grid">
                    <div class="rule-item"><h4><span class="rule-num">1</span>15 Questions</h4><p>Questions progressives sur le programme de 1ère DCEP.</p></div>
                    <div class="rule-item"><h4><span class="rule-num">2</span>Progression</h4><p>Facile → Moyenne → Difficile.</p></div>
                    <div class="rule-item"><h4><span class="rule-num">3</span>Erreur = Fin</h4><p>Une seule erreur et la partie est terminée. Paliers sécurisés aux Q5 et Q10.</p></div>
                    <div class="rule-item"><h4><span class="rule-num">4</span>3 Jokers</h4><p>50/50, Appel ami, Sondage public. Usage unique.</p></div>
                    <div class="rule-item"><h4><span class="rule-num">5</span>Temps limité</h4><p>30s (facile), 25s (moyen), 20s (difficile).</p></div>
                    <div class="rule-item"><h4><span class="rule-num">6</span>Classement</h4><p>Votre score est enregistré. Défie tes camarades !</p></div>
                </div>
            </div>
            <div style="text-align:center;padding:30px 20px">
                <button class="btn" onclick="goTo('scr-login')">🎮 Commencer le Jeu</button>
                <button class="btn btn-sec" onclick="goTo('scr-dash')">🏆 Classement</button>
            </div>
        </div>
    </div>

    <!-- ========== CONNEXION ========== -->
    <div id="scr-login" class="screen">
        <div class="container">
            <div class="hdr-wrap">
                <header>
                    <div class="logo-circle">
                        <img src="https://image.qwenlm.ai/public_source/fa1021b8-7c41-46ae-b615-af6236f6623a/1173942ab-c342-458d-8b42-398f417618f1.png" alt="Logo">
                    </div>
                    <h1>Qui veut passer en 2ème DCEP ?</h1>
                    <p class="game-subtitle">Faculté de Pharmacie de Monastir</p>
                </header>
            </div>
            <div class="login-box">
                <h2>Connexion</h2>
                <div class="input-group">
                    <label for="inp-name">Votre Nom</label>
                    <input type="text" id="inp-name" placeholder="Entrez votre nom..." maxlength="30" autocomplete="off">
                </div>
                <div class="input-group">
                    <label for="inp-level">Niveau</label>
                    <input type="text" id="inp-level" placeholder="Ex: 1ère DCEP" maxlength="20" autocomplete="off" value="1ère DCEP">
                </div>
                <button class="btn" onclick="launchGame()">🎮 Démarrer le Quiz</button>
                <br>
                <button class="btn btn-sec btn-sm" onclick="goTo('scr-home')" style="margin-top:12px">← Retour</button>
            </div>
        </div>
    </div>

    <!-- ========== JEU ========== -->
    <div id="scr-game" class="screen">
        <div class="ladder-panel" id="ladderPanel"></div>
        <div class="container">
            <div class="hdr-wrap">
                <button class="back-btn" onclick="askQuit()">← Quitter</button>
                <header style="padding:10px 0 0">
                    <h1 style="font-size:1.5rem">Qui veut passer en 2ème DCEP ?</h1>
                </header>
            </div>
            <div class="game-wrap">
                <div class="game-main">
                    <div class="game-top-bar">
                        <div class="g-info">Joueur: <span id="dispName">-</span></div>
                        <div class="g-score" id="dispScore">0 pts</div>
                        <div class="g-info">Question: <span id="dispQ">1</span>/15</div>
                    </div>
                    <div class="timer-track"><div class="timer-fill" id="tmFill" style="width:100%"></div></div>
                    <div class="timer-label" id="tmLabel">30s</div>
                    <div class="q-box">
                        <div class="q-num" id="qNum">Question 1</div>
                        <div class="q-text" id="qTxt">-</div>
                    </div>
                    <div class="answers-grid" id="ansGrid"></div>
                    <div class="lifelines-row">
                        <button class="life-btn" id="lf50" onclick="useLife('5050')" title="50/50">50:50</button>
                        <button class="life-btn" id="lfFriend" onclick="useLife('friend')" title="Appel à un ami">📞</button>
                        <button class="life-btn" id="lfAud" onclick="useLife('audience')" title="Sondage du public">👥</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ========== RESULTAT ========== -->
    <div id="scr-result" class="screen">
        <div class="container">
            <header>
                <div class="logo-circle">
                    <img src="https://image.qwenlm.ai/public_source/fa1021b8-7c41-46ae-b615-af6236f6623a/1173942ab-c342-458d-8b42-398f417618f1.png" alt="Logo">
                </div>
                <h1>Résultat</h1>
            </header>
            <div class="res-box" id="resContent"></div>
            <div style="text-align:center">
                <button class="btn" onclick="launchGame()">🔄 Rejouer</button>
                <button class="btn btn-sec" onclick="goTo('scr-dash')">🏆 Classement</button>
                <button class="btn btn-sec" onclick="goTo('scr-home')">← Accueil</button>
            </div>
        </div>
    </div>

    <!-- ========== CLASSEMENT ========== -->
    <div id="scr-dash" class="screen">
        <div class="container">
            <header>
                <div class="logo-circle">
                    <img src="https://image.qwenlm.ai/public_source/fa1021b8-7c41-46ae-b615-af6236f6623a/1173942ab-c342-458d-8b42-398f417618f1.png" alt="Logo">
                </div>
                <h1>Classement</h1>
                <p class="game-subtitle">Faculté de Pharmacie de Monastir</p>
            </header>
            <div class="dash-box">
                <h2>🏆 Classement des Joueurs</h2>
                <div class="stats-bar" id="globStats"></div>
                <table class="lb-table">
                    <thead><tr><th>Rang</th><th>Nom</th><th>Niveau</th><th>Score</th><th>Date</th></tr></thead>
                    <tbody id="lbBody"></tbody>
                </table>
                <div class="dash-actions">
                    <button class="btn btn-sec btn-sm" onclick="wipeLB()">🗑️ Effacer</button>
                    <button class="btn btn-sec btn-sm" onclick="goTo('scr-home')">← Accueil</button>
                </div>
            </div>
        </div>
    </div>

    <!-- ========== MODAL ========== -->
    <div class="modal-overlay" id="modal">
        <div class="modal-box">
            <h3 id="mTitle">-</h3>
            <p id="mText">-</p>
            <div id="mExtra" class="modal-extra"></div>
            <button class="btn btn-sm" onclick="closeModal()">OK</button>
        </div>
    </div>

    <!-- ========== NOTIF ========== -->
    <div class="notif" id="notif"></div>

    <script>
    // ===== DONNÉES QUESTIONS =====
    const ALL_Q = [
        { q:"Quelle est la formule chimique de l'eau ?", o:["H2O","CO2","NaCl","H2SO4"], c:0, lv:"easy" },
        { q:"Quel est le pH d'une solution neutre ?", o:["7","0","14","5"], c:0, lv:"easy" },
        { q:"Quelle unité mesure la quantité de substance ?", o:["Mole","Gramme","Litre","Newton"], c:0, lv:"easy" },
        { q:"Quel organe filtre le sang et produit l'urine ?", o:["Rein","Cœur","Foie","Poumon"], c:0, lv:"easy" },
        { q:"Combien d'osselets dans l'oreille moyenne ?", o:["3","2","4","5"], c:0, lv:"easy" },
        { q:"Quel est le plus grand organe du corps humain ?", o:["Peau","Foie","Intestin","Cerveau"], c:0, lv:"easy" },
        { q:"Quelle vitamine est synthétisée par la peau au soleil ?", o:["Vitamine D","Vitamine C","Vitamine A","Vitamine B12"], c:0, lv:"easy" },
        { q:"Quel gaz est essentiel à la respiration cellulaire ?", o:["Oxygène","Azote","CO2","Hydrogène"], c:0, lv:"easy" },
        { q:"Quel est le symbole chimique du sodium ?", o:["Na","So","Sd","N"], c:0, lv:"easy" },
        { q:"Combien de chromosomes dans une cellule humaine ?", o:["46","23","48","44"], c:0, lv:"easy" },
        { q:"Quelle enzyme pancréatique digère les protéines ?", o:["Trypsine","Amylase","Lipase","Pepsine"], c:0, lv:"medium" },
        { q:"Quel type de liaison unit les acides aminés ?", o:["Liaison peptidique","Liaison ionique","Liaison hydrogène","Liaison covalente simple"], c:0, lv:"medium" },
        { q:"Quel est le constituant principal de la membrane plasmique ?", o:["Phospholipides","Cellulose","Cholestérol pur","Protéines fibrillaires"], c:0, lv:"medium" },
        { q:"Quelle structure cellulaire produit l'ATP ?", o:["Mitochondrie","Ribosome","Noyau","RE"], c:0, lv:"medium" },
        { q:"Quel neurotransmetteur est impliqué dans Parkinson ?", o:["Dopamine","Sérotonine","Acétylcholine","GABA"], c:0, lv:"medium" },
        { q:"Quelle est la fonction principale des globules rouges ?", o:["Transporter O2","Défense immunitaire","Coagulation","Thermorégulation"], c:0, lv:"medium" },
        { q:"Quel ion déclenche la contraction musculaire ?", o:["Calcium (Ca2+)","Sodium (Na+)","Potassium (K+)","Chlore (Cl-)"], c:0, lv:"medium" },
        { q:"Quelle hormone diminue la glycémie ?", o:["Insuline","Glucagon","Adrénaline","Cortisol"], c:0, lv:"medium" },
        { q:"Quel est l'acide principal du suc gastrique ?", o:["HCl","H2SO4","HNO3","Acide citrique"], c:0, lv:"medium" },
        { q:"Combien de couches possède la peau ?", o:["3 (épiderme, derme, hypoderme)","2","4","5"], c:0, lv:"medium" },
        { q:"Quelle voie produit le pyruvate à partir du glucose ?", o:["Glycolyse","Cycle de Krebs","Chaîne respiratoire","Gluconéogenèse"], c:0, lv:"hard" },
        { q:"Quel est le rôle des mitochondries dans l'apoptose ?", o:["Libération du cytochrome c","Synthèse d'ADN","Production de lipides","Stockage du Ca2+"], c:0, lv:"hard" },
        { q:"Que représente la constante Km de Michaelis-Menten ?", o:["Concentration de substrat à Vmax/2","Vitesse maximale","Temps de réaction","Concentration d'enzyme"], c:0, lv:"hard" },
        { q:"Quel récepteur est couplé à la protéine G ?", o:["Métabotropique","Ionotropique","Canal voltage-dépendant","Récepteur nucléaire"], c:0, lv:"hard" },
        { q:"Quel mécanisme assure le transport actif primaire ?", o:["Pompe Na+/K+ ATPase","Diffusion facilitée","Osmose","Pinocytose"], c:0, lv:"hard" },
        { q:"Quelle molécule est le coenzyme Q10 ?", o:["Ubiquinone","NAD+","FAD","Cytochrome c"], c:0, lv:"hard" },
        { q:"Quel est le produit final du cycle de l'urée ?", o:["Urée","Acide urique","Ammoniac","Créatinine"], c:0, lv:"hard" },
        { q:"Quelle voie de signalisation implique JAK/STAT ?", o:["Voie des cytokines","Voie MAPK","Voie PI3K/Akt","Voie Wnt"], c:0, lv:"hard" },
        { q:"Quel ARN transporte les acides aminés au ribosome ?", o:["ARNt","ARNm","ARNr","ARNsi"], c:0, lv:"hard" },
        { q:"Quelle est la loi de Fick sur la diffusion ?", o:["J = -D × dC/dx","PV = nRT","E = mc²","F = ma"], c:0, lv:"hard" },
    ];

    // ===== ETAT DU JEU =====
    var G = {
        name: '',
        level: '',
        curQ: 0,
        scoreVal: 0,
        scoreTxt: '0 pts',
        questions: [],
        timer: null,
        timeLeft: 30,
        maxTime: 30,
        lives: { '5050': true, 'friend': true, 'audience': true },
        locked: false,
        over: false
    };

    var PALIERS = [
        { q:1,  v:"100 pts",  safe:false },
        { q:2,  v:"200 pts",  safe:false },
        { q:3,  v:"500 pts",  safe:false },
        { q:4,  v:"1 000 pts", safe:false },
        { q:5,  v:"2 000 pts", safe:true  },
        { q:6,  v:"3 000 pts", safe:false },
        { q:7,  v:"5 000 pts", safe:false },
        { q:8,  v:"8 000 pts", safe:false },
        { q:9,  v:"12 000 pts",safe:false },
        { q:10, v:"16 000 pts",safe:true  },
        { q:11, v:"20 000 pts",safe:false },
        { q:12, v:"32 000 pts",safe:false },
        { q:13, v:"64 000 pts",safe:false },
        { q:14, v:"125 000 pts",safe:false},
        { q:15, v:"250 000 pts",safe:false}
    ];

    var LTRS = ['A','B','C','D'];

    // ===== NAVIGATION =====
    function goTo(id) {
        var screens = document.querySelectorAll('.screen');
        for (var i = 0; i < screens.length; i++) screens[i].classList.remove('active');
        document.getElementById(id).classList.add('active');
        if (id === 'scr-dash') renderLB();
    }

    // ===== NOTIF =====
    function notify(msg, err) {
        var n = document.getElementById('notif');
        n.textContent = msg;
        n.className = 'notif' + (err ? ' err' : '');
        setTimeout(function(){ n.classList.add('show'); }, 10);
        setTimeout(function(){ n.classList.remove('show'); }, 3000);
    }

    // ===== MODAL =====
    function openModal(title, text, extra) {
        document.getElementById('mTitle').textContent = title;
        document.getElementById('mText').textContent = text;
        document.getElementById('mExtra').innerHTML = extra || '';
        document.getElementById('modal').classList.add('on');
    }
    function closeModal() {
        document.getElementById('modal').classList.remove('on');
    }

    // ===== ECHELLE =====
    function drawLadder() {
        var el = document.getElementById('ladderPanel');
        el.innerHTML = '';
        for (var i = PALIERS.length - 1; i >= 0; i--) {
            var p = PALIERS[i];
            var d = document.createElement('div');
            d.className = 'ladder-row';
            if (i === G.curQ) d.classList.add('now');
            if (i < G.curQ) { d.classList.add('done'); if (p.safe) d.style.color = '#ffd700'; }
            if (p.safe) d.classList.add('safe-marker');
            d.textContent = p.q + '. ' + p.v + (p.safe ? ' ★' : '');
            el.appendChild(d);
        }
    }

    // ===== SHUFFLE =====
    function shuffle(arr) {
        var a = arr.slice();
        for (var i = a.length - 1; i > 0; i--) {
            var j = Math.floor(Math.random() * (i + 1));
            var tmp = a[i]; a[i] = a[j]; a[j] = tmp;
        }
        return a;
    }

    // ===== PRÉPARER QUESTIONS =====
    function prepQuestions() {
        var easy = shuffle(ALL_Q.filter(function(x){return x.lv==='easy'})).slice(0,5);
        var med = shuffle(ALL_Q.filter(function(x){return x.lv==='medium'})).slice(0,5);
        var hard = shuffle(ALL_Q.filter(function(x){return x.lv==='hard'})).slice(0,5);
        return easy.concat(med).concat(hard);
    }

    // ===== LANCER JEU =====
    function launchGame() {
        var nameEl = document.getElementById('inp-name');
        var name = nameEl ? nameEl.value.trim() : '';
        var level = document.getElementById('inp-level') ? document.getElementById('inp-level').value.trim() : '1ère DCEP';

        if (!name) { notify('Veuillez entrer votre nom !', true); return; }

        G.name = name;
        G.level = level;
        G.curQ = 0;
        G.scoreVal = 0;
        G.scoreTxt = '0 pts';
        G.lives = { '5050': true, 'friend': true, 'audience': true };
        G.locked = false;
        G.over = false;
        G.questions = prepQuestions();

        document.getElementById('dispName').textContent = G.name;
        document.getElementById('lf50').className = 'life-btn';
        document.getElementById('lfFriend').className = 'life-btn';
        document.getElementById('lfAud').className = 'life-btn';

        goTo('scr-game');
        drawLadder();
        loadQ();
    }

    // ===== CHARGER QUESTION =====
    function loadQ() {
        if (G.curQ >= 15) { finishGame(true); return; }
        if (G.over) return;

        var q = G.questions[G.curQ];
        G.locked = false;

        document.getElementById('qNum').textContent = 'Question ' + (G.curQ + 1);
        document.getElementById('dispQ').textContent = (G.curQ + 1);
        document.getElementById('qTxt').textContent = q.q;

        // Shuffler les options
        var indices = [0,1,2,3];
        var shuffled = shuffle(indices);
        var correctNew = shuffled.indexOf(q.c);

        var grid = document.getElementById('ansGrid');
        grid.innerHTML = '';
        for (var k = 0; k < 4; k++) {
            var btn = document.createElement('button');
            btn.className = 'ans-btn';
            btn.setAttribute('data-idx', k);
            btn.innerHTML = '<span class="ans-letter">' + LTRS[k] + '.</span> ' + q.o[shuffled[k]];
            (function(idx, correct, origIdx) {
                btn.onclick = function() { pickAnswer(idx, correct, this); };
            })(k, correctNew, shuffled[k]);
            grid.appendChild(btn);
        }

        drawLadder();
        startTimer();
    }

    // ===== TIMER =====
    function startTimer() {
        clearInterval(G.timer);
        var q = G.questions[G.curQ];
        G.maxTime = q.lv === 'easy' ? 30 : q.lv === 'medium' ? 25 : 20;
        G.timeLeft = G.maxTime;
        updateTimerUI();

        G.timer = setInterval(function() {
            G.timeLeft--;
            updateTimerUI();
            if (G.timeLeft <= 0) {
                clearInterval(G.timer);
                if (!G.locked) timeUp();
            }
        }, 1000);
    }

    function updateTimerUI() {
        var pct = (G.timeLeft / G.maxTime) * 100;
        var fill = document.getElementById('tmFill');
        fill.style.width = pct + '%';
        fill.className = 'timer-fill' + (G.timeLeft <= 5 ? ' danger' : '');
        document.getElementById('tmLabel').textContent = G.timeLeft + 's';
    }

    function timeUp() {
        G.locked = true;
        G.over = true;
        notify("⏰ Temps écoulé !", true);
        var btns = document.querySelectorAll('.ans-btn');
        for (var i = 0; i < btns.length; i++) btns[i].disabled = true;
        setTimeout(function(){ finishGame(false); }, 1500);
    }

    // ===== REPONSE =====
    function pickAnswer(selIdx, correctIdx, btnEl) {
        if (G.locked || G.over) return;
        G.locked = true;
        clearInterval(G.timer);

        var btns = document.querySelectorAll('.ans-btn');
        for (var i = 0; i < btns.length; i++) btns[i].disabled = true;

        if (selIdx === correctIdx) {
            btnEl.classList.add('ok');
            G.scoreTxt = PALIERS[G.curQ].v;
            G.scoreVal = PALIERS[G.curQ].v;
            document.getElementById('dispScore').textContent = G.scoreTxt;
            G.curQ++;
            if (G.curQ >= 15) {
                setTimeout(function(){ finishGame(true); }, 1200);
            } else {
                setTimeout(function(){ loadQ(); }, 1500);
            }
        } else {
            btnEl.classList.add('no');
            for (var j = 0; j < btns.length; j++) {
                if (parseInt(btns[j].getAttribute('data-idx')) === correctIdx) {
                    btns[j].classList.add('ok');
                }
            }
            G.over = true;
            setTimeout(function(){ finishGame(false); }, 2000);
        }
    }

    // ===== JOKERS =====
    function useLife(type) {
        if (G.locked || G.over) return;
        if (!G.lives[type]) { notify('Ce joker est déjà utilisé !', true); return; }

        G.lives[type] = false;
        var btnId = type === '5050' ? 'lf50' : type === 'friend' ? 'lfFriend' : 'lfAud';
        document.getElementById(btnId).className = 'life-btn used';

        var q = G.questions[G.curQ];
        var btns = document.querySelectorAll('.ans-btn');

        if (type === '5050') {
            var wrongs = [];
            for (var i = 0; i < 4; i++) {
                var idx = parseInt(btns[i].getAttribute('data-idx'));
                if (idx !== q.c) wrongs.push(i);
            }
            var toHide = shuffle(wrongs).slice(0, 2);
            for (var h = 0; h < toHide.length; h++) {
                btns[toHide[h]].classList.add('hidden-a');
                btns[toHide[h]].disabled = true;
            }
            notify('50/50 activé !');
        }
        else if (type === 'friend') {
            var names = ['Ahmed','Sarra','Youssef','Inès','Mohamed','Amina','Karim'];
            var fname = names[Math.floor(Math.random()*names.length)];
            var conf = Math.random();
            var sugIdx;
            if (conf > 0.65) {
                sugIdx = q.c;
            } else {
                var wrongOpts = [];
                for (var w = 0; w < 4; w++) {
                    if (parseInt(btns[w].getAttribute('data-idx')) !== q.c) wrongOpts.push(parseInt(btns[w].getAttribute('data-idx')));
                }
                sugIdx = wrongOpts[Math.floor(Math.random()*wrongOpts.length)];
            }
            var confText = conf > 0.8 ? "très confiant" : conf > 0.5 ? "assez confiant" : "pas très sûr";
            // Trouver le texte de la réponse suggérée
            var sugLetter = LTRS[sugIdx];
            var sugText = btns[sugIdx].textContent.replace(LTRS[sugIdx]+'. ','');
            openModal('📞 Appel à un ami',
                fname + ' est ' + confText + '...\n\nIl pense que la réponse est :\n' + sugLetter + ' - ' + sugText, '');
        }
        else if (type === 'audience') {
            var pcts = [0,0,0,0];
            pcts[q.c] = 40 + Math.floor(Math.random()*30);
            var rem = 100 - pcts[q.c];
            var others = [0,1,2,3].filter(function(x){return x!==q.c;});
            for (var o = 0; o < others.length; o++) {
                if (o === others.length - 1) { pcts[others[o]] = rem; }
                else {
                    var val = Math.floor(Math.random() * (rem - (others.length - 1 - o)));
                    pcts[others[o]] = val;
                    rem -= val;
                }
            }
            var colors = ['#28a745','#17a2b8','#ffc107','#dc3545'];
            var barsHTML = '<div class="aud-bar">';
            for (var b = 0; b < 4; b++) {
                var c = pcts[b] > 15 ? '#fff' : '#333';
                barsHTML += '<div style="width:'+pcts[b]+'%;background:'+colors[b]+';color:'+c+'">'+LTRS[b]+': '+pcts[b]+'%</div>';
            }
            barsHTML += '</div>';
            openModal('👥 Sondage du public', 'Résultats du sondage :', barsHTML);
        }
    }

    // ===== FIN DE JEU =====
    function finishGame(won) {
        clearInterval(G.timer);
        G.over = true;

        var safeP = PALIERS.filter(function(m){ return m.safe && (m.q - 1) < G.curQ; });
        var safeVal = safeP.length > 0 ? safeP[safeP.length - 1].v : '0 pts';
        var finalVal = won ? PALIERS[14].v : safeVal;

        saveScore(finalVal, won);

        var rc = document.getElementById('resContent');
        var icon, title, msg;

        if (won) {
            icon = '🎉'; title = 'FÉLICITATIONS !';
            msg = 'Vous avez réussi les 15 questions !\nVous êtes prêt(e) pour la 2ème DCEP !';
        } else if (G.curQ >= 10) {
            icon = '🌟'; title = 'Excellent !';
            msg = 'Palier sécurisé Q10 atteint !\nScore garanti : ' + safeVal;
        } else if (G.curQ >= 5) {
            icon = '👍'; title = 'Bien joué !';
            msg = 'Premier palier sécurisé atteint !\nScore garanti : ' + safeVal;
        } else {
            icon = '📚'; title = 'Continuez vos révisions !';
            msg = 'Arrivé(e) à la question ' + (G.curQ + 1) + '/15.\nRévisez encore et réessayez !';
        }

        rc.innerHTML =
            '<div class="res-icon">'+icon+'</div>'+
            '<div class="res-title">'+title+'</div>'+
            '<div class="res-score">'+finalVal+'</div>'+
            '<div class="res-msg">'+msg+'</div>'+
            '<div class="stats-bar">'+
                '<div class="st-item"><div class="st-val">'+(G.curQ + (won ? 0 : 0))+'</div><div class="st-lbl">Questions</div></div>'+
                '<div class="st-item"><div class="st-val">'+G.level+'</div><div class="st-lbl">Niveau</div></div>'+
            '</div>';

        goTo('scr-result');
    }

    // ===== QUITTER =====
    function askQuit() {
        openModal('Quitter le jeu ?', 'Votre progression sera perdue.',
            '<button class="btn btn-sm" style="background:#dc3545;color:#fff;margin:5px" onclick="forceQuit()">Oui, quitter</button> '+
            '<button class="btn btn-sm btn-sec" style="margin:5px" onclick="closeModal()">Non, continuer</button>');
    }
    function forceQuit() {
        clearInterval(G.timer);
        G.over = true;
        closeModal();
        goTo('scr-home');
    }

    // ===== LEADERBOARD =====
    function getLB() {
        try { return JSON.parse(localStorage.getItem('pq_lb') || '[]'); } catch(e) { return []; }
    }

    function parseScoreVal(s) {
        if (!s) return 0;
        return parseInt(s.replace(/\s/g,'').replace(/pts/g,'')) || 0;
    }

    function saveScore(val, won) {
        var lb = getLB();
        lb.push({
            name: G.name,
            level: G.level,
            score: val,
            won: won,
            date: new Date().toLocaleDateString('fr-FR')
        });
        lb.sort(function(a,b){ return parseScoreVal(b.score) - parseScoreVal(a.score); });
        localStorage.setItem('pq_lb', JSON.stringify(lb.slice(0,50)));
    }

    function renderLB() {
        var lb = getLB();
        var tbody = document.getElementById('lbBody');
        var statsEl = document.getElementById('globStats');

        if (lb.length === 0) {
            tbody.innerHTML = '<tr><td colspan="5" style="text-align:center;color:#87ceeb;padding:30px">Aucun score. Jouez pour apparaître ici !</td></tr>';
            statsEl.innerHTML = '<div class="st-item"><div class="st-val">0</div><div class="st-lbl">Parties</div></div>';
            return;
        }

        statsEl.innerHTML =
            '<div class="st-item"><div class="st-val">'+lb.length+'</div><div class="st-lbl">Parties</div></div>'+
            '<div class="st-item"><div class="st-val">'+lb.filter(function(x){return x.won;}).length+'</div><div class="st-lbl">Victoires</div></div>'+
            '<div class="st-item"><div class="st-val">'+lb[0].name+'</div><div class="st-lbl">Meilleur joueur</div></div>';

        tbody.innerHTML = '';
        var limit = Math.min(lb.length, 20);
        for (var i = 0; i < limit; i++) {
            var e = lb[i];
            var rc = i===0 ? 'r1' : i===1 ? 'r2' : i===2 ? 'r3' : '';
            var medal = i===0 ? '🥇' : i===1 ? '🥈' : i===2 ? '🥉' : (i+1);
            var tr = document.createElement('tr');
            tr.innerHTML =
                '<td class="'+rc+'">'+medal+'</td>'+
                '<td>'+e.name+'</td>'+
                '<td>'+e.level+'</td>'+
                '<td class="'+rc+'">'+e.score+'</td>'+
                '<td>'+e.date+'</td>';
            tbody.appendChild(tr);
        }
    }

    function wipeLB() {
        if (confirm('Effacer tout le classement ?')) {
            localStorage.removeItem('pq_lb');
            renderLB();
            notify('Classement effacé !');
        }
    }

    // ===== INIT =====
    window.addEventListener('load', function() {
        var cards = document.querySelectorAll('.info-card, .rule-item');
        for (var i = 0; i < cards.length; i++) {
            (function(el, idx) {
                el.style.opacity = '0';
                el.style.transform = 'translateY(20px)';
                setTimeout(function() {
                    el.style.transition = 'all 0.6s ease';
                    el.style.opacity = '1';
                    el.style.transform = 'translateY(0)';
                }, idx * 80);
            })(cards[i], i);
        }
    });

    // Enter key support
    document.addEventListener('keydown', function(e) {
        if (e.key === 'Enter') {
            var loginScreen = document.getElementById('scr-login');
            if (loginScreen.classList.contains('active')) {
                launchGame();
            }
        }
    });
    </script>
</body>
</html>

