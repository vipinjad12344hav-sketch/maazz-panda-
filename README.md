# maazz-panda-😋
!<DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Teddy Day Saeee</title>

<style>
    body {
        margin: 0;
        padding: 0;
        font-family: 'Segoe UI', sans-serif;
        background: linear-gradient(135deg, #ffb6c1, #ffc0cb);
        text-align: center;
        overflow: hidden;
        color: #5a2a2a;
    }

    h1 {
        margin-top: 40px;
        font-size: 2.5rem;
    }

    h2 {
        font-weight: normal;
        color: #7a2e2e;
    }

    .card {
        background: rgba(255,255,255,0.7);
        margin: 40px auto;
        padding: 25px;
        width: 90%;
        max-width: 420px;
        border-radius: 25px;
        box-shadow: 0 10px 25px rgba(0,0,0,0.2);
    }

    .card p {
        font-size: 1.1rem;
        line-height: 1.7;
    }

    button {
        margin-top: 20px;
        padding: 12px 30px;
        font-size: 1rem;
        border: none;
        border-radius: 30px;
        background: #ff5c8a;
        color: white;
        cursor: pointer;
        transition: 0.3s;
    }

    button:hover {
        background: #ff3366;
        transform: scale(1.08);
    }

    .teddy {
        position: fixed;
        top: -50px;
        font-size: 32px;
        animation: fall linear infinite;
    }

    @keyframes fall {
        0% { transform: translateY(0); opacity: 1; }
        100% { transform: translateY(110vh); opacity: 0; }
    }
</style>
</head>

<body>

<h1>🧸 Happy Teddy Day 🧸</h1>
<h2>For My Cutest Saeee 💕</h2>

<div class="card">
    <p>
        Just like a teddy,<br>
        You make me feel warm and safe 🤍<br><br>
        Whenever I miss you,<br>
        I wish I could hug you tight like this teddy 🧸<br><br>
        On this Teddy Day,<br>
        I send you all my love, cuddles & smiles 💖
    </p>

    <button onclick="teddyLove()">Tap for a Hug 🤗</button>
</div>

<script>
function teddyLove() {
    alert("🤍 Saeee 🤍 If I were a teddy, I’d never leave your arms. Happy Teddy Day 🧸💖");
}

// Falling teddy animation
setInterval(() => {
    const teddy = document.createElement("div");
    teddy.classList.add("teddy");
    teddy.innerHTML = "🧸";
    teddy.style.left = Math.random() * 100 + "vw";
    teddy.style.animationDuration = (3 + Math.random() * 3) + "s";
    document.body.appendChild(teddy);

    setTimeout(() => {
        teddy.remove();
    }, 6000);
}, 350);
</script>

</body>
</html>
