<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>System Hack</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background: #000; color: #0f0; font-family: monospace;
            overflow: hidden; height: 100vh; display: flex;
            justify-content: center; align-items: center; text-align: center;
        }
        canvas { position: fixed; inset: 0; z-index: 1; opacity: 0.4; }
        .box {
            position: relative; z-index: 2; width: 90%; max-width: 520px;
            padding: 35px 25px; border: 2px solid #ff003c;
            background: rgba(15, 0, 5, 0.9); box-shadow: 0 0 30px #ff003c;
            animation: shake 0.4s infinite;
        }
        h1 { color: #ff003c; font-size: 2rem; text-shadow: 0 0 12px #ff003c; margin-bottom: 12px; }
        .log { color: #0f0; font-size: 0.95rem; direction: ltr; margin-bottom: 15px; height: 22px; }
        .bar-bg { width: 100%; height: 20px; background: #1a1a1a; border: 1px solid #ff003c; }
        .bar { width: 0%; height: 100%; background: linear-gradient(90deg, #ff003c, #ff7b00); transition: width 0.25s linear; }
        .pct { color: #fff; font-size: 1.2rem; margin-top: 10px; font-weight: bold; }
        #reveal { display: none; border-color: #00e5ff; box-shadow: 0 0 35px #00e5ff; animation: none; }
        #reveal h1 { color: #00e5ff; text-shadow: 0 0 12px #00e5ff; }
        @keyframes shake {
            0%, 100% { transform: translate(0, 0); }
            25% { transform: translate(-2px, 1px); }
            75% { transform: translate(2px, -1px); }
        }
    </style>
</head>
<body>
    <canvas id="bg"></canvas>
    <div class="box" id="hack">
        <h1>⚠ تم اختراق النظام ⚠</h1>
        <div class="log" id="log">&gt; Bypassing firewall...</div>
        <div class="bar-bg"><div class="bar" id="bar"></div></div>
        <div class="pct" id="pct">0%</div>
    </div>
    <div class="box" id="reveal">
        <h1>😎 لا تخاف، مجرد عرض!</h1>
        <p style="color:#fff; font-size:1.3rem;">تمت البرمجة بواسطة: مشعل (فانتوس)</p>
    </div>
    <script>
        const c = document.getElementById('bg'), x = c.getContext('2d');
        c.width = innerWidth; c.height = innerHeight;
        const drops = Array(Math.floor(c.width / 18)).fill(1);
        setInterval(() => {
            x.fillStyle = 'rgba(0,0,0,0.1)'; x.fillRect(0, 0, c.width, c.height);
            x.fillStyle = '#0f0'; x.font = '16px monospace';
            drops.forEach((y, i) => {
                x.fillText(Math.random() > 0.5 ? '1' : '0', i * 18, y * 18);
                drops[i] = y * 18 > c.height && Math.random() > 0.95 ? 0 : y + 1;
            });
        }, 45);
        const msgs = ['> Firewall disabled [OK]', '> Scanning ports...', '> Decrypting files...', '> Uploading data...'];
        const start = Date.now(), duration = 30000;
        const t = setInterval(() => {
            const p = Math.min(100, Math.floor(((Date.now() - start) / duration) * 100));
            bar.style.width = p + '%'; pct.tex
