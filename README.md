
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Wheatstone Bridge Simulator</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 25px 15px;
    font-family: Arial, sans-serif;
    background: #101827;
    color: white;
}

.container {
    max-width: 1050px;
    margin: auto;
}

header {
    text-align: center;
    margin-bottom: 25px;
}

header h1 {
    color: #54d6ff;
    font-size: 32px;
}

header p {
    color: #aab8cc;
}

.panel {
    background: #1d2a3d;
    padding: 22px;
    border-radius: 16px;
    border: 1px solid #34465e;
    margin-bottom: 22px;
}

h2, h3 {
    color: #54d6ff;
}

.section-title {
    text-align: center;
    margin-bottom: 20px;
}

/* CIRCUIT */

.circuit-container {
    background: #101827;
    border-radius: 14px;
    padding: 12px;
    overflow: hidden;
}

svg {
    width: 100%;
    height: auto;
    display: block;
}

.wire {
    stroke: #54d6ff;
    stroke-width: 4;
    fill: none;
    stroke-linecap: round;
}

.resistor {
    fill: #263b55;
    stroke: #ffe66d;
    stroke-width: 3;
}

.resistor-text {
    fill: white;
    font-size: 17px;
    font-weight: bold;
    text-anchor: middle;
}

.node {
    fill: #54d6ff;
}

.gauge-circle {
    fill: #263b55;
    stroke: #ffe66d;
    stroke-width: 4;
}

.gauge-needle {
    stroke: #ff7373;
    stroke-width: 5;
    stroke-linecap: round;
    transform-origin: 400px 250px;
}

.gauge-center {
    fill: #ff7373;
}

.circuit-label {
    fill: #54d6ff;
    font-size: 17px;
    font-weight: bold;
    text-anchor: middle;
}

.battery {
    stroke: #ffe66d;
    stroke-width: 4;
}

.battery-text {
    fill: #ffe66d;
    font-size: 16px;
}

/* RESISTOR CONTROLS */

.resistor-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
}

.resistor-card {
    background: #101827;
    padding: 18px;
    border-radius: 12px;
    border: 1px solid #34465e;
}

.resistor-card h3 {
    margin-top: 0;
}

input[type="number"] {
    width: 100%;
    padding: 11px;
    margin: 8px 0;
    background: #263b55;
    border: 1px solid #54d6ff;
    border-radius: 7px;
    color: white;
    font-size: 16px;
}

button {
    padding: 10px 14px;
    border: none;
    border-radius: 7px;
    font-weight: bold;
    cursor: pointer;
    margin: 5px 3px;
    transition: 0.2s;
}

button:hover {
    transform: translateY(-2px);
}

.add-btn {
    background: #16a34a;
    color: white;
}

.remove-btn {
    background: #dc4545;
    color: white;
}

.reset-btn {
    background: #54d6ff;
    color: #101827;
}

.effective {
    color: #ffe66d;
    font-weight: bold;
    margin-top: 12px;
}

.extra-info {
    color: #aab8cc;
    font-size: 13px;
}

/* GALVANOMETER */

.meter {
    text-align: center;
    margin: 20px 0;
}

.meter-value {
    font-size: 25px;
    font-weight: bold;
    color: #ffe66d;
}

.meter-description {
    color: #aab8cc;
}

/* BALANCE INDICATOR */

.balance-box {
    text-align: center;
    padding: 25px;
    border-radius: 12px;
    background: #101827;
    border: 2px solid #dc4545;
    margin-top: 20px;
    transition: 0.3s;
}

.balance-box.balanced {
    border-color: #16a34a;
    background: #123325;
}

#balanceTitle {
    color: #ff8585;
    font-size: 24px;
}

.balance-box.balanced #balanceTitle {
    color: #4ade80;
}

#congratulations {
    display: none;
    color: #4ade80;
    font-size: 21px;
    font-weight: bold;
    margin-top: 15px;
}

.balance-box.balanced #congratulations {
    display: block;
}

.progress-track {
    height: 13px;
    background: #344054;
    border-radius: 20px;
    overflow: hidden;
    margin-top: 15px;
}

#progress {
    height: 100%;
    width: 0%;
    background: #54d6ff;
    transition: width 0.3s;
}

/* FORMULA */

