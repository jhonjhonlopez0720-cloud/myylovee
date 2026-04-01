<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Another Month with You!🌷🌷</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: linear-gradient(135deg, #0c0c1a 0%, #000000 100%);
            color: #f5f5f5;
            overflow: hidden;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            position: relative;
        }

        /* Subtle particles */
        body::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: radial-gradient(circle at 20% 80%, rgba(255,77,109,0.05) 0%, transparent 50%),
                              radial-gradient(circle at 80% 20%, rgba(255,77,109,0.05) 0%, transparent 50%),
                              radial-gradient(circle at 40% 40%, rgba(0,255,150,0.03) 0%, transparent 50%);
            pointer-events: none;
            z-index: 1;
        }

        .bouquet {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 40px;
            position: relative;
            z-index: 10;
            min-height: 600px;
            perspective: 1200px;
        }

        .flower-row {
            display: flex;
            justify-content: center;
            align-items: flex-end;
            gap: 25px;
            width: 100%;
            max-width: 500px;
        }

        .tulip {
            display: flex;
            flex-direction: column;
            align-items: center;
            transform-origin: bottom center;
            cursor: pointer;
            transition: all 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            position: relative;
        }

        .tulip:hover .stem {
            filter: drop-shadow(0 0 25px rgba(74, 124, 79, 0.7));
        }

        /* ULTRA-REALISTIC STEM */
        .stem {
            width: 3px;
            height: 280px;
            background: 
                linear-gradient(to top, #1f3a24 0%, #2a5530 20%, #4a7c4f 50%, #68a56a 80%, #8bc48f 100%);
            border-radius: 2px 2px 0 0;
            position: relative;
            filter: drop-shadow(0 8px 25px rgba(0,0,0,0.5));
            transform-origin: bottom center;
        }

        /* Realistic stem texture & veins */
        .stem::before {
            content: '';
            position: absolute;
            left: 50%;
            top: 0;
            width: 1.5px;
            height: 100%;
            background: linear-gradient(to bottom, 
                transparent 0%, 
                rgba(255,255,255,0.4) 10%, 
                rgba(255,255,255,0.2) 20%,
                transparent 30%,
                rgba(255,255,255,0.3) 50%,
                transparent 70%);
            transform: translateX(-50%);
            border-radius: 1px;
        }

        .stem::after {
            content: '';
            position: absolute;
            width: 130%;
            height: 100%;
            left: -15%;
            background: linear-gradient(90deg, 
                transparent 45%, 
                rgba(255,255,255,0.15) 49%, 
                rgba(255,255,255,0.25) 50%, 
                rgba(255,255,255,0.15) 51%, 
                transparent 55%);
            animation: sway 7s ease-in-out infinite;
            border-radius: 2px;
        }

        /* ULTRA-REALISTIC LEAVES */
        .leaf {
            position: absolute;
            background: linear-gradient(145deg, #3a6b3d, #5a8b5e, #6ea872, #8bc48f);
            filter: drop-shadow(0 6px 20px rgba(0,0,0,0.4));
            border-radius: 45% 0 75% 0;
            transition: all 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            position: relative;
            overflow: hidden;
        }

        .leaf::before {
            content: '';
            position: absolute;
            top: 10%;
            left: 10%;
            width: 80%;
            height: 80%;
            background: radial-gradient(ellipse at center, rgba(255,255,255,0.4) 0%, transparent 60%);
            border-radius: 50%;
            opacity: 0.7;
        }

        .leaf.first {
            bottom: 140px;
            left: -20px;
            width: 42px;
            height: 75px;
            transform: rotate(-25deg) skewY(-8deg);
            transform-origin: bottom right;
        }

        .leaf.second {
            bottom: 85px;
            right: -20px;
            width: 35px;
            height: 62px;
            transform: rotate(30deg) skewY(6deg);
            transform-origin: bottom left;
        }

        /* Leaf movement on bloom */
        .bloom .leaf.first {
            transform: rotate(-18deg) skewY(-4deg) translateX(-3px) scale(1.05);
        }

        .bloom .leaf.second {
            transform: rotate(24deg) skewY(3deg) translateX(3px) scale(1.05);
        }

        /* ULTRA-REALISTIC BUD & PETALS */
        .bud {
            position: relative;
            width: 42px;
            height: 55px;
            margin-top: -10px;
            transition: all 1.3s cubic-bezier(0.25, 0.1, 0.25, 1);
            transform-origin: bottom center;
        }

        .bloom .bud {
            transform: scale(1.18) rotate(-1.5deg);
        }

        /* Realistic flower center */
        .flower-center {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 14px;
            height: 14px;
            background: radial-gradient(circle, #ffeb3b 0%, #fbc02d 40%, #f57f17 70%, #e65100 100%);
            border-radius: 50%;
            transform: translate(-50%, -50%);
            filter: drop-shadow(0 4px 12px rgba(255,235,59,0.6));
            opacity: 0;
            transition: all 0.8s 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }

        .bloom .flower-center {
            opacity: 1;
            transform: translate(-50%, -50%) scale(1.1);
        }

        /* ULTRA-REALISTIC PETALS */
        .petal {
            position: absolute;
            background: linear-gradient(155deg, #ff4d6d 0%, #ff8a9a 30%, #ffb3c6 70%, #ffd1dc 100%);
            border-radius: 80% 80% 80% 80% / 65% 65% 55% 55%;
            filter: drop-shadow(0 8px 25px rgba(255,77,109,0.6));
            transition: all 1.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
            transform-origin: bottom 10px center;
            clip-path: ellipse(65% 55% at 50% 50%);
            overflow: hidden;
        }

        .petal::before {
            content: '';
            position: absolute;
            top: 15%;
            left: 20%;
            width: 60%;
            height: 60%;
            background: radial-gradient(ellipse, rgba(255,255,255,0.5) 0%, transparent 60%);
            border-radius: 50%;
            opacity: 0.6;
        }

        .petal:nth-child(1) { 
            top: 2px;
            left: 50%;
            width: 30px;
            height: 38px;
            margin-left: -15px;
            transform: rotate(0deg) scaleY(0.15) scaleX(0.75) translateY(30px);
        }

        .petal:nth-child(2) { 
            top: 10px;
            left: 50%;
            width: 28px;
            height: 36px;
            margin-left: -14px;
            transform: rotate(128deg) scaleY(0.15) scaleX(0.75) translateY(28px);
        }

        .petal:nth-child(3) { 
            top: 6px;
            left: 50%;
            width: 32px;
            height: 40px;
            margin-left: -16px;
            transform: rotate(238deg) scaleY(0.15) scaleX(0.75) translateY(32px);
        }

        .bloom .petal:nth-child(1) { 
            transform: rotate(0deg) scaleY(1) scaleX(1) translateY(0);
            filter: drop-shadow(0 0 30px rgba(255,77,109,0.8));
            background: linear-gradient(155deg, #ff4d6d 0%, #ff8a9a 25%, #ffb3c6 60%, #ffd9e6 100%);
        }

        .bloom .petal:nth-child(2) { 
            transform: rotate(128deg) scaleY(1) scaleX(1) translateY(0);
            filter: drop-shadow(0 0 30px rgba(255,77,109,0.8));
            background: linear-gradient(155deg, #ff4d6d 0%, #ff8a9a 25%, #ffb3c6 60%, #ffd9e6 100%);
        }

        .bloom .petal:nth-child(3) { 
            transform: rotate(238deg) scaleY(1) scaleX(1) translateY(0);
            filter: drop-shadow(0 0 30px rgba(255,77,109,0.8));
            background: linear-gradient(155deg, #ff4d6d 0%, #ff8a9a 25%, #ffb3c6 60%, #ffd9e6 100%);
        }

        /* Glassmorphism center glow */
        .bud::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 24px;
            height: 24px;
            background: radial-gradient(circle, rgba(255,255,255,0.25) 0%, transparent 70%);
            border-radius: 50%;
            transform: translate(-50%, -50%) scale(0);
            transition: all 1.2s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            backdrop-filter: blur(12px);
            z-index: 2;
        }

        .bloom .bud::before {
            transform: translate(-50%, -50%) scale(1);
        }

        @keyframes sway {
            0%, 100% { transform: translateX(0) rotate(0deg); }
            25% { transform: translateX(1px) rotate(1deg); }
            50% { transform: translateX(0.5px) rotate(0.5deg); }
            75% { transform: translateX(-0.5px) rotate(-0.8deg); }
        }

        @keyframes bloom-glow {
            0% { 
                filter: drop-shadow(0 0 12px rgba(255,77,109,0.4));
            }
            100% { 
                filter: drop-shadow(0 0 40px rgba(255,77,109,0.9));
            }
        }

        .bloom .stem, .bloom .bud { 
            animation: bloom-glow 1.8s ease-out forwards;
        }

        .button {
            background: rgba(255, 77, 109, 0.2);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 77, 109, 0.3);
            color: #f5f5f5;
            font-size: 18px;
            padding: 16px 32px;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            position: relative;
            z-index: 20;
            font-weight: 500;
            box-shadow: 0 8px 32px rgba(0,0,0,0.3);
            margin-top: 40px;
        }

        .button:hover {
            background: rgba(255, 77, 109, 0.3);
            transform: translateY(-2px);
            box-shadow: 0 12px 40px rgba(255,77,109,0.2);
        }

        .button:active {
            transform: translateY(0);
        }

        .message {
            opacity: 0;
            transform: translateY(20px);
            transition: all 1s 1s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            text-align: center;
            max-width: 400px;
            font-size: 20px;
            line-height: 1.6;
            padding: 40px;
            position: relative;
            z-index: 15;
            background: rgba(255,255,255,0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            margin-top: 40px;
        }

        .bloomed .message {
            opacity: 1;
            transform: translateY(0);
        }

        .hearts {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 5;
        }

        .heart {
            position: absolute;
            font-size: 20px;
            color: #ff4d6d;
            animation: float 3s ease-out forwards;
            opacity: 0;
        }

        @keyframes float {
            0% {
                transform: translateY(100vh) scale(0);
                opacity: 1;
            }
            100% {
                transform: translateY(-100px) rotate(360deg) scale(1);
                opacity: 0;
            }
        }

        /* Responsive - VERTICAL LAYOUT */
        @media (max-width: 768px) {
            .bouquet {
                gap: 30px;
                min-height: 500px;
            }
            .flower-row {
                gap: 18px;
                max-width: 350px;
            }
            .stem {
                height: 200px;
            }
            .leaf.first {
                bottom: 105px;
                width: 32px;
                height: 58px;
                left: -16px;
            }
            .leaf.second {
                bottom: 65px;
                width: 26px;
                height: 48px;
                right: -16px;
            }
            .bud {
                width: 34px;
                height: 44px;
            }
            .petal {
                width: 24px !important;
                height: 30px !important;
            }
            .petal:nth-child(1) { margin-left: -12px; }
            .petal:nth-child(2) { margin-left: -11px; }
            .petal:nth-child(3) { margin-left: -13px; }
            .button {
                font-size: 16px;
                padding: 14px 28px;
            }
            .message {
                font-size: 18px;
                padding: 30px 20px;
                margin-top: 20px;
            }
        }

        body.bloomed {
            background: linear-gradient(135deg, #0c0c1a 0%, #1a0a1a 50%, #000000 100%);
        }

        body.bloomed::before {
            opacity: 0.8;
        }

        .typing {
            border-right: 2px solid #ff4d6d;
            overflow: hidden;
        }

        #youtube-player {
            position: absolute;
            top: -9999px;
            left: -9999px;
            width: 0;
            height: 0;
        }
    </style>
</head>
<body>
    <div class="hearts" id="hearts"></div>
    <div class="bouquet" id="bouquet">
        <!-- VERTICAL LAYOUT - 3 ROWS OF 2 TULIPS EACH -->
        <div class="flower-row">
            <div class="tulip" style="--delay: 0s; --scale: 0.95">
                <div class="stem">
                    <div class="leaf first"></div>
                    <div class="leaf second"></div>
                </div>
                <div class="bud">
                    <div class="flower-center"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                </div>
            </div>
            <div class="tulip" style="--delay: 0.2s; --scale: 1">
                <div class="stem">
                    <div class="leaf first"></div>
                    <div class="leaf second"></div>
                </div>
                <div class="bud">
                    <div class="flower-center"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                </div>
            </div>
        </div>

        <div class="flower-row">
            <div class="tulip" style="--delay: 0.4s; --scale: 0.92">
                <div class="stem">
                    <div class="leaf first"></div>
                    <div class="leaf second"></div>
                </div>
                <div class="bud">
                    <div class="flower-center"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                </div>
            </div>
            <div class="tulip" style="--delay: 0.6s; --scale: 1.03">
                <div class="stem">
                    <div class="leaf first"></div>
                    <div class="leaf second"></div>
                </div>
                <div class="bud">
                    <div class="flower-center"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                </div>
            </div>
        </div>

        <div class="flower-row">
            <div class="tulip" style="--delay: 0.8s; --scale: 0.98">
                <div class="stem">
                    <div class="leaf first"></div>
                    <div class="leaf second"></div>
                </div>
                <div class="bud">
                    <div class="flower-center"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                </div>
            </div>
            <div class="tulip" style="--delay: 1s; --scale: 0.97">
                <div class="stem">
                    <div class="leaf first"></div>
                    <div class="leaf second"></div>
                </div>
                <div class="bud">
                    <div class="flower-center"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                    <div class="petal"></div>
                </div>
            </div>
        </div>
    </div>
    <button class="button" id="bloomBtn">Tap to Bloom! 🌷</button>
    <div class="message" id="message">
        <h1>Happy Monthsary, Love! 🌷</h1>
        <p>Thank you for making every day special. Just like these tulips blooming, our love keeps growing stronger each day. You're my favorite person, my everything. I love you so much! 💕</p>
    </div>
    <div id="youtube-player"></div>

    <script>
        // YouTube API setup
        let player;
        function onYouTubeIframeAPIReady() {
            player = new YT.Player('youtube-player', {
                height: '0',
                width: '0',
                videoId: '__8HhslsBEk',
                playerVars: {
                    'playsinline': 1,
                    'controls': 0,
                    'modestbranding': 1,
                    'rel': 0,
                    'showinfo': 0,
                    'fs': 0
                },
                events: {
                    'onReady': onPlayerReady
                }
            });
        }

        function onPlayerReady(event) {}

        const tag = document.createElement('script');
        tag.src = "https://www.youtube.com/iframe_api";
        const firstScriptTag = document.getElementsByTagName('script')[0];
        firstScriptTag.parentNode.insertBefore(tag, firstScriptTag);

        // Bloom interaction
        const btn = document.getElementById('bloomBtn');
        const bouquet = document.getElementById('bouquet');
        const body = document.body;
        const message = document.getElementById('message');
        const heartsContainer = document.getElementById('hearts');
        let bloomedCount = 0;
        const totalTulips = 6;

        document.querySelectorAll('.tulip').forEach((tulip) => {
            tulip.addEventListener('click', () => {
                if (!tulip.classList.contains('bloom')) {
                    tulip.classList.add('bloom');
                    bloomedCount++;
                    tulip.style.filter = 'drop-shadow(0 0 35px rgba(255,77,109,0.7))';
                    
                    if (bloomedCount === totalTulips) {
                        completeBloom();
                    }
                }
            });
        });

        btn.addEventListener('click', () => {
            const tulips = document.querySelectorAll('.tulip:not(.bloom)');
            if (tulips.length === 0) return;

            tulips.forEach((tulip, index) => {
                setTimeout(() => {
                    tulip.classList.add('bloom');
                    bloomedCount++;
                    tulip.style.filter = 'drop-shadow(0 0 35px rgba(255,77,109,0.7))';
                    
                    if (bloomedCount === totalTulips) {
                        completeBloom();
                    }
                }, index * 220);
            });
        });

        function completeBloom() {
            body.classList.add('bloomed');
            setTimeout(() => {
                message.classList.add('bloomed');
                typeWriter(message);
            }, 1000);

            if (player && player.playVideo) {
                player.playVideo();
            }

            createHearts();
        }

        function createHearts() {
            for (let i = 0; i < 25; i++) {
                setTimeout(() => {
                    const heart = document.createElement('div');
                    heart.className = 'heart';
                    heart.innerHTML = '💖';
                    heart.style.left = Math.random() * 100 + '%';
                    heart.style.animationDelay = Math.random() * 0.5 + 's';
                    heartsContainer.appendChild(heart);
                    setTimeout(() => heart.remove(), 3000);
                }, i * 90);
            }
        }

        function typeWriter(element) {
            const text = element.textContent;
            element.textContent = '';
            element.classList.add('typing');
            let i = 0;
            const timer = setInterval(() => {
                element.textContent += text.charAt(i);
                i++;
                if (i > text.length) {
                    clearInterval(timer);
                    element.classList.remove('typing');
                }
            }, 65);
        }

        window.addEventListener('load', () => {
            bouquet.style.opacity = '0';
            bouquet.style.transform = 'scale(0.65) translateY(40px) rotateX(15deg)';
            bouquet.style.transition = 'all 1.4s cubic-bezier(0.25, 0.46, 0.45, 0.94)';
            setTimeout(() => {
                bouquet.style.opacity = '1';
                bouquet.style.transform = 'scale(1) translateY(0) rotateX(0deg)';
            }, 400);
        });
    </script>
</body>
</html>
