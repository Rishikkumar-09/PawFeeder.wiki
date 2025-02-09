Welcome to the PawFeeder wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's a structured <strong>GitHub Wiki</strong> page for your <strong>PawFeeder: Smart Telegram-Controlled Pet Feeder</strong> project.</p>
<hr>
<h1>📖 PawFeeder Wiki</h1>
<h2>🏠 Home</h2>
<p>Welcome to <strong>PawFeeder</strong>, an IoT-based smart pet feeding system that allows users to <strong>remotely dispense food</strong> using a <strong>Telegram bot</strong>. It integrates <strong>ESP8266/NodeMCU</strong>, a <strong>servo motor</strong>, and an <strong>OLED display</strong> to provide real-time feedback.</p>
<hr>
<h2>📌 Project Overview</h2>
<h3>What is PawFeeder?</h3>
<p>PawFeeder is an <strong>automated pet feeding system</strong> that allows users to control food dispensing remotely. It enables precise portion control, ensuring your pet gets the right amount of food at the right time.</p>
<h3>Key Features</h3>
<p>✅ Control feeding via <strong>Telegram bot commands</strong>.<br>
✅ Dispense <strong>100g or 200g of food</strong> based on user input.<br>
✅ <strong>Servo motor mechanism</strong> ensures accurate food dispensing.<br>
✅ <strong>WiFi connectivity</strong> for remote operation.<br>
✅ <strong>OLED display</strong> shows feeding status.<br>
✅ <strong>Real-time feedback</strong> on food dispensing.</p>
<hr>
<h2>📦 Components List</h2>

Component | Description
-- | --
ESP8266/NodeMCU | Handles WiFi and Telegram bot integration
Servo Motor | Controls food dispensing
Adafruit SSD1306 OLED Display | Displays feeding confirmation
CTBot Library | Enables Telegram bot communication
Arduino IDE | Programming environment
5V Power Supply | Powers ESP8266 and servo motor
Food Storage & Dispenser | Holds and releases food as needed


<h3>3️⃣ Setting Up the Telegram Bot</h3>
<ol>
<li>Open <strong>Telegram</strong> and search for <strong>BotFather</strong>.</li>
<li>Use the <code inline="">/newbot</code> command to create a new bot.</li>
<li>Copy the <strong>Bot Token</strong> and update it in the Arduino code.</li>
</ol>
<h3>4️⃣ Upload the Code</h3>
<ol>
<li>Update <strong>WiFi credentials</strong> (<code inline="">ssid</code> and <code inline="">pass</code>).</li>
<li>Insert your <strong>Telegram Bot Token</strong>.</li>
<li>Upload the <strong>Arduino code</strong> to ESP8266.</li>
<li>Power up the system and wait for the WiFi connection.</li>
</ol>
<hr>
<h2>🚀 Usage Instructions</h2>
<ul>
<li><strong>Send <code inline="">100g</code></strong> → Dispenses <strong>100g</strong> of food.</li>
<li><strong>Send <code inline="">200g</code></strong> → Dispenses <strong>200g</strong> of food.</li>
<li>The <strong>OLED screen</strong> will display the feeding status.</li>
<li>The <strong>servo motor</strong> rotates accordingly and returns to its initial position.</li>
</ul>
<hr>
<h2>🛠️ Troubleshooting</h2>
<h3>❌ Bot Not Responding?</h3>
<ul>
<li>Ensure <strong>WiFi credentials</strong> are correct.</li>
<li>Check <strong>Bot Token</strong> and verify the bot is running.</li>
<li>Restart ESP8266 and reconnect to WiFi.</li>
</ul>
<h3>⚠️ Servo Not Moving?</h3>
<ul>
<li>Check wiring connections.</li>
<li>Ensure correct <strong>pin assignments</strong>.</li>
<li>Use an <strong>external 5V power supply</strong> for the servo.</li>
</ul>
<hr>
<h2>🔮 Future Enhancements</h2>
<p>✨ Scheduled feeding with a <strong>real-time clock (RTC)</strong>.<br>
✨ Integration of <strong>weight sensors</strong> for precise measurements.<br>
✨ <strong>AI-based food recognition</strong> to prevent overfeeding.<br>
✨ <strong>Mobile app integration</strong> for better user experience.<br>
✨ <strong>Voice command support</strong> for hands-free operation.</p>
<hr>
<h2>📜 License</h2>
<p>This project is open-source and licensed under <strong>MIT License</strong>.</p>
<hr>
<h2>🤝 Contributing</h2>
<p>We welcome contributions! Feel free to <strong>open an issue</strong> or submit a <strong>pull request</strong>.</p>
<hr>
<h2>⭐ Support Us!</h2>
<p>If you find this project helpful, consider giving it a <strong>⭐ on GitHub!</strong></p>
<hr>
<p><strong>Developed with ❤️ by Rishik kumar</strong></p>
<hr>
<p>Let me know if you need any modifications before adding it to your <strong>GitHub Wiki</strong>! 🚀</p></body></html><!--EndFragment-->
</body>
</html>
