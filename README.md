<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Jiya! 🎉</title>
<style>
    body {
        margin: 0;
        padding: 0;
        font-family: 'Segoe UI', sans-serif;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        height: 100vh;
        background: linear-gradient(135deg, #a4508b, #5f0a87, #ff4e50, #ffd700);
        background-size: 400% 400%;
        animation: gradientBG 15s ease infinite;
        color: white;
        overflow: hidden;
        text-align: center;
    }

    @keyframes gradientBG {
        0% {background-position: 0% 50%;}
        50% {background-position: 100% 50%;}
        100% {background-position: 0% 50%;}
    }

    .countdown {
        font-size: 2rem;
        margin-bottom: 20px;
        font-weight: bold;
        text-shadow: 2px 2px 10px #000;
    }

    .card {
        background: rgba(0,0,0,0.25);
        padding: 50px 30px;
        border-radius: 30px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        max-width: 500px;
        position: relative;
        z-index: 2;
        opacity: 0;
        transform: scale(0.8);
        transition: all 0.8s ease;
    }

    .card.show {
        opacity: 1;
        transform: scale(1);
    }

    h1 {
        font-size: 3rem;
        margin-bottom: 20px;
        color: #ffdd00;
        text-shadow: 2px 2px 10px #000;
    }

    p {
        font-size: 1.4rem;
        margin: 15px 0;
        line-height: 1.6;
    }

    .emoji {
        font-size: 2rem;
        margin-top: 10px;
    }

    /* Balloon styles */
    .balloon {
        position: absolute;
        width: 40px;
        height: 60px;
        border-radius: 50% 50% 50% 50%;
        background-color: red;
        bottom: -60px;
        opacity: 0.85;
        animation: floatUp linear infinite;
    }

    @keyframes floatUp {
        0% {transform: translateY(0) rotate(0deg);}
        100% {transform: translateY(-120vh) rotate(360deg);}
    }

    /* Confetti container */
    .confetti {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        pointer-events: none;
        overflow: hidden;
        z-index: 3;
    }

    .confetti-piece {
        position: absolute;
        width: 10px;
        height: 10px;
        background-color: #fff;
        opacity: 0.8;
        animation: confettiFall linear forwards;
    }

    @keyframes confettiFall {
        0% {transform: translateY(0) rotate(0deg);}
        100% {transform: translateY(100vh) rotate(360deg);}
    }

    /* Sparkles */
    .sparkle {
        position: absolute;
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background: gold;
        opacity: 0.8;
        animation: sparkleAnim 1s ease forwards;
    }

    @keyframes sparkleAnim {
        0% {transform: scale(0); opacity: 1;}
        50% {transform: scale(1.5); opacity: 0.9;}
        100% {transform: scale(0); opacity: 0;}
    }
</style>
</head>
<body>
    <div class="countdown" id="countdown">5</div>

    <div class="card" id="card">
        <h1>Happy Birthday, Jiya! 🎉</h1>
        <p>May your day be filled with laughter, endless joy, and beautiful memories that last forever.</p>
        <p>Sending you all my love and warm wishes for a fantastic year ahead! 💜❤️💛</p>
        <p class="emoji">🎂🥳🎈✨</p>
    </div>

    <div class="confetti" id="confetti"></div>

<script>
    // Balloon creation
    function createBalloon() {
        const colors = ['#ff4e50','#ffdd00','#7b5cff','#5ff0ff','#ff6ff0'];
        const balloon = document.createElement('div');
        balloon.classList.add('balloon');
        balloon.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
        balloon.style.left = Math.random() * 100 + 'vw';
        balloon.style.animationDuration = (5 + Math.random() * 5) + 's';
        document.body.appendChild(balloon);
        setTimeout(() => balloon.remove(), 10000);
    }
    setInterval(createBalloon, 800);

    // Confetti automatic loop
    function createConfetti() {
        for(let i=0; i<5; i++){
            const confetti = document.createElement('div');
            confetti.classList.add('confetti-piece');
            confetti.style.left = Math.random() * window.innerWidth + 'px';
            confetti.style.backgroundColor = `hsl(${Math.random()*360}, 100%, 50%)`;
            confetti.style.animationDuration = (2 + Math.random()*3) + 's';
            document.getElementById('confetti').appendChild(confetti);
            setTimeout(() => confetti.remove(), 5000);
        }
    }
    setInterval(createConfetti, 500);

    // Countdown from 5 seconds
    let countdown = 5;
    const countdownElement = document.getElementById('countdown');
    const card = document.getElementById('card');

    const timer = setInterval(() => {
        countdown--;
        if(countdown > 0){
            countdownElement.innerText = countdown;
        } else {
            clearInterval(timer);
            countdownElement.style.display = 'none';
            card.classList.add('show');
            launchSparkles(100); // show sparkles
        }
    }, 1000);

    // Sparkle effect
    function launchSparkles(count){
        for(let i=0; i<count; i++){
            setTimeout(() => {
                const sparkle = document.createElement('div');
                sparkle.classList.add('sparkle');
                sparkle.style.left = Math.random() * window.innerWidth + 'px';
                sparkle.style.top = Math.random() * window.innerHeight + 'px';
                sparkle.style.backgroundColor = `hsl(${Math.random()*360}, 100%, 50%)`;
                document.body.appendChild(sparkle);
                setTimeout(() => sparkle.remove(), 1000);
            }, i*20);
        }
    }
</script>
</body>
</html>
# sweetie-birthday.com
