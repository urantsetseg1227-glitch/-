<!DOCTYPE html>
<html lang="mn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Захидал нээх үү?</title>
    <style>
        /* Ерөнхий загвар */
        body {
            margin: 0;
            padding: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(to bottom, #ffafbd, #ffc3a0);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            position: relative;
        }

        /* Хөвж буй зүрхнүүд */
        .heart {
            position: absolute;
            color: rgba(255, 105, 180, 0.6);
            font-size: 20px;
            animation: move 6s linear infinite;
            z-index: 0;
        }

        @keyframes move {
            0% { transform: translateY(100vh) scale(0.5); opacity: 1; }
            100% { transform: translateY(-10vh) scale(1.5); opacity: 0; }
        }

        /* Цагаан цонх */
        .card {
            background: rgba(255, 255, 255, 0.9);
            padding: 40px;
            border-radius: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            text-align: center;
            z-index: 10;
            max-width: 350px;
            width: 90%;
        }

        h2 {
            color: #555;
            font-size: 1.2rem;
            margin-bottom: 30px;
        }

        /* Товчлуурууд */
        .btn-container {
            display: flex;
            justify-content: center;
            gap: 20px;
            position: relative;
        }

        button {
            padding: 10px 25px;
            border: none;
            border-radius: 12px;
            font-size: 1rem;
            cursor: pointer;
            transition: transform 0.2s;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        #yesBtn {
            background-color: #ff85a1;
            color: white;
        }

        #noBtn {
            background-color: #ff85a1;
            color: white;
            position: absolute; /* Зугтахад хэрэгтэй */
            left: 110px;
        }

        /* Захидал нээгдсэн үеийн текст */
        #message {
            display: none;
            color: #d63384;
            font-size: 1.5rem;
            font-weight: bold;
            margin-top: 20px;
        }
    </style>
</head>
<body>

    <script>
        for (let i = 0; i < 15; i++) {
            let heart = document.createElement('div');
            heart.className = 'heart';
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDelay = Math.random() * 5 + 's';
            document.body.appendChild(heart);
        }
    </script>

    <div class="card" id="mainCard">
        <h1 style="color: white; text-shadow: 2px 2px 4px rgba(0,0,0,0.2); position: absolute; top: 30%; left: 50%; transform: translate(-50%, -50%); width: 100%;">
            I miss you, Bilguuntugs💖
        </h1>
        
        <h2>Would you like to open the letter?</h2>
        
        <div class="btn-container" style="height: 50px;">
            <button id="yesBtn" onclick="openLetter()">Yes 💌</button>
            <button id="noBtn" onmouseover="moveButton()">No 🙈</button>
        </div>

        <div id="message">Би чамд хайртай! 🌹</div>
    </div>

    <script>
        // "No" товчлуурыг зугтаалгах функц
        function moveButton() {
            const noBtn = document.getElementById('noBtn');
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
            
            noBtn.style.position = 'fixed';
            noBtn.style.left = x + 'px';
            noBtn.style.top = y + 'px';
        }

        // "Yes" дарахад гарах үйлдэл
        function openLetter() {
            document.querySelector('h2').style.display = 'none';
            document.querySelector('.btn-container').style.display = 'none';
            document.getElementById('message').style.display = 'block';
            
            // Нэмэлтээр баяр хүргэх эффект
            alert("Захидлыг нээлээ! ✨");
        }
    </script>
</body>
</html>

