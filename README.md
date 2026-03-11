<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IoT Secure Cloud Panel</title>
    <style>
        :root { --primary: #00d2ff; --bg: #0f172a; --card: #1e293b; --text: #f8fafc; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: var(--bg); color: var(--text); display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; }
        
        /* Login Screen */
        #login-overlay { position: fixed; inset: 0; background: var(--bg); z-index: 1000; display: flex; flex-direction: column; align-items: center; justify-content: center; transition: 0.5s; }
        .login-box { background: var(--card); padding: 2rem; border-radius: 12px; box-shadow: 0 10px 25px rgba(0,0,0,0.5); text-align: center; }
        input { width: 80%; padding: 12px; margin: 10px 0; border: none; border-radius: 6px; background: #334155; color: white; }
        button { cursor: pointer; border: none; border-radius: 6px; font-weight: bold; transition: 0.3s; }
        .btn-login { background: var(--primary); color: var(--bg); padding: 10px 30px; }

        /* Dashboard */
        .container { width: 90%; max-width: 400px; display: none; }
        .card { background: var(--card); padding: 20px; border-radius: 15px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); margin-bottom: 20px; }
        .sensor-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 20px; }
        .sensor-box { background: #334155; padding: 15px; border-radius: 10px; text-align: center; }
        .val { font-size: 1.5rem; font-weight: bold; color: var(--primary); }
        
        .relay-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }
        .relay-btn { padding: 20px; border-radius: 10px; color: white; font-size: 1rem; }
        .on { background: #22c55e; box-shadow: 0 0 15px #22c55e66; }
        .off { background: #ef4444; opacity: 0.6; }
    </style>
</head>
<body>

    <div id="login-overlay">
        <div class="login-box">
            <h2>System Login</h2>
            <input type="password" id="passInput" placeholder="Enter Access Code">
            <button class="btn-login" onclick="validate()">Access Dashboard</button>
            <p id="msg" style="color: #ef4444; font-size: 0.8rem;"></p>
        </div>
    </div>

    <div class="container" id="dash">
        <div class="card">
            <h3>Living Room Sensors</h3>
            <div class="sensor-grid">
                <div class="sensor-box">Temp <div id="temp" class="val">--</div></div>
                <div class="sensor-box">Hum <div id="hum" class="val">--</div></div>
            </div>
        </div>

        <div class="card">
            <h3>Appliance Control</h3>
            <div class="relay-grid">
                <button id="V1" class="relay-btn off" onclick="toggle('V1')">Switch 1</button>
                <button id="V2" class="relay-btn off" onclick="toggle('V2')">Switch 2</button>
                <button id="V3" class="relay-btn off" onclick="toggle('V3')">Switch 3</button>
                <button id="V4" class="relay-btn off" onclick="toggle('V4')">Switch 4</button>
            </div>
        </div>
    </div>

    <script>
        // CONFIGURATION
        const BLYNK_TOKEN = "uKAIOA7jYWQevSQrgfQ92SGNfrHZgQQr";
        const PASSWORD = "1234"; // Set your dashboard password here
        const BLYNK_API = "https://blr1.blynk.cloud/external/api/"; // Use your server region prefix

        function validate() {
            if(document.getElementById('passInput').value === PASSWORD) {
                document.getElementById('login-overlay').style.display = 'none';
                document.getElementById('dash').style.display = 'block';
                startSync();
            } else {
                document.getElementById('msg').innerText = "Incorrect Password";
            }
        }

        async function toggle(vPin) {
            const current = await fetch(`${BLYNK_API}get?token=${BLYNK_TOKEN}&${vPin}`).then(r => r.text());
            const target = current == "1" ? "0" : "1";
            await fetch(`${BLYNK_API}update?token=${BLYNK_TOKEN}&${vPin}=${target}`);
            updateBtnUI(vPin, target);
        }

        function updateBtnUI(vPin, state) {
            const btn = document.getElementById(vPin);
            if(state == "1") {
                btn.className = "relay-btn on";
                btn.innerText = "ON";
            } else {
                btn.className = "relay-btn off";
                btn.innerText = "OFF";
            }
        }

        async function startSync() {
            // Update UI every 2 seconds
            setInterval(async () => {
                try {
                    // Fetch Sensors
                    const t = await fetch(`${BLYNK_API}get?token=${BLYNK_TOKEN}&V6`).then(r => r.text());
                    const h = await fetch(`${BLYNK_API}get?token=${BLYNK_TOKEN}&V7`).then(r => r.text());
                    document.getElementById('temp').innerText = t + "°C";
                    document.getElementById('hum').innerText = h + "%";

                    // Fetch Switch States
                    for(let i=1; i<=4; i++) {
                        const s = await fetch(`${BLYNK_API}get?token=${BLYNK_TOKEN}&V${i}`).then(r => r.text());
                        updateBtnUI('V'+i, s);
                    }
                } catch(e) { console.log("Blynk Offline"); }
            }, 2000);
        }
    </script>
</body>
</html>
