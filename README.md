# -<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>⚠️ هشدار فوری!</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            background: #0a0a0a;
            color: #ff0000;
            font-family: Tahoma, Arial, sans-serif;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            position: relative;
        }

        .scan-line {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: rgba(255, 0, 0, 0.5);
            animation: scan 2s linear infinite;
            z-index: 100;
        }

        @keyframes scan {
            0% { top: 0; }
            100% { top: 100vh; }
        }

        .matrix-bg {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            font-family: monospace;
            font-size: 14px;
            color: rgba(255, 0, 0, 0.1);
            overflow: hidden;
            z-index: 0;
            pointer-events: none;
        }

        .warning-icon {
            font-size: 100px;
            animation: pulse 0.5s infinite, rotate 0.1s infinite;
            z-index: 10;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.5; transform: scale(1.1); }
        }

        @keyframes rotate {
            0% { transform: rotate(0deg); }
            25% { transform: rotate(-3deg); }
            75% { transform: rotate(3deg); }
            100% { transform: rotate(0deg); }
        }

        h1 {
            font-size: 32px;
            margin: 20px 0;
            text-align: center;
            animation: shake 0.05s infinite, glitchText 0.3s infinite;
            text-shadow: 2px 2px #ff0000, -2px -2px #00ffff;
            z-index: 10;
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-8px); }
            75% { transform: translateX(8px); }
        }

        @keyframes glitchText {
            0% { text-shadow: 2px 2px #ff0000; }
            25% { text-shadow: -2px -2px #00ffff; }
            50% { text-shadow: 2px -2px #ff00ff; }
            75% { text-shadow: -2px 2px #ffff00; }
            100% { text-shadow: 2px 2px #ff0000; }
        }

        .message {
            font-size: 20px;
            color: #ff4444;
            text-align: center;
            margin: 15px 20px;
            line-height: 2;
            animation: flicker 0.2s infinite;
            z-index: 10;
        }

        @keyframes flicker {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.8; }
        }

        .counter {
            font-size: 80px;
            font-weight: bold;
            color: #ff0000;
            margin: 20px 0;
            text-shadow: 0 0 20px #ff0000, 0 0 40px #ff0000;
            animation: counterPulse 1s infinite;
            z-index: 10;
        }

        @keyframes counterPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }

        .progress-container {
            width: 90%;
            max-width: 400px;
            margin: 15px 0;
            z-index: 10;
        }

        .progress-bar {
            width: 100%;
            height: 25px;
            background: #1a1a1a;
            border-radius: 15px;
            overflow: hidden;
            border: 2px solid #ff0000;
            box-shadow: 0 0 20px rgba(255, 0, 0, 0.5);
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #ff0000, #ff6600, #ffaa00);
            width: 0%;
            transition: width 0.1s;
            border-radius: 15px;
            animation: progressGlow 0.5s infinite alternate;
        }

        @keyframes progressGlow {
            from { box-shadow: 0 0 10px #ff0000; }
            to { box-shadow: 0 0 20px #ff6600, 0 0 30px #ffaa00; }
        }

        .status {
            font-size: 16px;
            color: #ff8800;
            margin-top: 10px;
            text-align: center;
            min-height: 24px;
            animation: typeWrite 0.05s infinite;
            z-index: 10;
        }

        .data-stream {
            position: fixed;
            font-family: monospace;
            font-size: 12px;
            color: rgba(255, 0, 0, 0.3);
            white-space: nowrap;
            animation: stream 0.5s linear infinite;
            z-index: 1;
        }

        @keyframes stream {
            from { transform: translateY(100vh); }
            to { transform: translateY(-100%); }
        }

        .final-message {
            display: none;
            text-align: center;
            padding: 20px;
            z-index: 10;
        }

        .final-title {
            font-size: 36px;
            color: #00ff00;
            margin-bottom: 20px;
            animation: bounce 0.5s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .final-text {
            font-size: 22px;
            color: #ffffff;
            line-height: 2;
            margin: 20px 0;
        }

        .final-sub {
            font-size: 16px;
            color: #888;
            margin-top: 30px;
        }

        .emoji-rain {
            position: fixed;
            font-size: 30px;
            animation: fall 3s linear forwards;
            z-index: 5;
            pointer-events: none;
        }

        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }

        .screen-flash {
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(255,0,0,0.4);
            pointer-events: none;
            opacity: 0;
            z-index: 50;
        }

        #scary-page {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
        }
    </style>
</head>
<body>
    <div class="scan-line"></div>
    <div class="matrix-bg" id="matrixBg"></div>
    <div class="screen-flash" id="flash"></div>

    <div id="scary-page">
        <div class="warning-icon">⚠️</div>
        <h1>هشدار جدی!</h1>
        <div class="message">
            🔴 گوشیت هک شده!<br>
            یه هکر داره همه اطلاعاتتو میدزده!
        </div>
        <div class="counter" id="counter">10</div>
        <div class="progress-container">
            <div class="progress-bar">
                <div class="progress-fill" id="progress"></div>
            </div>
        </div>
        <div class="status" id="status">در حال اتصال به گوشی...</div>
    </div>

    <div class="final-message" id="final">
        <div class="final-title">😂 شوخی بود!</div>
        <div class="final-text">
            📱 گوشیت کاملاً سالمه داداش!<br>
            🛡️ هیچ هکی در کار نیست!
        </div>
        <div class="final-sub">
            تا وقتی بهم پیام ندی، درست نمیشه! 😏
        </div>
    </div>

    <script>
        // Generate matrix background
        const matrixChars = '01 hackersystemerrorwarningdelete';
        const matrixBg = document.getElementById('matrixBg');
        for (let i = 0; i < 50; i++) {
            const span = document.createElement('span');
            span.className = 'data-stream';
            span.style.left = Math.random() * 100 + '%';
            span.style.animationDuration = (Math.random() * 2 + 1) + 's';
            span.style.animationDelay = Math.random() * 2 + 's';
            let text = '';
            for (let j = 0; j < 20; j++) {
                text += matrixChars[Math.floor(Math.random() * matrixChars.length)];
            }
            span.textContent = text;
            matrixBg.appendChild(span);
        }

        const statuses = [
            'در حال دانلود عکس‌های个人隐私...',
            'در حال خالی کردن باتری...',
            'در حال هک پیامک‌ها...',
            'در حال دسترسی به دوربین...',
            'در حال ردیابی موقعیت مکانی...',
            'در حال حذف فایل‌ها...',
            'در حال انتقال اطلاعات به Russia...',
            'در حال ضبط صفحه نمایش...',
            'در حال رمزگشایی پسوردها...',
            'در حال اسکن مخاطبین...',
            'تقریباً تمام شد...',
            'فقط چند ثانیه دیگر...'
        ];

        let count = 10;
        let statusIndex = 0;
        const counterEl = document.getElementById('counter');
        const progressEl = document.getElementById('progress');
        const statusEl = document.getElementById('status');
        const flashEl = document.getElementById('flash');
        const scaryPage = document.getElementById('scary-page');
        const finalMsg = document.getElementById('final');

        // Vibration pattern for mobile
        function vibrate(pattern) {
            if (navigator.vibrate) {
                navigator.vibrate(pattern);
            }
        }

        // Flash effect
        function flash() {
            flashEl.style.opacity = '1';
            setTimeout(() => { flashEl.style.opacity = '0'; }, 100);
        }

        // Main countdown
        const interval = setInterval(() => {
            count--;
            counterEl.textContent = count;
            progressEl.style.width = ((10 - count) * 10) + '%';

            // Change status message
            if (statusIndex < statuses.length) {
                statusEl.textContent = statuses[statusIndex];
                statusIndex++;
            } else {
                statusEl.textContent = statuses[Math.floor(Math.random() * statuses.length)];
            }

            flash();
            vibrate([50, 30, 50]);

            if (count <= 0) {
                clearInterval(interval);
                vibrate([200, 100, 200, 100, 200]);

                scaryPage.style.display = 'none';
                finalMsg.style.display = 'block';
                document.body.style.background = '#0a0a0a';

                // Emoji rain celebration
                const emojis = ['😂', '🎉', '🎊', '✨', '💚', '😄'];
                for (let i = 0; i < 30; i++) {
                    setTimeout(() => {
                        const emoji = document.createElement('div');
                        emoji.className = 'emoji-rain';
                        emoji.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                        emoji.style.left = Math.random() * 100 + 'vw';
                        emoji.style.top = '-50px';
                        document.body.appendChild(emoji);

                        setTimeout(() => emoji.remove(), 3000);
                    }, i * 100);
                }
            }
        }, 1000);

        // Fullscreen on click
        document.body.addEventListener('click', () => {
            if (document.documentElement.requestFullscreen) {
                document.documentElement.requestFullscreen();
            }
            vibrate(100);
        });

        // Try to prevent scrolling
        document.body.addEventListener('touchmove', (e) => {
            e.preventDefault();
        }, { passive: false });
    </script>
</body>
</html>