.formula {
    background: #101827;
    padding: 20px;
    border-radius: 12px;
    text-align: center;
    line-height: 2;
    overflow-wrap: anywhere;
}

.formula strong {
    color: #ffe66d;
}

footer {
    text-align: center;
    color: #8da2bd;
    padding: 20px;
}

@media(max-width: 650px) {
    .resistor-grid {
        grid-template-columns: 1fr;
    }

    header h1 {
        font-size: 25px;
    }

    .panel {
        padding: 14px;
    }

    .resistor-text {
        font-size: 20px;
    }
}
</style>
</head>

<body>

<div class="container">

<header>
    <h1>WHEATSTONE BRIDGE SIMULATOR</h1>
    <p>Experiment with resistance and achieve electrical balance</p>
</header>


<!-- CIRCUIT DIAGRAM -->

<div class="panel">

<h2 class="section-title">LIVE CIRCUIT DIAGRAM</h2>

<div class="circuit-container">

<svg viewBox="0 0 800 500">

<!-- Battery external connections -->

<path class="wire"
d="M400 75 L80 75 L80 225 M80 275 L80 425 L400 425"/>

<!-- Main Wheatstone diamond -->

<path class="wire"
d="M400 75 L285 162"/>

<path class="wire"
d="M285 162 L170 250 L285 337 L400 425"/>

<path class="wire"
d="M400 75 L515 162 L630 250 L515 337 L400 425"/>

<!-- Galvanometer connection -->

<path class="wire"
d="M170 250 L340 250 M460 250 L630 250"/>

<!-- Resistor R1 -->

<rect class="resistor"
x="250" y="145" width="70" height="34" rx="5"
transform="rotate(-37 285 162)"/>

<text class="resistor-text" id="labelR1"
x="285" y="125">R1</text>

<!-- Resistor R2 -->

<rect class="resistor"
x="250" y="320" width="70" height="34" rx="5"
transform="rotate(37 285 337)"/>

<text class="resistor-text" id="labelR2"
x="285" y="390">R2</text>

<!-- Resistor R3 -->

<rect class="resistor"
x="480" y="145" width="70" height="34" rx="5"
transform="rotate(37 515 162)"/>

<text class="resistor-text" id="labelR3"
x="515" y="125">R3</text>

<!-- Resistor R4 -->

<rect class="resistor"
x="480" y="320" width="70" height="34" rx="5"
transform="rotate(-37 515 337)"/>

<text class="resistor-text" id="labelR4"
x="515" y="390">R4</text>

<!-- Circuit nodes -->

<circle class="node" cx="400" cy="75" r="7"/>
<circle class="node" cx="170" cy="250" r="7"/>
<circle class="node" cx="630" cy="250" r="7"/>
<circle class="node" cx="400" cy="425" r="7"/>

<!-- Galvanometer -->

<circle class="gauge-circle"
cx="400" cy="250" r="60"/>

<text class="resistor-text"
x="400" y="218">G</text>

<path id="needle"
class="gauge-needle"
d="M400 250 L400 207"/>

<circle class="gauge-center"
cx="400" cy="250" r="7"/>

<text class="circuit-label"
x="400" y="335">GALVANOMETER</text>

<!-- Battery -->

<line class="battery"
x1="55" y1="235" x2="105" y2="235"/>

<line class="battery"
x1="65" y1="265" x2="95" y2="265"/>

<text class="battery-text"
x="115" y="253">10V</text>

<text class="circuit-label"
x="400" y="35">TOP NODE</text>

<text class="circuit-label"
x="400" y="465">BOTTOM NODE</text>

</svg>

</div>

<div class="meter">

<h3>GALVANOMETER READING</h3>

<div class="meter-value" id="meterValue">0.000 mA</div>

<p class="meter-description" id="meterDescription">
Current through the galvanometer
</p>

</div>

</div>


<!-- RESISTOR CONTROLS -->

<div class="panel">

<h2 class="section-title">RESISTOR CONTROL PANEL</h2>

<p style="color:#aab8cc;text-align:center">
Adjust the four main resistors or add additional resistors
in series with each arm.
</p>

<div class="resistor-grid">

<!-- R1 -->

<div class="resistor-card">

<h3>RESISTOR R1</h3>

<label>Base resistance (Ω)</label>

<input type="number" id="r1" value="100" min="1" max="10000">

<p class="effective" id="effective1">Total: 100 Ω</p>

