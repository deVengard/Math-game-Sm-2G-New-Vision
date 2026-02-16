# Math-game-Sm-2G-New-Vision
Math game for children smartphone
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
    <title>🧮 Считалочка: игра на телефоне</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
        }
        body {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            min-height: 100vh;
            padding: 10px;
            display: flex;
            justify-content: center;
            align-items: flex-start;
        }
        .game-container {
            max-width: 500px;
            width: 100%;
            margin: 0 auto;
        }

        /* Меню режимов - адаптивное */
        .main-menu {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 8px;
            margin-bottom: 15px;
        }
        .menu-btn {
            background: rgba(255,255,255,0.15);
            border: 2px solid white;
            color: white;
            font-size: 1.2rem;
            font-weight: 700;
            padding: 12px 16px;
            border-radius: 40px;
            cursor: pointer;
            backdrop-filter: blur(10px);
            box-shadow: 0 4px 0 rgba(0,0,0,0.3);
            flex: 1 1 auto;
            min-width: 110px;
            text-align: center;
            -webkit-tap-highlight-color: transparent;
        }
        .menu-btn.active {
            background: #f6e58d;
            color: #1e3c72;
            transform: translateY(2px);
            box-shadow: 0 2px 0 rgba(0,0,0,0.3);
        }
        .menu-btn:active {
            transform: translateY(4px);
            box-shadow: 0 0px 0 rgba(0,0,0,0.3);
        }

        /* Основная панель */
        .game-panel {
            background: rgba(255,255,255,0.95);
            backdrop-filter: blur(8px);
            border-radius: 40px;
            padding: 20px 15px;
            border: 4px solid white;
            box-shadow: 0 15px 25px rgba(0,0,0,0.4);
        }

        /* Настройки - компактно для телефона */
        .global-settings {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 10px;
            background: #dfe9f3;
            padding: 15px 12px;
            border-radius: 40px;
            margin-bottom: 20px;
        }
        .badge {
            background: #34495e;
            color: white;
            font-weight: 700;
            font-size: 0.9rem;
            padding: 6px 14px;
            border-radius: 30px;
            border: 2px solid white;
            white-space: nowrap;
        }
        .digits-group, .ops-group {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }
        .digit-btn, .op-btn {
            background: white;
            border: 2px solid #2980b9;
            font-size: 1rem;
            font-weight: 700;
            padding: 8px 14px;
            border-radius: 40px;
            cursor: pointer;
            box-shadow: 0 3px 0 #a0bccf;
            -webkit-tap-highlight-color: transparent;
            min-width: 60px;
            text-align: center;
        }
        .op-btn {
            font-size: 1.6rem;
            width: 55px;
            height: 55px;
            padding: 0;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .digit-btn.active, .op-btn.active {
            background: #f1c40f;
            border-color: #e67e22;
            transform: translateY(2px);
            box-shadow: 0 1px 0 #b85e0a;
        }
        .multi-toggle {
            background: #9b59b6;
            color: white;
            font-size: 1rem;
            padding: 8px 16px;
            border-radius: 40px;
            border: 2px solid white;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 4px 0 #6c3483;
            margin-left: auto;
            white-space: nowrap;
        }
        .multi-toggle.active {
            background: #e67e22;
            transform: translateY(2px);
            box-shadow: 0 2px 0 #a04000;
        }

        /* Режимы */
        .classic-area, .competition-area, .blitz-area {
            display: none;
        }
        .classic-area.active, .competition-area.active, .blitz-area.active {
            display: block;
        }

        /* Классика - крупные элементы */
        .example-box {
            background: #2c3e50;
            color: white;
            font-size: 4rem;
            text-align: center;
            padding: 20px;
            border-radius: 50px;
            border: 5px solid #f1c40f;
            margin-bottom: 20px;
            word-break: break-word;
        }
        .input-block {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        .big-input {
            font-size: 2.5rem;
            width: 180px;
            text-align: center;
            border: 5px solid #3498db;
            border-radius: 50px;
            padding: 12px;
            font-weight: 700;
            outline: none;
        }
        .big-input:focus {
            border-color: #f1c40f;
        }
        .big-btn {
            background: #2ecc71;
            border: none;
            border-radius: 50px;
            font-size: 1.8rem;
            padding: 12px 30px;
            color: white;
            border: 4px solid white;
            box-shadow: 0 5px 0 #1e8b4c;
            cursor: pointer;
            font-weight: 700;
            -webkit-tap-highlight-color: transparent;
        }
        .big-btn:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #1e8b4c;
        }
        .feedback-message {
            font-size: 1.5rem;
            text-align: center;
            padding: 15px;
            border-radius: 40px;
            margin: 15px 0;
            font-weight: 600;
            min-height: 70px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            flex-wrap: wrap;
        }
        .icon-large {
            font-size: 2rem;
        }

        /* СОРЕВНОВАНИЕ - адаптивная сетка */
        .competition-grid {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        .player-card {
            background: #ecf0f1;
            border-radius: 40px;
            padding: 20px;
            border: 5px solid white;
        }
        .player1 .player-card {
            border-top: 10px solid #e74c3c;
        }
        .player2 .player-card {
            border-top: 10px solid #3498db;
        }
        .player-title {
            font-size: 2rem;
            font-weight: 700;
            text-align: center;
            margin-bottom: 10px;
        }
        .comp-example {
            font-size: 3.5rem;
            text-align: center;
            background: white;
            padding: 20px;
            border-radius: 40px;
            margin: 10px 0;
            border: 4px solid #7f8c8d;
        }
        .comp-input {
            font-size: 2.5rem;
            width: 100%;
            text-align: center;
            border: 5px solid #2c3e50;
            border-radius: 50px;
            padding: 12px;
            margin: 10px 0;
            outline: none;
        }
        .player-start-btn {
            background: #f39c12;
            color: white;
            font-size: 1.8rem;
            padding: 15px;
            border-radius: 50px;
            border: 4px solid white;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 6px 0 #b85e0a;
            width: 100%;
            margin: 10px 0;
            -webkit-tap-highlight-color: transparent;
        }
        .player-start-btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #b85e0a;
        }
        .comp-progress {
            font-size: 1.6rem;
            text-align: center;
            margin: 10px 0;
            font-weight: 600;
        }
        .player-timer {
            font-size: 2rem;
            font-family: monospace;
            background: #2c3e50;
            color: white;
            padding: 8px 15px;
            border-radius: 40px;
            text-align: center;
            margin: 10px 0;
        }
        .comp-winner {
            background: #f9ca24;
            font-size: 1.8rem;
            padding: 20px;
            border-radius: 40px;
            text-align: center;
            font-weight: 800;
            margin-top: 15px;
        }
        .comp-feedback {
            font-size: 1.6rem;
            text-align: center;
            padding: 8px;
            border-radius: 30px;
            margin-top: 8px;
            min-height: 50px;
        }

        /* БЛИЦ */
        .blitz-settings {
            background: #ecf0f1;
            border-radius: 40px;
            padding: 20px;
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            align-items: center;
            justify-content: center;
            margin-bottom: 20px;
        }
        .setting-item {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.3rem;
            font-weight: 600;
            flex-wrap: wrap;
            justify-content: center;
        }
        .setting-item input {
            font-size: 1.6rem;
            width: 80px;
            text-align: center;
            border: 4px solid #3498db;
            border-radius: 40px;
            padding: 8px;
            outline: none;
        }
        .blitz-start-btn {
            background: #27ae60;
            color: white;
            font-size: 1.8rem;
            padding: 15px 30px;
            border-radius: 50px;
            border: 4px solid white;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 6px 0 #1e8449;
            width: 100%;
        }
        .blitz-game-area {
            background: #f8f9fa;
            border-radius: 40px;
            padding: 20px;
            border: 5px solid white;
        }
        .blitz-header {
            display: flex;
            justify-content: space-between;
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 20px;
            flex-wrap: wrap;
            gap: 10px;
        }
        .blitz-timer {
            background: #2c3e50;
            color: white;
            padding: 8px 20px;
            border-radius: 40px;
            font-family: monospace;
        }
        .blitz-example {
            font-size: 4rem;
            text-align: center;
            background: white;
            padding: 20px;
            border-radius: 50px;
            border: 5px solid #f39c12;
            margin-bottom: 20px;
        }
        .blitz-input-block {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        .blitz-feedback {
            display: flex;
            justify-content: center;
            gap: 8px;
            font-size: 2.5rem;
            margin: 15px 0;
            min-height: 50px;
            flex-wrap: wrap;
        }

        .links {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        .links a {
            background: #2c3e50;
            color: white;
            padding: 12px 20px;
            border-radius: 40px;
            text-decoration: none;
            font-weight: 700;
            font-size: 1rem;
            border: 2px solid white;
            box-shadow: 0 4px 0 #1a242f;
            flex: 1 1 auto;
            text-align: center;
        }

        /* Убираем стрелки у number input */
        input[type=number]::-webkit-inner-spin-button, 
        input[type=number]::-webkit-outer-spin-button { 
            -webkit-appearance: none; 
            margin: 0; 
        }
        input[type=number] {
            -moz-appearance: textfield;
            appearance: textfield;
        }
    </style>
</head>
<body>
<div class="game-container">
    <div class="main-menu">
        <div class="menu-btn active" data-mode="classic">📚 Классика</div>
        <div class="menu-btn" data-mode="competition">🏆 1vs1</div>
        <div class="menu-btn" data-mode="blitz">⚡ Блиц</div>
    </div>

    <div class="game-panel">
        <!-- Общие настройки -->
        <div class="global-settings">
            <span class="badge">Числа</span>
            <div class="digits-group">
                <span class="digit-btn active" data-digits="1">1</span>
                <span class="digit-btn" data-digits="2">2</span>
                <span class="digit-btn" data-digits="3">3</span>
            </div>
            <span class="badge">Действия</span>
            <div class="ops-group">
                <span class="op-btn active" data-op="+">+</span>
                <span class="op-btn" data-op="-">−</span>
                <span class="op-btn" data-op="×">×</span>
                <span class="op-btn" data-op="÷">÷</span>
            </div>
            <span class="multi-toggle" id="multiToggle">🌈</span>
        </div>

        <!-- Классика -->
        <div id="classicMode" class="classic-area active">
            <div class="example-box" id="classicExample">5 + 3</div>
            <div class="input-block">
                <input type="number" id="classicAnswer" class="big-input" placeholder="?" inputmode="numeric" autofocus>
                <button class="big-btn" id="classicCheck">✅</button>
            </div>
            <div class="feedback-message" id="classicFeedback">➡️ Введи ответ</div>
        </div>

        <!-- Соревнование -->
        <div id="competitionMode" class="competition-area">
            <div class="competition-grid">
                <!-- Игрок 1 -->
                <div class="player-card player1">
                    <div class="player-title">🔴 ИГРОК 1</div>
                    <div class="comp-example" id="p1Example">5 + 3</div>
                    <input type="number" id="p1Input" class="comp-input" placeholder="ответ" inputmode="numeric" disabled>
                    <button class="player-start-btn" id="p1StartBtn">🚀 СТАРТ</button>
                    <div class="comp-progress" id="p1Progress">0/0 (10)</div>
                    <div class="player-timer" id="p1Timer">0.0 с</div>
                    <div class="comp-feedback" id="p1Feedback"></div>
                </div>
                <!-- Игрок 2 -->
                <div class="player-card player2">
                    <div class="player-title">🔵 ИГРОК 2</div>
                    <div class="comp-example" id="p2Example">7 - 2</div>
                    <input type="number" id="p2Input" class="comp-input" placeholder="ответ" inputmode="numeric" disabled>
                    <button class="player-start-btn" id="p2StartBtn">🚀 СТАРТ</button>
                    <div class="comp-progress" id="p2Progress">0/0 (10)</div>
                    <div class="player-timer" id="p2Timer">0.0 с</div>
                    <div class="comp-feedback" id="p2Feedback"></div>
                </div>
            </div>
            <div class="comp-winner" id="compWinner">🏆 Нажми СТАРТ</div>
        </div>

        <!-- Блиц -->
        <div id="blitzMode" class="blitz-area">
            <div class="blitz-settings">
                <div class="setting-item">
                    <span>📋</span>
                    <input type="number" id="blitzTaskCount" min="1" max="30" value="10">
                </div>
                <div class="setting-item">
                    <span>⏱️</span>
                    <input type="number" id="blitzTimeLimit" min="3" max="60" value="10">
                </div>
                <button class="blitz-start-btn" id="blitzStartBtn">🚀 Старт</button>
            </div>
            
            <div id="blitzGameArea" class="blitz-game-area" style="display: none;">
                <div class="blitz-header">
                    <span><span id="blitzCurrentNum">1</span>/<span id="blitzTotalTasks">10</span></span>
                    <span class="blitz-timer" id="blitzTimerDisplay">00:10</span>
                </div>
                <div class="blitz-example" id="blitzExample">5 + 3</div>
                <div class="blitz-input-block">
                    <input type="number" id="blitzInput" class="big-input" placeholder="?" inputmode="numeric">
                    <button class="big-btn" id="blitzAnswerBtn">✅</button>
                </div>
                <div class="blitz-feedback" id="blitzFeedback"></div>
                <div class="feedback-message" id="blitzMessage"></div>
            </div>
        </div>

        <div class="links">
            <a href="https://pages.github.com/" target="_blank">GitHub</a>
            <a href="https://app.netlify.com/drop" target="_blank">Netlify</a>
        </div>
    </div>
</div>

<script>
    (function() {
        // ========== ОБЩЕЕ ==========
        let currentDigits = 1;
        let selectedOps = new Set(['+']);
        let multiMode = false;

        let classicCurrentExample = { text: '5 + 3', answer: 8 };

        let compState = {
            p1: { active: false, correctCount: 0, totalTasks: 0, currentTask: null, time: 0, timer: null, done: false },
            p2: { active: false, correctCount: 0, totalTasks: 0, currentTask: null, time: 0, timer: null, done: false }
        };

        let blitzState = {
            active: false, tasks: [], currentIdx: 0, correct: 0, wrong: 0,
            timeLeft: 10, timer: null, totalTasks: 10, timeLimit: 10, feedback: []
        };

        // ========== ФУНКЦИИ ==========
        function getRandomInt(min, max) {
            return Math.floor(Math.random() * (max - min + 1)) + min;
        }

        function generateNumber(digits) {
            if (digits === 1) return getRandomInt(1, 9);
            if (digits === 2) return getRandomInt(10, 99);
            return getRandomInt(100, 999);
        }

        function getRandomOp() {
            if (selectedOps.size === 0) return '+';
            const arr = Array.from(selectedOps);
            return arr[Math.floor(Math.random() * arr.length)];
        }

        function generateExample() {
            let op = multiMode ? getRandomOp() : Array.from(selectedOps)[0] || '+';
            let a, b, answer;

            if (op === '+') {
                a = generateNumber(currentDigits);
                b = generateNumber(currentDigits);
                answer = a + b;
            } else if (op === '-') {
                a = generateNumber(currentDigits);
                b = generateNumber(currentDigits);
                if (a < b) [a, b] = [b, a];
                answer = a - b;
            } else if (op === '×') {
                a = generateNumber(currentDigits);
                b = (currentDigits === 3) ? getRandomInt(2, 15) : (currentDigits === 2) ? getRandomInt(2, 12) : getRandomInt(2, 9);
                answer = a * b;
            } else {
                if (currentDigits === 1) {
                    b = getRandomInt(2, 9);
                    answer = getRandomInt(2, 9);
                } else if (currentDigits === 2) {
                    b = getRandomInt(3, 12);
                    answer = getRandomInt(3, 12);
                } else {
                    b = getRandomInt(5, 20);
                    answer = getRandomInt(5, 20);
                }
                a = b * answer;
            }
            return { text: `${a} ${op} ${b}`, answer, op };
        }

        function updateSettingsUI() {
            document.querySelectorAll('.digit-btn').forEach(btn => {
                btn.classList.toggle('active', parseInt(btn.dataset.digits) === currentDigits);
            });
            document.querySelectorAll('.op-btn').forEach(btn => {
                btn.classList.toggle('active', selectedOps.has(btn.dataset.op));
            });
            document.getElementById('multiToggle').classList.toggle('active', multiMode);
        }

        // ========== КЛАССИКА ==========
        function updateClassicExample() {
            classicCurrentExample = generateExample();
            document.getElementById('classicExample').innerText = classicCurrentExample.text;
        }

        function showClassicFeedback(isCorrect) {
            const fb = document.getElementById('classicFeedback');
            if (isCorrect) {
                fb.className = 'feedback-message correct-feedback';
                fb.innerHTML = '<span class="icon-large">✅</span> Правильно! <span class="icon-large">✅</span>';
            } else {
                fb.className = 'feedback-message wrong-feedback';
                fb.innerHTML = `<span class="icon-large">❌</span> Ответ: ${classicCurrentExample.answer} <span class="icon-large">❌</span>`;
            }
        }

        function handleClassicAnswer() {
            const input = document.getElementById('classicAnswer');
            const val = parseInt(input.value);
            if (isNaN(val)) {
                showClassicFeedback(false);
                input.value = '';
                input.focus();
                return;
            }
            showClassicFeedback(val === classicCurrentExample.answer);
            updateClassicExample();
            input.value = '';
            input.focus();
        }

        // ========== СОРЕВНОВАНИЕ ==========
        function startPlayer(playerNum) {
            if (playerNum === 1) {
                if (compState.p1.active || compState.p1.done || compState.p2.active) return;
            } else {
                if (compState.p2.active || compState.p2.done || compState.p1.active) return;
            }

            const firstTask = generateExample();

            if (playerNum === 1) {
                compState.p1.correctCount = 0;
                compState.p1.totalTasks = 0;
                compState.p1.currentTask = firstTask;
                compState.p1.time = 0;
                compState.p1.active = true;
                compState.p1.done = false;

                document.getElementById('p1Example').innerText = firstTask.text;
                document.getElementById('p1Input').disabled = false;
                document.getElementById('p1Input').value = '';
                document.getElementById('p1StartBtn').disabled = true;
                document.getElementById('p1Progress').innerText = `0/0 (10)`;
                document.getElementById('p1Feedback').innerHTML = '';
                document.getElementById('p2StartBtn').disabled = true;

                setTimeout(() => document.getElementById('p1Input').focus(), 100);

                if (compState.p1.timer) clearInterval(compState.p1.timer);
                compState.p1.timer = setInterval(() => {
                    compState.p1.time += 0.1;
                    document.getElementById('p1Timer').innerText = compState.p1.time.toFixed(1) + ' с';
                }, 100);
            } else {
                compState.p2.correctCount = 0;
                compState.p2.totalTasks = 0;
                compState.p2.currentTask = firstTask;
                compState.p2.time = 0;
                compState.p2.active = true;
                compState.p2.done = false;

                document.getElementById('p2Example').innerText = firstTask.text;
                document.getElementById('p2Input').disabled = false;
                document.getElementById('p2Input').value = '';
                document.getElementById('p2StartBtn').disabled = true;
                document.getElementById('p2Progress').innerText = `0/0 (10)`;
                document.getElementById('p2Feedback').innerHTML = '';
                document.getElementById('p1StartBtn').disabled = true;

                setTimeout(() => document.getElementById('p2Input').focus(), 100);

                if (compState.p2.timer) clearInterval(compState.p2.timer);
                compState.p2.timer = setInterval(() => {
                    compState.p2.time += 0.1;
                    document.getElementById('p2Timer').innerText = compState.p2.time.toFixed(1) + ' с';
                }, 100);
            }
        }

        function handlePlayerAnswer(playerNum) {
            if (playerNum === 1) {
                if (!compState.p1.active) return;
                const input = document.getElementById('p1Input');
                const val = parseInt(input.value);
                if (isNaN(val)) {
                    document.getElementById('p1Feedback').innerHTML = '❌ Введите число!';
                    input.value = '';
                    input.focus();
                    return;
                }

                const task = compState.p1.currentTask;
                compState.p1.totalTasks++;

                if (val === task.answer) {
                    document.getElementById('p1Feedback').innerHTML = '✅';
                    compState.p1.correctCount++;
                    document.getElementById('p1Progress').innerText = `${compState.p1.correctCount}/${compState.p1.totalTasks} (10)`;

                    if (compState.p1.correctCount >= 10) {
                        compState.p1.active = false;
                        compState.p1.done = true;
                        clearInterval(compState.p1.timer);
                        document.getElementById('p1Input').disabled = true;
                        document.getElementById('p1Progress').innerText = `${compState.p1.correctCount}/${compState.p1.totalTasks} ✅`;
                        if (!compState.p2.done) document.getElementById('p2StartBtn').disabled = false;
                        checkCompetitionEnd();
                    } else {
                        compState.p1.currentTask = generateExample();
                        document.getElementById('p1Example').innerText = compState.p1.currentTask.text;
                    }
                } else {
                    document.getElementById('p1Feedback').innerHTML = `❌ ${task.answer}`;
                    document.getElementById('p1Progress').innerText = `${compState.p1.correctCount}/${compState.p1.totalTasks} (10)`;
                    compState.p1.currentTask = generateExample();
                    document.getElementById('p1Example').innerText = compState.p1.currentTask.text;
                }
                input.value = '';
                input.focus();
            } else {
                if (!compState.p2.active) return;
                const input = document.getElementById('p2Input');
                const val = parseInt(input.value);
                if (isNaN(val)) {
                    document.getElementById('p2Feedback').innerHTML = '❌ Введите число!';
                    input.value = '';
                    input.focus();
                    return;
                }

                const task = compState.p2.currentTask;
                compState.p2.totalTasks++;

                if (val === task.answer) {
                    document.getElementById('p2Feedback').innerHTML = '✅';
                    compState.p2.correctCount++;
                    document.getElementById('p2Progress').innerText = `${compState.p2.correctCount}/${compState.p2.totalTasks} (10)`;

                    if (compState.p2.correctCount >= 10) {
                        compState.p2.active = false;
                        compState.p2.done = true;
                        clearInterval(compState.p2.timer);
                        document.getElementById('p2Input').disabled = true;
                        document.getElementById('p2Progress').innerText = `${compState.p2.correctCount}/${compState.p2.totalTasks} ✅`;
                        if (!compState.p1.done) document.getElementById('p1StartBtn').disabled = false;
                        checkCompetitionEnd();
                    } else {
                        compState.p2.currentTask = generateExample();
                        document.getElementById('p2Example').innerText = compState.p2.currentTask.text;
                    }
                } else {
                    document.getElementById('p2Feedback').innerHTML = `❌ ${task.answer}`;
                    document.getElementById('p2Progress').innerText = `${compState.p2.correctCount}/${compState.p2.totalTasks} (10)`;
                    compState.p2.currentTask = generateExample();
                    document.getElementById('p2Example').innerText = compState.p2.currentTask.text;
                }
                input.value = '';
                input.focus();
            }
        }

        function checkCompetitionEnd() {
            if (compState.p1.done && compState.p2.done) {
                let winner = compState.p1.time < compState.p2.time ? '🏆 Игрок 1!' :
                            compState.p2.time < compState.p1.time ? '🏆 Игрок 2!' : '🤝 Ничья!';
                document.getElementById('compWinner').innerHTML = `${winner}<br>⏱️ ${compState.p1.time.toFixed(1)}с / ${compState.p2.time.toFixed(1)}с`;
                
                document.getElementById('p1StartBtn').disabled = false;
                document.getElementById('p2StartBtn').disabled = false;
                compState.p1.done = false; compState.p2.done = false;
                compState.p1.active = false; compState.p2.active = false;
                
                document.getElementById('p1Progress').innerText = '0/0 (10)';
                document.getElementById('p2Progress').innerText = '0/0 (10)';
                document.getElementById('p1Timer').innerText = '0.0 с';
                document.getElementById('p2Timer').innerText = '0.0 с';
                document.getElementById('p1Example').innerText = '5 + 3';
                document.getElementById('p2Example').innerText = '7 - 2';
                document.getElementById('p1Feedback').innerHTML = '';
                document.getElementById('p2Feedback').innerHTML = '';
            }
        }

        // ========== БЛИЦ ==========
        function startBlitz() {
            blitzState.totalTasks = parseInt(document.getElementById('blitzTaskCount').value) || 10;
            blitzState.timeLimit = parseInt(document.getElementById('blitzTimeLimit').value) || 10;
            blitzState.tasks = [];
            for (let i = 0; i < blitzState.totalTasks; i++) blitzState.tasks.push(generateExample());
            
            blitzState.currentIdx = 0;
            blitzState.correct = 0;
            blitzState.wrong = 0;
            blitzState.feedback = [];
            blitzState.active = true;
            blitzState.timeLeft = blitzState.timeLimit;
            
            document.getElementById('blitzGameArea').style.display = 'block';
            document.getElementById('blitzMessage').innerHTML = '';
            document.getElementById('blitzTotalTasks').innerText = blitzState.totalTasks;
            document.getElementById('blitzCurrentNum').innerText = 1;
            document.getElementById('blitzExample').innerText = blitzState.tasks[0].text;
            document.getElementById('blitzInput').value = '';
            setTimeout(() => document.getElementById('blitzInput').focus(), 100);
            
            if (blitzState.timer) clearInterval(blitzState.timer);
            blitzState.timer = setInterval(() => {
                if (!blitzState.active) return;
                blitzState.timeLeft--;
                document.getElementById('blitzTimerDisplay').innerText = '00:' + (blitzState.timeLeft < 10 ? '0' : '') + blitzState.timeLeft;
                
                if (blitzState.timeLeft <= 0) {
                    blitzState.wrong++;
                    blitzState.feedback.push('❌');
                    document.getElementById('blitzFeedback').innerHTML = blitzState.feedback.map(f => 
                        `<span class="${f === '✅' ? 'correct-icon' : 'wrong-icon'}">${f}</span>`
                    ).join(' ');
                    
                    document.getElementById('blitzMessage').className = 'feedback-message wrong-feedback';
                    document.getElementById('blitzMessage').innerHTML = `❌ ${blitzState.tasks[blitzState.currentIdx].answer}`;
                    
                    blitzState.currentIdx++;
                    if (blitzState.currentIdx < blitzState.totalTasks) {
                        blitzState.timeLeft = blitzState.timeLimit;
                        document.getElementById('blitzCurrentNum').innerText = blitzState.currentIdx + 1;
                        document.getElementById('blitzExample').innerText = blitzState.tasks[blitzState.currentIdx].text;
                        document.getElementById('blitzInput').value = '';
                        document.getElementById('blitzInput').focus();
                    } else finishBlitz();
                }
            }, 1000);
        }

        function handleBlitzAnswer() {
            if (!blitzState.active) return;
            const val = parseInt(document.getElementById('blitzInput').value);
            if (isNaN(val)) {
                document.getElementById('blitzMessage').innerHTML = '❌ Введите число!';
                document.getElementById('blitzInput').focus();
                return;
            }
            
            const task = blitzState.tasks[blitzState.currentIdx];
            if (val === task.answer) {
                blitzState.correct++;
                blitzState.feedback.push('✅');
            } else {
                blitzState.wrong++;
                blitzState.feedback.push('❌');
            }
            
            document.getElementById('blitzFeedback').innerHTML = blitzState.feedback.map(f => 
                `<span class="${f === '✅' ? 'correct-icon' : 'wrong-icon'}">${f}</span>`
            ).join(' ');
            
            document.getElementById('blitzMessage').className = 'feedback-message ' + 
                (val === task.answer ? 'correct-feedback' : 'wrong-feedback');
            document.getElementById('blitzMessage').innerHTML = val === task.answer ? 
                '✅ Правильно!' : `❌ ${task.answer}`;
            
            blitzState.currentIdx++;
            if (blitzState.currentIdx < blitzState.totalTasks) {
                blitzState.timeLeft = blitzState.timeLimit;
                document.getElementById('blitzCurrentNum').innerText = blitzState.currentIdx + 1;
                document.getElementById('blitzExample').innerText = blitzState.tasks[blitzState.currentIdx].text;
                document.getElementById('blitzInput').value = '';
                document.getElementById('blitzInput').focus();
            } else finishBlitz();
        }

        function finishBlitz() {
            blitzState.active = false;
            clearInterval(blitzState.timer);
            const percent = (blitzState.correct / blitzState.totalTasks) * 100;
            let grade = '1 💔';
            if (percent >= 100) grade = '5 🏆';
            else if (percent >= 80) grade = '4 👍';
            else if (percent >= 60) grade = '3 😐';
            else if (percent >= 40) grade = '2 👎';
            
            document.getElementById('blitzMessage').innerHTML = `
                <h2>🏁 Финиш!</h2>
                ✅ ${blitzState.correct}/${blitzState.totalTasks}<br>
                📊 ${percent.toFixed(0)}%<br>
                <span style="font-size:2.5rem;">${grade}</span>
            `;
        }

        // ========== ИНИЦИАЛИЗАЦИЯ ==========
        window.addEventListener('load', () => {
            updateSettingsUI();
            updateClassicExample();

            document.querySelectorAll('.menu-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('.menu-btn').forEach(b => b.classList.remove('active'));
                    btn.classList.add('active');
                    document.querySelectorAll('.classic-area, .competition-area, .blitz-area').forEach(el => {
                        el.classList.remove('active');
                    });
                    document.getElementById(btn.dataset.mode + 'Mode').classList.add('active');
                    setTimeout(() => {
                        if (btn.dataset.mode === 'classic') document.getElementById('classicAnswer').focus();
                    }, 200);
                });
            });

            document.querySelectorAll('.digit-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    currentDigits = parseInt(btn.dataset.digits);
                    updateSettingsUI();
                    updateClassicExample();
                });
            });

            document.querySelectorAll('.op-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    const op = btn.dataset.op;
                    if (multiMode) {
                        if (selectedOps.has(op) && selectedOps.size > 1) selectedOps.delete(op);
                        else if (!selectedOps.has(op)) selectedOps.add(op);
                    } else {
                        selectedOps.clear();
                        selectedOps.add(op);
                    }
                    updateSettingsUI();
                    updateClassicExample();
                });
            });

            document.getElementById('multiToggle').addEventListener('click', () => {
                multiMode = !multiMode;
                if (!multiMode && selectedOps.size > 1) {
                    const first = Array.from(selectedOps)[0];
                    selectedOps.clear();
                    selectedOps.add(first);
                }
                updateSettingsUI();
                updateClassicExample();
            });

            document.getElementById('classicCheck').addEventListener('click', handleClassicAnswer);
            document.getElementById('classicAnswer').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') handleClassicAnswer();
            });

            document.getElementById('p1StartBtn').addEventListener('click', () => startPlayer(1));
            document.getElementById('p2StartBtn').addEventListener('click', () => startPlayer(2));
            document.getElementById('p1Input').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') handlePlayerAnswer(1);
            });
            document.getElementById('p2Input').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') handlePlayerAnswer(2);
            });

            document.getElementById('blitzStartBtn').addEventListener('click', startBlitz);
            document.getElementById('blitzAnswerBtn').addEventListener('click', handleBlitzAnswer);
            document.getElementById('blitzInput').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') handleBlitzAnswer();
            });
        });
    })();
</script>
</body>
</html>
