<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crop Care - Smart Farming Assistant</title>

    <style>
        body {  
            font-family: Arial, sans-serif;
            background: #f0f7f0;
            margin: 0;
            padding: 20px;
        }

        h1 {
            text-align: center;
            color: #238b45;
        }

        .container {
            max-width: 650px;
            margin: auto;
        }

        .section {
            background: white;
            padding: 20px;
            margin: 15px 0;
            border-radius: 10px;
            box-shadow: 0 2px 8px #ccc;
        }

        h2 {
            color: #238b45;
        }

        input, select, button {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
            box-sizing: border-box;
        }

        button {
            background: #238b45;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #176b32;
        }

        img {
            max-width: 200px;
            display: none;
            margin-top: 10px;
        }

        .result {
            color: #176b32;
            font-weight: bold;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>🌱 Crop Care</h1>
    <p style="text-align:center;">Smart Farming Assistant</p>

    <div class="section">
        <h2>Language Selection</h2>

        <select id="language" onchange="changeLanguage()">
            <option value="english">English</option>
            <option value="tamil">Tamil</option>
        </select>

        <p id="languageMessage">
            Welcome to Smart Farming Assistant!
        </p>
    </div>

    <div class="section">
        <h2>1. Crop Health Check</h2>

        <input type="text" id="cropName"
               placeholder="Enter crop name">

        <select id="symptom">
            <option value="healthy">Healthy</option>
            <option value="spots">Leaf Spots</option>
            <option value="yellow">Yellow Leaves</option>
            <option value="wilting">Wilting</option>
        </select>

        <button onclick="checkCrop()">Check Crop</button>

        <p id="cropResult" class="result"></p>
    </div>

    <div class="section">
        <h2>2. Leaf Photo Upload</h2>

        <input type="file" id="leafPhoto" accept="image/*">

        <img id="photoPreview" alt="Leaf Preview">
    </div>

    <div class="section">
        <h2>3. Pest Detection</h2>

        <select id="pest">
            <option value="none">No Pests</option>
            <option value="aphids">Aphids</option>
            <option value="caterpillars">Caterpillars</option>
            <option value="whiteflies">Whiteflies</option>
        </select>

        <button onclick="checkPest()">Check Pest</button>

        <p id="pestResult" class="result"></p>
    </div>

    <div class="section">
        <h2>4. Nutrient Guidance</h2>

        <select id="nutrient">
            <option value="green">Green Leaves</option>
            <option value="yellow">Yellow Leaves</option>
            <option value="purple">Purple Leaves</option>
            <option value="brown">Brown Leaves</option>
        </select>

        <button onclick="checkNutrient()">Check Nutrients</button>

        <p id="nutrientResult" class="result"></p>
    </div>

    <div class="section">
        <h2>5. Soil Moisture</h2>

        <input type="range" id="moisture"
               min="0" max="100" value="50">

        <p>Moisture: <span id="moistureValue">50</span>%</p>

        <button onclick="checkWater()">Check Water</button>

        <p id="waterResult" class="result"></p>
    </div>

    <div class="section">
        <h2>6. Weather Monitoring</h2>

        <select id="weatherType">
            <option value="normal">Normal</option>
            <option value="heat">Heat</option>
            <option value="rain">Heavy Rain</option>
            <option value="drought">Drought</option>
            <option value="flood">Flood</option>
        </select>

        <button onclick="checkWeather()">Check Weather</button>

        <p id="weatherResult" class="result"></p>
    </div>

    <div class="section">
        <h2>7. Activity History</h2>

        <ul id="history">
            <li>No activity yet.</li>
        </ul>

        <button onclick="clearHistory()">Clear History</button>
    </div>

</div>

<script>
document.getElementById("leafPhoto").addEventListener("change", function () {
    var file = this.files[0];
    var preview = document.getElementById("photoPreview");

    if (file) {
        preview.src = URL.createObjectURL(file);
        preview.style.display = "block";
    }
});

function addHistory(message) {
    var history = document.getElementById("history");

    if (history.innerText.includes("No activity yet.")) {
        history.innerHTML = "";
    }

    var item = document.createElement("li");
    item.textContent = message;
    history.appendChild(item);
}

function checkCrop() {
    var crop = document.getElementById("cropName").value;
    var symptom = document.getElementById("symptom").value;
    var result = "";

    if (crop.trim() == "") {
        alert("Please enter crop name");
        return;
    }

    if (symptom == "healthy") {
        result = "No visible symptoms. Continue monitoring.";
    } else if (symptom == "spots") {
        result = "Leaf spots selected. Seek expert advice.";
    } else if (symptom == "yellow") {
        result = "Yellow leaves may have several causes.";
    } else if (symptom == "wilting") {
        result = "Check soil moisture and crop condition.";
    }

    document.getElementById("cropResult").innerText =
        crop + ": " + result;

    addHistory(crop + " crop checked.");
}

function checkPest() {
    var pest = document.getElementById("pest").value;
    var result = "";

    if (pest == "none") {
        result = "No visible pests selected.";
    } else if (pest == "aphids") {
        result = "Inspect young leaves for aphids.";
    } else if (pest == "caterpillars") {
        result = "Check leaves for caterpillar damage.";
    } else if (pest == "whiteflies") {
        result = "Check the underside of leaves.";
    }

    document.getElementById("pestResult").innerText = result;
    addHistory("Pest check completed.");
}

function checkNutrient() {
    var nutrient = document.getElementById("nutrient").value;
    var result = "";

    if (nutrient == "green") {
        result = "Continue regular crop care.";
    } else if (nutrient == "yellow") {
        result = "Consider checking soil nutrients.";
    } else if (nutrient == "purple") {
        result = "Possible phosphorus-related stress.";
    } else if (nutrient == "brown") {
        result = "Check water and soil conditions.";
    }

    document.getElementById("nutrientResult").innerText = result;
    addHistory("Nutrient guidance checked.");
}

document.getElementById("moisture").addEventListener("input", function () {
    document.getElementById("moistureValue").innerText = this.value;
});

function checkWater() {
    var moisture = Number(document.getElementById("moisture").value);
    var result = "";

    if (moisture < 30) {
        result = "Low moisture. Check water requirement.";
    } else if (moisture < 60) {
        result = "Moderate moisture. Continue monitoring.";
    } else {
        result = "High moisture. Check drainage.";
    }

    document.getElementById("waterResult").innerText = result;
    addHistory("Soil moisture checked: " + moisture + "%.");
}

function checkWeather() {
    var weather = document.getElementById("weatherType").value;
    var result = "";

    if (weather == "normal") {
        result = "Normal weather. Continue monitoring.";
    } else if (weather == "heat") {
        result = "Heat risk. Monitor soil moisture.";
    } else if (weather == "rain") {
        result = "Heavy rain. Check field drainage.";
    } else if (weather == "drought") {
        result = "Drought risk. Monitor available water.";
    } else if (weather == "flood") {
        result = "Flood risk. Check drainage.";
    }

    document.getElementById("weatherResult").innerText = result;
    addHistory("Weather checked: " + weather + ".");
}

function changeLanguage() {
    var language = document.getElementById("language").value;
    var message = document.getElementById("languageMessage");

    if (language == "tamil") {
        message.innerText =
            "ஸ்மார்ட் விவசாய உதவியாளருக்கு வரவேற்கிறோம்!";
    } else {
        message.innerText =
            "Welcome to Smart Farming Assistant!";
    }
}

function clearHistory() {
    document.getElementById("history").innerHTML =
        "<li>No activity yet.</li>";
}

</script>

</body>
</html>
