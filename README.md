# mini-cricket-game
Mini T20 cricket league game made with HTML and JavaScript
<!DOCTYPE html>
<html>
<head>
    <title>Mini Cricket League Game</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #0b6623;
            color: white;
        }
        button {
            padding: 10px 20px;
            font-size: 18px;
            margin: 10px;
            cursor: pointer;
        }
    </style>
</head>
<body>

<h1>🏏 Mini Cricket League</h1>
<h2>T20 Match</h2>

<p><b>Score:</b> <span id="score">0</span></p>
<p><b>Wickets:</b> <span id="wickets">0</span></p>
<p><b>Balls:</b> <span id="balls">0</span>/6</p>

<button onclick="playBall()">Play Ball</button>
<button onclick="resetGame()">Reset Match</button>

<p id="result"></p>

<script>
let score = 0;
let wickets = 0;
let balls = 0;

function playBall() {
    if (balls >= 6 || wickets >= 1) {
        document.getElementById("result").innerHTML = "🏁 Over Finished!";
        return;
    }

    let run = Math.floor(Math.random() * 7); // 0-6 runs
    balls++;

    if (run === 0) {
        wickets++;
        document.getElementById("result").innerHTML = "❌ OUT!";
    } else {
        score += run;
        document.getElementById("result").innerHTML = "🏏 You scored " + run + " runs!";
    }

    updateScore();
}

function updateScore() {
    document.getElementById("score").innerHTML = score;
    document.getElementById("wickets").innerHTML = wickets;
    document.getElementById("balls").innerHTML = balls;
}

function resetGame() {
    score = 0;
    wickets = 0;
    balls = 0;
    updateScore();
    document.getElementById("result").innerHTML = "";
}
</script>

</body>
</html>
