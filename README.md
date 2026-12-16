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
<tr><td rowspan='4'>Rain sensor</td> <td>A0</td> <td>D35</td> </tr>
<tr><td>D0</td> <td>D27</td> </tr>
<tr><td>GND</td> <td>GND</td> </tr>
<tr><td>VCC</td> <td>3V3</td></tr>
