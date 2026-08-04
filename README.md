<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Poultry Farmer Fun Facts</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(-45deg, #ffe0b2, #fff9c4, #c8e6c9, #bbdefb);
      background-size: 400% 400%;
      animation: gradientBG 15s ease infinite;
      text-align: center;
      padding: 50px;
      margin: 0;
    }
    @keyframes gradientBG {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }
    h1 {
      color: #4e342e;
    }
    #fact {
      margin: 20px;
      font-size: 1.3em;
      color: #333;
      min-height: 60px;
      background: rgba(255,255,255,0.7);
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      transition: opacity 1s ease-in-out;
      opacity: 0;
    }
    button {
      padding: 12px 25px;
      font-size: 1em;
      background: #4CAF50;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      margin-top: 20px;
      transition: transform 0.2s ease, background 0.3s ease;
    }
    button:hover {
      transform: scale(1.05);
      background: #388E3C;
    }
  </style>
</head>
<body>
  <h1>🐔 Poultry Farmer Fun Facts 🥚</h1>
  <div id="fact">Click the button to learn a fun fact!</div>
  <button onclick="showFact()">Show Random Fact</button>

  <script>
    const facts = [
      "🐓 Chickens can remember over 100 different faces of people or animals.",
      "🥚 The color of an eggshell depends on the breed of the hen.",
      "🌱 Free-range chickens often eat grass, insects, and seeds, which enriches their eggs.",
      "🐥 A chicken’s heart beats about 275 times per minute.",
      "🍗 Chickens were domesticated around 7,000–10,000 years ago.",
      "🌞 Hens lay fewer eggs in winter due to shorter daylight hours.",
      "🐔 Roosters protect their flock by sounding alarms when predators are near."
    ];

    function showFact() {
      const factBox = document.getElementById("fact");
      const randomFact = facts[Math.floor(Math.random() * facts.length)];
      factBox.textContent = randomFact;
      factBox.style.opacity = 1;
    }
  </script>
</body>
</html>
