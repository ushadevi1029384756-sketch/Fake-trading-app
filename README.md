<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fake Trading App</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #0b1220;
    color: white;
}
.app {
    max-width: 420px;
    margin: auto;
}
.header {
    padding: 15px;
    text-align: center;
    background: #020617;
    font-size: 20px;
    font-weight: bold;
}
.card {
    background: #111827;
    margin: 10px;
    padding: 15px;
    border-radius: 12px;
}
.balance {
    font-size: 22px;
}
.price {
    font-size: 28px;
    margin-top: 5px;
}
.green { color: #22c55e; }
.red { color: #ef4444; }

canvas {
    width: 100%;
    height: 200px;
}

.buttons {
    display: flex;
    justify-content: space-between;
}
button {
    width: 48%;
    padding: 15px;
    font-size: 18px;
    border: none;
    border-radius: 10px;
}
.buy { background: #22c55e; }
.sell { background: #ef4444; color: white; }
</style>
</head>

<body>

<div class="app">

<div class="header">📈 Fake Trading App</div>

<div class="card">
    Balance
    <div class="balance">₹<span id="balance">10000</span></div>
</div>

<div class="card">
    XYZ Stock
    <div id="price" class="price green">₹100.00</div>
    Shares Owned: <span id="shares">0</span>
</div>

<div class="card">
    <canvas id="chart"></canvas>
</div>

<div class="card buttons">
    <button class="buy" onclick="buy()">BUY</button>
    <button class="sell" onclick="sell()">SELL</button>
</div>

</div>

<script>
let balance = 10000;
let price = 100;
let shares = 0;
let prices = [price];
let lastPrice = price;

const canvas = document.getElementById("chart");
const ctx = canvas.getContext("2d");
canvas.width = 380;
canvas.height = 200;

function updatePrice() {
    let change = Math.random() * 4 - 2;
    price = Math.max(1, price + change);
    prices.push(price);
    if (prices.length > 40) prices.shift();

    const priceEl = document.getElementById("price");
    priceEl.innerText = "₹" + price.toFixed(2);
    priceEl.className = "price " + (price >= lastPrice ? "green" : "red");

    lastPrice = price;
    drawChart();
}

function drawChart() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.beginPath();
    ctx.strokeStyle = "#22c55e";
    ctx.lineWidth = 2;

    let max = Math.max(...prices);
    let min = Math.min(...prices);

    prices.forEach((p, i) => {
        let x = (i / (prices.length - 1)) * canvas.width;
        let y = canvas.height - ((p - min) / (max - min)) * canvas.height;
        if (i === 0) ctx.moveTo(x, y);
        else ctx.lineTo(x, y);
    });
    ctx.stroke();
}

function buy() {
    if (balance >= price) {
        balance -= price;
        shares++;
        updateUI();
    } else alert("Not enough balance");
}

function sell() {
    if (shares > 0) {
        balance += price;
        shares--;
        updateUI();
    } else alert("No shares to sell");
}

function updateUI() {
    document.getElementById("balance").innerText = balance.toFixed(2);
    document.getElementById("shares").innerText = shares;
}

setInterval(updatePrice, 1000);
drawChart();
</script>

</body>
</html>
