# kpop
venha trocar seus fotocards
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>K-Pop Photocard Trading 💜</title>
    <style>
        :root {
            --bg-beige: #f7f4ef;
            --heart-pink: #ffb3c1;
            --btn-green: #c1fba4;
            --btn-red: #ffb3c1;
            --text-cozy: #5c4f43;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Comic Sans MS', 'Chalkboard SE', sans-serif;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--bg-beige);
            color: var(--text-cozy);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            overflow: hidden;
            padding: 15px;
        }

        /* TELA DE INÍCIO K-POP */
        .overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: var(--bg-beige);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 3000;
            text-align: center;
            padding: 20px;
        }

        .title-kawaii {
            font-size: 26px;
            color: #8e7d6b;
            margin-bottom: 25px;
            padding: 0 10px;
            line-height: 1.4;
            text-shadow: 1px 1px #fff;
        }

        /* Moldura de Coração */
        .heart-frame {
            position: relative;
            width: 240px;
            height: 240px;
            background: var(--heart-pink);
            clip-path: path('M12 4.419C12.448 3.966 14.156 2.5 16.5 2.5 19.5 2.5 22 5 22 8c0 4.757-5.188 8.414-9.458 11.758L12 20l-.542-.424C7.188 16.414 2 12.757 2 8c0-3 2.5-5 5.5-5 2.344 0 4.052 1.466 4.5 1.919z');
            transform: scale(11); /* Ajuste de escala para o clip-path preencher a div */
            margin-bottom: 30px;
            display: flex;
            justify-content: center;
            align-items: center;
            box-shadow: 0 8px 20px rgba(0,0,0,0.05);
        }

        /* Container real da foto para burlar a distorção do clip-path */
        .photo-container {
            position: relative;
            width: 220px;
            height: 220px;
            margin-bottom: 25px;
        }

        .photo-container svg {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0; left: 0;
            z-index: 1;
        }

        .tae-photo {
            position: absolute;
            width: 70%;
            height: 70%;
            top: 13%;
            left: 15%;
            object-fit: cover;
            border-radius: 50%;
            z-index: 2;
        }

        .btn-start {
            background: #e6dfd3;
            color: var(--text-cozy);
            border: 3px solid #fff;
            padding: 12px 40px;
            font-size: 18px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 6px 12px rgba(0,0,0,0.05);
            cursor: pointer;
        }

        /* ÁREA DO JOGO DE TROCA */
        .trading-table {
            width: 100%;
            max-width: 360px;
            display: flex;
            flex-direction: column;
            gap: 15px;
            align-items: center;
        }

        .board {
            width: 100%;
            background: #fff;
            border-radius: 25px;
            padding: 15px;
            border: 4px solid #f0ede6;
            box-shadow: 0 10px 20px rgba(0,0,0,0.04);
            display: flex;
            justify-content: space-around;
            min-height: 140px;
            align-items: center;
        }

        .side {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 5px;
            width: 45%;
        }

        .side h3 { font-size: 14px; color: #a39587; }

        .slots {
            width: 100%;
            min-height: 100px;
            background: #faf9f6;
            border-radius: 15px;
            border: 2px dashed #d6cfc7;
            display: flex;
            flex-wrap: wrap;
            gap: 5px;
            padding: 5px;
            justify-content: center;
            align-items: center;
        }

        /* Estilo do Photocard Mini no Tabuleiro */
        .pc-mini {
            width: 45px;
            height: 65px;
            background: #e1dad0;
            border-radius: 6px;
            border: 2px solid #fff;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 10px;
            font-weight: bold;
            color: #fff;
            background-size: cover;
            background-position: center;
        }

        /* Painel de Controle Pop It (Mais, Aceitar, Recusar) */
        .action-buttons {
            display: flex;
            gap: 15px;
            width: 100%;
            justify-content: center;
        }

        .btn-action {
            width: 65px;
            height: 65px;
            border-radius: 50%;
            border: 3px solid #fff;
            font-size: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 6px 12px rgba(0,0,0,0.06);
            color: white;
            font-weight: bold;
        }

        .btn-add { background: #bbeeaa; color: #52b788; }
        .btn-accept { background: #b5e2fa; color: #4a90e2; }
        .btn-decline { background: #ffb3c1; color: #ff4d6d; }

        .btn-action:active { transform: scale(0.9); }

        /* Esconder o player do YT de forma segura */
        #yt-player {
            position: absolute;
            width: 1px; height: 1px;
            opacity: 0; pointer-events: none;
        }
    </style>
</head>
<body>

    <!-- Iframe escondido para tocar a trilha do YouTube -->
    <div id="yt-player">
        <iframe id="music-stream" src="https://www.youtube.com/embed/9Y-GpyEhAkg?enablejsapi=1" allow="autoplay"></iframe>
    </div>

    <!-- Capa Diva de Início -->
    <div id="startOverlay" class="overlay">
        <h1 class="title-kawaii">vamos trocar photocards juntas diva?? 💖</h1>
        
        <div class="photo-container">
            <!-- Coração Perfeito em SVG para moldura -->
            <svg viewBox="0 0 24 24" fill="#ffb3c1">
                <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
            </svg>
            <!-- Sua foto referenciada -->
            <img class="tae-photo" src="1000164079.jpg" alt="Taehyung">
        </div>

        <button class="btn-start" onclick="initGame()">Bora! ✨</button>
    </div>

    <!-- Tela do Jogo -->
    <div class="trading-table">
        <h2 style="font-size: 18px; color: #8e7d6b;">Mesa de Trocas 🃏</h2>
        
        <div class="board">
            <div class="side">
                <h3>Seu Lado 👑</h3>
                <div class="slots" id="my-slots"></div>
            </div>
            <div style="font-size: 24px; color: #d6cfc7;">🤝</div>
            <div class="side">
                <h3>Diva 💅</h3>
                <div class="slots" id="diva-slots"></div>
            </div>
        </div>

        <div class="action-buttons">
            <div class="btn-action btn-add" onclick="addCard()" title="Adicionar Photocard">➕</div>
            <div class="btn-action btn-accept" onclick="acceptTrade()" title="Aceitar Troca">✔️</div>
            <div class="btn-action btn-decline" onclick="declineTrade()" title="Recusar/Pedir Mais">❌</div>
        </div>
    </div>

    <script>
        // Sistema de som de patinho sintetizado (Quack!)
        function playQuackSound() {
            try {
                const ctx = new (window.AudioContext || window.webkitAudioContext)();
                
                // Oscilador principal do quack
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(350, ctx.currentTime); // Tom do pato
                osc.frequency.exponentialRampToValueAtTime(180, ctx.currentTime + 0.15);
                
                gain.gain.setValueAtTime(0.3, ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.15);
                
                osc.connect(gain);
                gain.connect(ctx.destination);
                
                osc.start();
                osc.stop(ctx.currentTime + 0.15);
            } catch(e) {
                console.log("Áudio não suportado");
            }
        }

        // Liga a música e tira a capa
        function initGame() {
            playQuackSound();
            document.getElementById("startOverlay").style.display = "none";
            
            // Força o play no player do YouTube mandando uma mensagem para a API deles
            const iframe = document.getElementById("music-stream");
            iframe.src += "&autoplay=1";
            
            // Começa com a Diva colocando um card aleatório
            setTimeout(divaOffers, 600);
        }

        function addCard() {
            playQuackSound();
            const mySlots = document.getElementById("my-slots");
            
            if(mySlots.children.length >= 4) return;

            const card = document.createElement("div");
            card.className = "pc-mini";
            card.style.backgroundColor = "#ffcad4";
            card.innerText = "V ✨";
            mySlots.appendChild(card);

            // Resposta automática da Diva quando você adiciona algo
            if (Math.random() > 0.3) {
                setTimeout(divaOffers, 800);
            }
        }

        function divaOffers() {
            const divaSlots = document.getElementById("diva-slots");
            if(divaSlots.children.length >= 4) return;

            const card = document.createElement("div");
            card.className = "pc-mini";
            // Usa a própria imagem do Taehyung como o Photocard que a diva oferece!
            card.style.backgroundImage = "url('1000164079.jpg')";
            divaSlots.appendChild(card);
        }

        function acceptTrade() {
            playQuackSound();
            alert("Troca feita com sucesso, diva! Arrasou! 💜");
            resetTable();
        }

        function declineTrade() {
            playQuackSound();
            alert("Diva recusou ou pediu mais itens! 💅");
            resetTable();
            setTimeout(divaOffers, 600);
        }

        function resetTable() {
            document.getElementById("my-slots").innerHTML = "";
            document.getElementById("diva-slots").innerHTML = "";
        }
    </script>
</body>
</html>
