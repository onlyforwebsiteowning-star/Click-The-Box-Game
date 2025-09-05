<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Click the Box Game</title>
  <style>
    body { font-family: Arial, sans-serif; display: flex; }
    #gameArea { width: 70%; text-align: center; }
    #leaderboard { width: 30%; padding: 10px; border-left: 2px solid #333; }
    #box { width: 50px; height: 50px; background: red; position: absolute; cursor: pointer; display: none; }
  </style>
</head>
<body>
  <div id="gameArea">
    <h1>Click the Box!</h1>
    <div id="usernameInput">
      <input type="text" id="username" placeholder="Enter your name">
      <button onclick="startGame()">Start Game</button>
    </div>
    <div id="gameInfo" style="display:none;">
      <p id="scoreText">Score: 0</p>
      <p id="roundText">Rounds left: 3</p>
      <button id="startRoundBtn" onclick="startRound()">Start Round</button>
      <div id="box"></div>
    </div>
    <p style="margin-top:20px;">By Tinesh Reddy Geddam</p>
  </div>

  <div id="leaderboard">
    <h2>Leaderboard</h2>
    <ol id="scoresList"></ol>
  </div>

  <!-- Firebase -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
    import { getDatabase, ref, set, get, child, query, orderByChild, limitToLast } 
      from "https://www.gstatic.com/firebasejs/10.12.0/firebase-database.js";

    // Your Firebase config
    const firebaseConfig = {
      apiKey: "AIzaSyA6cYBChmRp0-bGp-x0g614MvNEWyuyD-I",
      authDomain: "click-the-box-game.firebaseapp.com",
      projectId: "click-the-box-game",
      storageBucket: "click-the-box-game.appspot.com",
      messagingSenderId: "636578274903",
      appId: "1:636578274903:web:292b9b4d19210630c9cd12",
      measurementId: "G-CMJQEQRJJH",
      databaseURL: "https://click-the-box-game-default-rtdb.firebaseio.com/"
    };

    // Init Firebase
    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);

    // Game variables
    let username = "";
    let score = 0;
    let rounds = 3;
    let box = document.getElementById("box");
    let gameInterval;

    // Start game
    window.startGame = function () {
      username = document.getElementById("username").value.trim();
      if (!username) {
        alert("Please enter a name!");
        return;
      }
      document.getElementById("usernameInput").style.display = "none";
      document.getElementById("gameInfo").style.display = "block";
      loadLeaderboard();
    };

    // Start round
    window.startRound = function () {
      if (rounds <= 0) return;
      rounds--;
      document.getElementById("roundText").innerText = "Rounds left: " + rounds;
      box.style.display = "block";
      gameInterval = setInterval(moveBox, 1000);

      setTimeout(() => {
        clearInterval(gameInterval);
        box.style.display = "none";
        if (rounds === 0) {
          saveScore(username, score);
        }
      }, 10000);
    };

    // Move box randomly
    function moveBox() {
      const x = Math.random() * (window.innerWidth - 60);
      const y = Math.random() * (window.innerHeight - 60);
      box.style.left = x + "px";
      box.style.top = y + "px";
    }

    // Box click
    box.addEventListener("click", () => {
      score++;
      document.getElementById("scoreText").innerText = "Score: " + score;
    });

    // Save score to Firebase
    function saveScore(name, score) {
      set(ref(db, "scores/" + name), {
        username: name,
        score: score
      }).then(() => {
        loadLeaderboard();
        alert("Game over! Your score: " + score);
      });
    }

    // Load leaderboard
    function loadLeaderboard() {
      const scoresRef = query(ref(db, "scores"), orderByChild("score"), limitToLast(10));
      get(scoresRef).then(snapshot => {
        let list = document.getElementById("scoresList");
        list.innerHTML = "";
        if (snapshot.exists()) {
          let scores = [];
          snapshot.forEach(child => {
            scores.push(child.val());
          });
          scores.sort((a, b) => b.score - a.score);
          scores.forEach(s => {
            let li = document.createElement("li");
            li.textContent = `${s.username}: ${s.score}`;
            list.appendChild(li);
          });
        }
      });
    }
  </script>
</body>
</html>
