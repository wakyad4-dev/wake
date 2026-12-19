<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aviator Waaqoo!</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: Arial, sans-serif;
      background: #090d18;
      color: white;
    }

    .game {
      max-width: 900px;
      margin: 30px auto;
      padding: 20px;
    }

    h1 {
      text-align: center;
      color: #ff4b5c;
    }

    .display {
      position: relative;
      height: 380px;
      overflow: hidden;
      border: 2px solid #252c45;
      border-radius: 14px;
      background:
        linear-gradient(#10172a 1px, transparent 1px),
        linear-gradient(90deg, #10172a 1px, transparent 1px),
        #090d18;
      background-size: 40px 40px;
    }

    .plane {
      position: absolute;
      bottom: 45px;
      left: 45px;
      font-size: 42px;
      transition: transform 0.08s linear;
      filter: drop-shadow(0 0 8px #ff4b5c);
    }

    .multiplier {
      position: absolute;
      top: 18px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 62px;
      font-weight: bold;
    }

    .status {
      position: absolute;
      bottom: 15px;
      width: 100%;
      text-align: center;
      color: #aab2c8;
    }

    .controls {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-top: 16px;
    }

    .panel {
      padding: 16px;
      border: 1px solid #252c45;
      border-radius: 10px;
      background: #111729;
    }

    label {
      display: block;
      margin-bottom: 6px;
      color: #aab2c8;
    }

    input {
      width: 100%;
      padding: 12px;
      border: 1px solid #30395a;
      border-radius: 8px;
      outline: none;
      background: #090d18;
      color: white;
      font-size: 16px;
    }

    button {
      width: 100%;
      height: 50px;
      border: 0;
      border-radius: 8px;
      background: #20c997;
      color: #07120e;
      cursor: pointer;
      font-size: 17px;
      font-weight: bold;
    }

    button:hover {
      filter: brightness(1.08);
    }

    button:disabled {
      cursor: not-allowed;
      opacity: 0.55;
    }

    #cashout {
      background: #ffb703;
    }

    #reset {
      background: #ff4b5c;
      color: white;
    }

    .stats {
      display: flex;
      justify-content: space-between;
      margin-top: 16px;
      padding: 12px 16px;
      border-radius: 8px;
      background: #111729;
    }

    @media (max-width: 700px) {
      .controls {
        grid-template-columns: 1fr;
      }

      .display {
        height: 300px;
      }

      .multiplier {
        font-size: 48px;
      }
    }
  </style>
</head>

<body>
  <main class="game">
    <h1>Aviator Demo</h1>

    <section class="display" id="display">
      <div class="plane" id="plane">✈</div>
      <div class="multiplier" id="multiplier">1.00x</div>
      <div class="status" id="status">Place a bet and start the round</div>
    </section>

    <section class="controls">
      <div class="panel">
        <label for="bet">Bet amount</label>
        <input id="bet" type="number" min="1" value="10" />
        <button id="start" style="margin-top: 10px;">Place Bet</button>
      </div>

      <div class="panel">
        <label for="autoCashout">Auto cashout</label>
        <input id="autoCashout" type="number" min="1" step="0.1" value="2" />
        <button id="cashout" style="margin-top: 10px;" disabled>
          Cash Out
        </button>
      </div>

      <div class="panel">
        <label>Round</label>
        <button id="reset">Reset Game</button>
      </div>
    </section>

    <section class="stats">
      <span>Balance: <strong id="balance">$100</strong></span>
      <span>Best: <strong id="best">1.00x</strong></span>
    </section>
  </main>

  <script>
    const betInput = document.getElementById("bet");
    const autoCashoutInput = document.getElementById("autoCashout");
    const balanceDisplay = document.getElementById("balance");
    const bestDisplay = document.getElementById("best");
    const multiplierDisplay = document.getElementById("multiplier");
    const statusDisplay = document.getElementById("status");
    const plane = document.getElementById("plane");
    const display = document.getElementById("display");
    const startButton = document.getElementById("start");
    const cashoutButton = document.getElementById("cashout");
    const resetButton = document.getElementById("reset");

    let balance = 100;
    let bet = 0;
    let multiplier = 1;
    let crashPoint = 1;
    let bestMultiplier = 1;
    let playing = false;
    let cashedOut = false;
    let intervalId = null;

    function generateCrashPoint() {
      // Weighted demo outcome:
      // 70% crash from 1.00x to 2.50x
      // 30% chance of a higher multiplier
      const random = Math.random();

      if (random < 0.70) {
        return 1 + Math.random() * 1.5;
      }

      return 2.5 + Math.random() * 8;
    }

    function updateBalance() {
      balanceDisplay.textContent = `$${balance.toFixed(2)}`;
      bestDisplay.textContent = `${bestMultiplier.toFixed(2)}x`;
    }

    function startRound() {
      if (playing) return;

      bet = Number(betInput.value);
      const autoCashout = Number(autoCashoutInput.value);

      if (!Number.isFinite(bet) || bet <= 0) {
        statusDisplay.textContent = "Enter a valid bet";
        return;
      }

      if (bet > balance) {
        statusDisplay.textContent = "Not enough balance";
        return;
      }

      if (!Number.isFinite(autoCashout) || autoCashout < 1) {
        statusDisplay.textContent = "Invalid auto-cashout value";
        return;
      }

      balance -= bet;
      updateBalance();

      playing = true;
      cashedOut = false;
      multiplier = 1;
      crashPoint = generateCrashPoint();

      startButton.disabled = true;
      betInput.disabled = true;
      autoCashoutInput.disabled = true;
      cashoutButton.disabled = false;

      multiplierDisplay.textContent = "1.00x";
      statusDisplay.textContent = "Plane is flying...";
      plane.style.left = "45px";
      plane.style.bottom = "45px";
      plane.style.transform = "none";

      intervalId = setInterval(() => {
        if (!playing) return;

        // Smooth exponential multiplier growth
        multiplier += 0.015 * multiplier;

        if (multiplier > bestMultiplier) {
          bestMultiplier = multiplier;
          updateBalance();
        }

        const rounded = multiplier.toFixed(2);
        multiplierDisplay.textContent = `${rounded}x`;

        const maxLeft = display.clientWidth - 110;
        const maxBottom = display.clientHeight - 100;
        const progress = Math.min((multiplier - 1) / 5, 1);

        plane.style.left = `${45 + progress * maxLeft}px`;
        plane.style.bottom = `${45 + progress * maxBottom}px`;
        plane.style.transform = `rotate(${progress * -18}deg)`;

        const autoCashout = Number(autoCashoutInput.value);

        if (autoCashout >= 1 && multiplier >= autoCashout) {
          cashOut(true);
        }

        if (multiplier >= crashPoint) {
          crash();
        }
      }, 80);
    }

    function cashOut(auto = false) {
      if (!playing || cashedOut) return;

      cashedOut = true;
      const winnings = bet * multiplier;

      balance += winnings;
      updateBalance();

      cashoutButton.disabled = true;
      statusDisplay.textContent = auto
        ? `Auto cashed out at ${multiplier.toFixed(2)}x — won $${winnings.toFixed(2)}`
        : `Cashed out at ${multiplier.toFixed(2)}x — won $${winnings.toFixed(2)}`;
    }

    function crash() {
      clearInterval(intervalId);

      playing = false;
      cashoutButton.disabled = true;
      startButton.disabled = false;
      betInput.disabled = false;
      autoCashoutInput.disabled = false;

      if (!cashedOut) {
        statusDisplay.textContent = `Crashed at ${crashPoint.toFixed(2)}x — lost $${bet.toFixed(2)}`;
      }

      statusDisplay.textContent += " • Ready for the next round";
      multiplierDisplay.style.color = cashedOut ? "#20c997" : "#ff4b5c";
      setTimeout(() => {
        multiplierDisplay.style.color = "white";
      }, 700);
    }

    function resetGame() {
      clearInterval(intervalId);

      balance = 100;
      bet = 0;
      multiplier = 1;
      crashPoint = 1;
      bestMultiplier = 1;
      playing = false;
      cashedOut = false;

      startButton.disabled = false;
      betInput.disabled = false;
      autoCashoutInput.disabled = false;
      cashoutButton.disabled = true;

      betInput.value = 10;
      autoCashoutInput.value = 2;
      multiplierDisplay.textContent = "1.00x";
      statusDisplay.textContent = "Place a bet and start the round";
      plane.style.left = "45px";
      plane.style.bottom = "45px";
      plane.style.transform = "none";

      updateBalance();
    }

    startButton.addEventListener("click", startRound);
    cashoutButton.addEventListener("click", () => cashOut(false));
    resetButton.addEventListener("click", resetGame);

    updateBalance();
  </script>
</body>
</html># wake