<p class="extra-info" id="extra1">
Additional resistors: 0
</p>

<button class="add-btn" onclick="addResistor(1)">
+ Add 10 Ω
</button>

<button class="remove-btn" onclick="removeResistor(1)">
− Remove
</button>

</div>


<!-- R2 -->

<div class="resistor-card">

<h3>RESISTOR R2</h3>

<label>Base resistance (Ω)</label>

<input type="number" id="r2" value="200" min="1" max="10000">

<p class="effective" id="effective2">Total: 200 Ω</p>

<p class="extra-info" id="extra2">
Additional resistors: 0
</p>

<button class="add-btn" onclick="addResistor(2)">
+ Add 10 Ω
</button>

<button class="remove-btn" onclick="removeResistor(2)">
− Remove
</button>

</div>


<!-- R3 -->

<div class="resistor-card">

<h3>RESISTOR R3</h3>

<label>Base resistance (Ω)</label>

<input type="number" id="r3" value="150" min="1" max="10000">

<p class="effective" id="effective3">Total: 150 Ω</p>

<p class="extra-info" id="extra3">
Additional resistors: 0
</p>

<button class="add-btn" onclick="addResistor(3)">
+ Add 10 Ω
</button>

<button class="remove-btn" onclick="removeResistor(3)">
− Remove
</button>

</div>


<!-- R4 -->

<div class="resistor-card">

<h3>RESISTOR R4</h3>

<label>Base resistance (Ω)</label>

<input type="number" id="r4" value="250" min="1" max="10000">

<p class="effective" id="effective4">Total: 250 Ω</p>

<p class="extra-info" id="extra4">
Additional resistors: 0
</p>

<button class="add-btn" onclick="addResistor(4)">
+ Add 10 Ω
</button>

<button class="remove-btn" onclick="removeResistor(4)">
− Remove
</button>

</div>

</div>

<div style="text-align:center;margin-top:20px">

<button class="reset-btn" onclick="resetSimulator()">
RESET CIRCUIT
</button>

</div>

</div>


<!-- BALANCE CONDITION -->

<div class="panel">

<h2 class="section-title">BRIDGE BALANCE DETECTOR</h2>

<div class="formula">

<p>Wheatstone Bridge Balance Condition</p>

<h2>R1 / R2 = R3 / R4</h2>

<p>Or equivalently:</p>

<h2><strong>R1 × R4 = R2 × R3</strong></h2>

<p id="ratioDisplay">
Left ratio: 0.500 | Right ratio: 0.600
</p>

<p id="difference">
Ratio difference: 0.100
</p>

</div>


<div class="balance-box" id="balanceBox">

<h2 id="balanceTitle">BRIDGE UNBALANCED</h2>

<p id="balanceMessage">
Adjust the resistors to bring the galvanometer reading to zero.
</p>

<div class="progress-track">
<div id="progress"></div>
</div>

<div id="congratulations">
🎉 CONGRATULATIONS! 🎉
<br><br>
THE BRIDGE IS BALANCED!
<br><br>
Galvanometer reading = ZERO
</div>

</div>

</div>


<footer>
Wheatstone Bridge | Interactive Physics Experiment
</footer>

</div>


<!-- JAVASCRIPT LOGIC -->

<script>

// Additional resistors in each arm
let extra = [0, 0, 0, 0];

// Each additional resistor adds 10 ohms
const EXTRA_VALUE = 10;

// Galvanometer resistance
const RG = 100;

// Battery voltage
const VOLTAGE = 10;

// Balance tolerance: 0.5%
const TOLERANCE = 0.005;


// Get total resistance of each arm

function getResistance(number) {

    let base = Number(
        document.getElementById("r" + number).value
    );

    if (!Number.isFinite(base) || base <= 0) {
        return NaN;
    }

    return base + extra[number - 1] * EXTRA_VALUE;
}


// Add resistor

function addResistor(number) {

    if (extra[number - 1] >= 100) return;

    extra[number - 1]++;

    update();
}


// Remove resistor

function removeResistor(number) {

    if (extra[number - 1] > 0) {
        extra[number - 1]--;
    }

    update();
}


// Main simulator

