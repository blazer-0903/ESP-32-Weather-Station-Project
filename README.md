# ESP-32-Weather-Station-Project
The ESP-32 weather station project is a complete DIY weather monitoring project powered by an ESP-32. It collects real environmental data and provides a full backend API and a modern web interface for real-time and historical weather analysis.

<img width="1024" height="1024" alt="wsp image" src="https://github.com/user-attachments/assets/f42799a9-8c16-4cf7-b7cd-3b041286e100" />

<div align="center">
<h3> <center> ESP-32 weather station project </center> </h3>
</div>

# About the Project 
ESP-32 Weather Station is a modular DIY platform for collecting and analyzing weather data. It supports ESP32, works with a wide range of sensors, and sends real-time measurements to a backend server. Data is processed, stored, and exposed through a clean REST API and a modern dashboard. <br>
### Key features
-**Live data**: Continuous sensor monitoring.<br> 
-**Historical logging**: Long term storage using C++ coding. <br>
-**Web dashboard**: Access your station from anywhere-gauges,charts. <br> 
-**API**: Integrate weather data to an external app(Blynk IoT). <br> 
-**Modular design**: Compact 3D printable casing and easy maintenance.<br> 

### Measured parameters:
* Temperature
* Humidity
* Rain level
* Light level

The system is highly customizable - from a small indoor sensor hub to a full outdoor weather station with complete data logging and visualization.

## Built with

* The ESP-32 weather station project uses a wide range of coding languages. 

