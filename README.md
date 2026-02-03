# Good-morning-my-love
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Good Morning Giselle</title>
    <style>
        * { box-sizing: border-box; }
        
        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            font-family: 'Helvetica Neue', Arial, sans-serif;
            background: linear-gradient(to bottom, #1a1a2e, #16213e);
            height: 100vh;
            width: 100vw;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: background 3s ease;
        }

        /* Container to keep everything scaled for mobile */
        #game-container {
            position: relative;
            width: 100%;
            height: 100%;
            max-width: 500px; /* Limits width on desktop but fills iPhone */
            overflow: hidden;
        }

        .ocean {
            position: absolute;
            bottom: 0;
            width: 100%;
            height: 25%;
            background: linear-gradient(to bottom, #1e3c72, #2a5298);
            z-index: 5;
            border-top: 2px solid rgba(255,255,255,0.1);
        }

        .sun {
            position: absolute;
            bottom: -80px;
            left: 50%;
            transform: translateX(-50%);
            width: 70px;
            height: 70px;
            background: radial-gradient(circle, #fff700, #ff8c00);
            border-radius: 50%;
            box-shadow: 0 0 40px #ff8c00;
            z-index: 2;
            transition: bottom 2s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        #ui {
            position: absolute;
            top: 10%;
            width: 100%;
            text-align: center;
            z-index: 10;
            color: white;
            padding: 0 20px;
        }

        .score-box {
            background: rgba(255, 255, 255, 0.15);
            padding: 10px;
            border-radius: 15px;
            backdrop-filter: blur(8px);
            display: inline-block;
            margin-top: 10px;
            border: 1px solid rgba(255,255,255,0.2);
        }

        .item {
            position: absolute;
            font-size: 35px;
            cursor: pointer;
            z-index: 15;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
            animation: float 2.5s linear forwards;
        }

        @keyframes float {
            from { opacity: 0; transform: translateY(0); }
            10% { opacity: 1; }
            90% { opacity: 1; }
            to { opacity: 0; transform: translateY(-50px); }
        }

        #final-message {
            display: none;
            position: relative;
            background: rgba(255, 255, 255, 0.95);
            margin: 0 20px;
            padding: 25px;
            border-radius: 25px;
            text-align: center;
            z-index: 20;
            color: #d63384;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            animation: slideUp 1s ease;
        }

        @keyframes slideUp {
            from { transform: translateY(100px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        h1 { font-size: 1.5rem; margin-bottom: 10px; }
        p { font-size: 1rem; line-height: 1.4; color: #444; }
    </style>
</head>
<body id="sky">

    <div id="game-container">
        <div class="sun" id="sun"></div>
        <div class="ocean"></div>

        <div id="ui">
            <h2 style="margin:0; font-size: 1.4rem;">Good Morning, Giselle ✨</h2>
            <div class="score-box">Hearts: <span id="score">0</span> / 5</div>
            <p style="font-size: 0.8rem; margin-top: 5px;">Catch hearts, avoid stars & flowers!</p>
        </div>

        <div id="final-message">
            <h1>You're my sunshine! ☀️</h1>
            <p>Good morning, my love! I hope you have an amazing day at work today.</p>
            <p>Remember that you are <strong>absolutely gorgeous</strong> and <strong>completely perfect</strong> in every single way.</p>
            <p>I love you so much!</p>
            <div style="font-size: 1.8rem; margin-top: 10px;">❤️ 💋 ❤️</div>
        </div>
    </div>

    <script>
        let score = 0;
        const scoreEl = document.getElementById('score');
        const sun = document.getElementById('sun');
        const sky = document.body;
        const finalMessage = document.getElementById('final-message');
        const ui = document.getElementById('ui');
        const container = document.getElementById('game-container');

        const emojis = {
            heart: '❤️',
            distractors: ['🌸', '⭐', '✨', '🌼']
        };

        function spawnItem() {
            if (score >= 5) return;

            const isHeart = Math.random() > 0.4;
            const item = document.createElement('div');
            item.className = 'item';
            item.innerHTML = isHeart ? emojis.heart : emojis.distractors[Math.floor(Math.random() * emojis.distractors.length)];
            
            // Constrain within the middle 80% of screen so nothing goes off-edge
            const x = Math.random() * (container.offsetWidth - 60) + 30;
            const y = Math.random() * (container.offsetHeight * 0.4) + (container.offsetHeight * 0.3);
            
            item.style.left = x + 'px';
            item.style.top = y + 'px';

            item.onclick = (e) => {
                e.stopPropagation();
                if (isHeart) {
                    score++;
                    updateSunrise();
                } else {
                    score = Math.max(0, score - 1);
                    updateSunrise();
                }
                scoreEl.innerText = score;
                item.remove();
                if (score >= 5) winGame();
            };

            container.appendChild(item);
            setTimeout(() => { if(item.parentNode) item.remove(); }, 2500);
        }

        function updateSunrise() {
            const sunPositions = ['-80px', '-20px', '40px', '100px', '160px', '250px'];
            const skyColors = [
                'linear-gradient(to bottom, #1a1a2e, #16213e)',
                'linear-gradient(to bottom, #2c3e50, #4a4e69)',
                'linear-gradient(to bottom, #4a4e69, #9a8c98)',
                'linear-gradient(to bottom, #ff9a9e, #fad0c4)',
                'linear-gradient(to bottom, #ffecd2, #fcb69f)',
                'linear-gradient(to bottom, #87CEEB, #E0F7FA)'
            ];
            
            sun.style.bottom = sunPositions[score];
            sky.style.background = skyColors[score];
        }

        function winGame() {
            ui.style.display = 'none';
            finalMessage.style.display = 'block';
            document.querySelectorAll('.item').forEach(i => i.remove());
        }

        setInterval(spawnItem, 1000);
    </script>
</body>
</html>