function update() {

    let R1 = getResistance(1);
    let R2 = getResistance(2);
    let R3 = getResistance(3);
    let R4 = getResistance(4);

    const values = [R1, R2, R3, R4];

    const valid = values.every(
        value => Number.isFinite(value) && value > 0
    );

    if (!valid) {
        document.getElementById("balanceTitle").textContent =
            "INVALID RESISTANCE";

        document.getElementById("balanceMessage").textContent =
            "Enter positive resistance values.";

        document.getElementById("meterValue").textContent =
            "-- mA";

        return;
    }


    // Update total resistance displays

    values.forEach((value, index) => {

        let number = index + 1;

        document.getElementById(
            "effective" + number
        ).textContent = "Total: " + value + " Ω";

        document.getElementById(
            "extra" + number
        ).textContent =
            "Additional resistors: " +
            extra[index] +
            " × 10 Ω";

        document.getElementById(
            "labelR" + number
        ).textContent =
            "R" + number + " = " +
            value + " Ω";

    });


    // Calculate ratios

    let leftRatio = R1 / R2;
    let rightRatio = R3 / R4;

    let difference = Math.abs(
        leftRatio - rightRatio
    );

    let relativeError = difference /
        Math.max(Math.abs(leftRatio), Math.abs(rightRatio));

    // Calculate galvanometer current using Thevenin equivalent

    let leftVoltage =
        VOLTAGE * R2 / (R1 + R2);

    let rightVoltage =
        VOLTAGE * R4 / (R3 + R4);

    let voltageDifference =
        leftVoltage - rightVoltage;

    let leftParallel =
        (R1 * R2) / (R1 + R2);

    let rightParallel =
        (R3 * R4) / (R3 + R4);

    let totalResistance =
        leftParallel + rightParallel + RG;

    let current =
        voltageDifference / totalResistance;

    let currentMA = current * 1000;


    // Display galvanometer reading

    document.getElementById(
        "meterValue"
    ).textContent =
        currentMA.toFixed(3) + " mA";

    document.getElementById(
        "meterDescription"
    ).textContent =
        currentMA > 0.001
        ? "Current flowing in one direction"
        : currentMA < -0.001
        ? "Current flowing in the opposite direction"
        : "No significant galvanometer current";


    // Move galvanometer needle

    let needleAngle = Math.max(
        -45,
        Math.min(45, currentMA * 100)
    );

    document.getElementById(
        "needle"
    ).style.transform =
        "rotate(" + needleAngle + "deg)";


    // Display ratios

    document.getElementById(
        "ratioDisplay"
    ).textContent =
        "Left ratio: " + leftRatio.toFixed(4) +
        " | Right ratio: " + rightRatio.toFixed(4);

    document.getElementById(
        "difference"
    ).textContent =
        "Ratio difference: " + difference.toFixed(4);


    // Balance detection

    let balanced = relativeError <= TOLERANCE;

    let box = document.getElementById("balanceBox");

    if (balanced) {

        box.classList.add("balanced");

        document.getElementById(
            "balanceTitle"
        ).textContent = "BRIDGE BALANCED!";

        document.getElementById(
            "balanceMessage"
        ).textContent =
            "Both resistance ratios are equal within the allowed tolerance.";

        document.getElementById(
            "progress"
        ).style.width = "100%";

        document.getElementById(
            "meterValue"
        ).textContent = "0.000 mA";

        document.getElementById(
            "meterDescription"
        ).textContent = "Galvanometer at zero";

        document.getElementById(
            "needle"
        ).style.transform = "rotate(0deg)";

    } else {

        box.classList.remove("balanced");

        document.getElementById(
            "balanceTitle"
        ).textContent = "BRIDGE UNBALANCED";

        document.getElementById(
            "balanceMessage"
        ).textContent =
            "Keep adjusting the resistance values.";

        let percentage = Math.max(
            0,
            Math.min(99, 100 * (1 - relativeError))
        );

        document.getElementById(
            "progress"
        ).style.width = percentage + "%";

    }

}


// Reset simulator

function resetSimulator() {

    document.getElementById("r1").value = 100;
    document.getElementById("r2").value = 200;
    document.getElementById("r3").value = 150;
    document.getElementById("r4").value = 250;

    extra = [0, 0, 0, 0];

    update();

}


// Listen to resistance changes

[1, 2, 3, 4].forEach(number => {

    document.getElementById(
        "r" + number
    ).addEventListener("input", update);

});


// Initial display

update();

</script>

</body>
</html>