![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white) : Programming language used for the ESP-32.<br>
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white) : The brain of the project.<br>
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white): Describes what is on the web page when you open it on your phone. <br>
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) : Runs on your phone receiving data from the ESP-32. <br>
![Arduino IDE](https://img.shields.io/badge/Arduino_IDE-00979D?style=flat&logo=arduino&logoColor=white) : The software used to write and upload code to the ESP-32. <br>

### Components used 
- ESP-32: Acts as the the brain of the weather station.
- DHT11 sensor: To measure temperature and humidity. 
- Rain sensor module: To measure the rain level.
- LDR: To measure light level.
- Other essentials: Breadboard, jumper wires, 3pin slide switch and a battery pack.

### Circuit diagram
<img width="1536" height="1024" alt="circuit diagram" src="https://github.com/user-attachments/assets/af6f8545-2268-427c-a4b8-86c1b972d2c5" />


### Wiring pin table 
<table border ='2'>
<tr><th>Sensor</th> <th>Sensor pin</th> <th>ESP pin</th></tr> 
<tr><td rowspan='3'>DHT11</td> <td>Data</td> <td>D4</td> </tr>
<tr><td>VCC</td> <td>3V3</td> </tr>
<tr><td>GND</td> <td>GND</td> </tr>
<tr><td rowspan='3'>Rain sensor</td> <td>A0</td> <td>D35</td> </tr>
<tr><td>GND</td> <td>GND</td> </tr>
<tr><td>VCC</td> <td>3V3</td></tr>
<tr><td rowspan='2'>LDR</td> <td>One leg</td> <td>D34</td> </tr>
<tr><td>Other leg to 10KOhm resistor</td> <td>Resistor's other leg to GND</td> </tr>
<tr><td rowspan='4'>3pin slide switch & battery pack</td> <td>Middle(common)</td> <td>Battery pack(+)</td> </tr>
<tr><td>Outer pin A</td> <td>VIN</td> </tr>
<tr><td>Outer pin B</td> <td>Leave empty</td> </tr>
<tr><td>Battery pack black</td> <td>GND</td> </tr>
</table>

## Coding 

### Weather station code
* The code for the weather station is given below. This code is also used to find the fault in each of the sensors.
``` bash
#include <WiFi.h>
#include <WebServer.h>
#include "DHT.h"

// ---------- Settings ----------
const char* WIFI_SSID = "Your wifi name";
const char* WIFI_PASS = "Your wifi password";

#define DHTPIN   4
#define DHTTYPE  DHT11
#define LDR_PIN  34
#define RAIN_PIN 35

// Calibrate these from your own tests (section 5)
const int RAIN_DRY = 4095;   // value with a dry plate
const int RAIN_WET = 1200;   // value with a wet plate

const unsigned long READ_INTERVAL = 2000;  // ms
// ------------------------------

DHT dht(DHTPIN, DHTTYPE);
WebServer server(80);

float temperature = NAN;
float humidity = NAN;
int lightPct = 0;
int rainPct = 0;
unsigned long lastRead = 0;

int readAveraged(int pin) {
  long sum = 0;
  for (int i = 0; i < 10; i++) {
    sum += analogRead(pin);
    delay(2);
  }
  return sum / 10;
}

void readSensors() {
  float t = dht.readTemperature();
  float h = dht.readHumidity();
  if (!isnan(t)) temperature = t;   // keep the last good value on a bad read
  if (!isnan(h)) humidity = h;

  int lightRaw = readAveraged(LDR_PIN);
  int rainRaw  = readAveraged(RAIN_PIN);

  lightPct = map(lightRaw, 0, 4095, 0, 100);
  rainPct  = constrain(map(rainRaw, RAIN_DRY, RAIN_WET, 0, 100), 0, 100);

  Serial.printf("T=%.1f C  H=%.0f %%  Light=%d %%  Rain=%d %%\n",
                temperature, humidity, lightPct, rainPct);
}

const char PAGE[] PROGMEM = R"rawliteral(
<!DOCTYPE html><html><head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Weather Station</title>
<style>
 body{font-family:sans-serif;background:#10202e;color:#fff;text-align:center;margin:0;padding:16px}
 .card{background:#1c3347;border-radius:14px;margin:12px auto;padding:16px;max-width:360px}
 .v{font-size:2.4em;font-weight:bold}
 small{color:#9db4c8}
</style></head><body>
<h2>ESP Weather Station</h2>
<div class="card"><small>Temperature</small><div class="v"><span id="t">--</span> &deg;C</div></div>
<div class="card"><small>Humidity</small><div class="v"><span id="h">--</span> %</div></div>
<div class="card"><small>Rain level</small><div class="v"><span id="r">--</span> %</div><small id="rs"></small></div>
<div class="card"><small>Light level</small><div class="v"><span id="l">--</span> %</div></div>
<script>
function update(){
 fetch('/data').then(r=>r.json()).then(d=>{
  t.textContent=d.temp; h.textContent=d.hum; r.textContent=d.rain; l.textContent=d.light;
  rs.textContent = d.rain>40 ? 'Raining' : 'Dry';
 }).catch(e=>{});
}
setInterval(update,3000); update();
</script></body></html>
)rawliteral";

void handleRoot() {
  server.send_P(200, "text/html", PAGE);
}

void handleData() {
  char json[128];
  snprintf(json, sizeof(json),
           "{\"temp\":%.1f,\"hum\":%.0f,\"rain\":%d,\"light\":%d}",
           isnan(temperature) ? 0.0 : temperature,
           isnan(humidity) ? 0.0 : humidity,
           rainPct, lightPct);
  server.send(200, "application/json", json);
}

void setup() {
  Serial.begin(115200);
  dht.begin();
  analogReadResolution(12);

  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  Serial.print("Connecting to Wi-Fi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println();
  Serial.print("Open this on your phone: http://");
  Serial.println(WiFi.localIP());

  server.on("/", handleRoot);
  server.on("/data", handleData);
  server.begin();

  readSensors();
}

void loop() {
  server.handleClient();
  if (millis() - lastRead >= READ_INTERVAL) {
    lastRead = millis();
    readSensors();
  }
}
```
* The weather station shows the data on a custom built dashboard on the Blynk IoT software. Paste this into a new sketch. Replace the three Blynk values with your own and enter your Wi-Fi name and password. The three Blynk defines must be the very first lines in the file, above all includes. Otherwise you get a compile error saying the template ID is not defined. <br>
* In Arduino IDE: <br>
  * Sketch > Include Library > Manage Libraries.
  * Search Blynk.
  * Install Blynk by Volodymyr Shymanskyy.
* The code for the Blynk software is given below:
``` bash
#define BLYNK_PRINT Serial
#define BLYNK_TEMPLATE_ID   "TMPLxxxxxxxx"        // from Blynk
#define BLYNK_TEMPLATE_NAME "ESP Weather Station" // from Blynk
#define BLYNK_AUTH_TOKEN    "YourAuthTokenHere"   // from Blynk

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>
#include "DHT.h"

char ssid[] = "YOUR_WIFI_NAME";
char pass[] = "YOUR_WIFI_PASSWORD";

#define DHTPIN   4
#define DHTTYPE  DHT11
#define LDR_PIN  34
#define RAIN_PIN 35

const int RAIN_DRY = 4095;   // calibrate from your tests
const int RAIN_WET = 1200;

DHT dht(DHTPIN, DHTTYPE);
BlynkTimer timer;

int readAveraged(int pin) {
  long sum = 0;
  for (int i = 0; i < 10; i++) {
    sum += analogRead(pin);
    delay(2);
  }
  return sum / 10;
}

void sendSensors() {
  float t = dht.readTemperature();
  float h = dht.readHumidity();

  int lightRaw = readAveraged(LDR_PIN);
  int rainRaw  = readAveraged(RAIN_PIN);
  int lightPct = map(lightRaw, 0, 4095, 0, 100);
  int rainPct  = constrain(map(rainRaw, RAIN_DRY, RAIN_WET, 0, 100), 0, 100);

  if (!isnan(t)) Blynk.virtualWrite(V0, t);   // only send good DHT readings
  if (!isnan(h)) Blynk.virtualWrite(V1, h);
  Blynk.virtualWrite(V2, rainPct);
  Blynk.virtualWrite(V3, lightPct);

  Serial.printf("T=%.1f C  H=%.0f %%  Rain=%d %%  Light=%d %%\n",
                t, h, rainPct, lightPct);
}

void setup() {
  Serial.begin(115200);
  dht.begin();
  analogReadResolution(12);

  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
  timer.setInterval(5000L, sendSensors);   // send every 5 seconds
}

void loop() {
  Blynk.run();
  timer.run();
}
```
## Casing design 

