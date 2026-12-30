SMART CARBON ABSORBER USING IoT

1. Project Overview

Smart Carbon Absorber Using IoT is an intelligent environmental monitoring system designed to monitor carbon dioxide (CO₂) levels in the surrounding environment.

The system uses an ESP32 microcontroller and a CO₂ sensor to measure air quality. When the CO₂ level exceeds the predefined threshold, the ESP32 activates the connected carbon absorber unit through a relay.

The collected data can also be monitored remotely using the ThingSpeak IoT platform.

2. Objectives

- To monitor CO₂ levels in real time.
- To detect increased carbon dioxide levels.
- To automatically activate the carbon absorber unit.
- To improve environmental air monitoring.
- To provide remote monitoring through IoT.

3. Hardware Requirements

1. ESP32 Microcontroller
2. MH-Z19B CO₂ Sensor
3. Relay Module
4. Carbon Absorber Unit
5. Power Supply
6. Connecting Wires

4. Software Requirements

- Arduino IDE
- Arduino C/C++
- ESP32 Board Package
- MH-Z19 Library
- ThingSpeak IoT Platform

5. Working Principle

1. The MH-Z19B sensor measures the CO₂ concentration in the surrounding air.
2. The ESP32 receives the sensor readings.
3. The measured CO₂ value is compared with a predefined threshold.
4. If the CO₂ level exceeds the threshold, the relay activates the connected absorber unit.
5. If the CO₂ level decreases, the absorber unit is switched off.
6. The sensor readings are uploaded to ThingSpeak for remote monitoring.

6. System Architecture

       Surrounding Air
              |
              v
       MH-Z19B Sensor
              |
              v
         ESP32 Board
              |
        +-----+-----+
        |           |
        v           v
     Relay       ThingSpeak
        |           |
        v           v
 Carbon Absorber  IoT Dashboard
        |
        v
 Air Treatment

7. Circuit Connections

ESP32 Pin| Component
GPIO 16 (RX2)| MH-Z19B TX
GPIO 17 (TX2)| MH-Z19B RX
5V| Sensor VCC
GND| Sensor GND
GPIO 26| Relay IN

Connect the relay output to the compatible absorber unit according to its electrical requirements.

8. Arduino C++ Program

File name: Smart_Carbon_Absorber.ino

#include <WiFi.h>
#include <HTTPClient.h>
#include <MHZ19.h>

// WiFi Credentials
const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

// ThingSpeak API Key
String apiKey = "YOUR_WRITE_API_KEY";

// Sensor and Relay Pins
#define RX_PIN 16
#define TX_PIN 17
#define RELAY_PIN 26

// CO2 Threshold
#define CO2_THRESHOLD 1000

// Relay Configuration
#define RELAY_ON LOW
#define RELAY_OFF HIGH

HardwareSerial sensorSerial(2);
MHZ19 myMHZ19;

void setup() {
  Serial.begin(115200);

  // Initialize Relay
  pinMode(RELAY_PIN, OUTPUT);
  digitalWrite(RELAY_PIN, RELAY_OFF);

  // Initialize CO2 Sensor
  sensorSerial.begin(
    9600, SERIAL_8N1, RX_PIN, TX_PIN
  );

  myMHZ19.begin(sensorSerial);
  myMHZ19.autoCalibration(false);

  // Connect WiFi
  WiFi.begin(ssid, password);

  Serial.print("Connecting to WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected!");
}

void loop() {

  // Read CO2 Level
  int co2 = myMHZ19.getCO2();

  Serial.print("CO2 Level: ");
  Serial.print(co2);
  Serial.println(" ppm");

  // Check Sensor Reading
  if (co2 <= 0) {
    Serial.println("Sensor reading error");
    digitalWrite(RELAY_PIN, RELAY_OFF);
    delay(5000);
    return;
  }

  // Automatic Absorber Control
  if (co2 > CO2_THRESHOLD) {

    digitalWrite(RELAY_PIN, RELAY_ON);

    Serial.println("High CO2 Detected");
    Serial.println("Absorber Activated");

  } else {

    digitalWrite(RELAY_PIN, RELAY_OFF);

    Serial.println("Normal CO2 Level");
    Serial.println("Absorber Deactivated");
  }

  // Upload Data to ThingSpeak
  if (WiFi.status() == WL_CONNECTED) {

    HTTPClient http;

    String url =
      "http://api.thingspeak.com/update?api_key=" +
      apiKey +
      "&field1=" + String(co2) +
      "&field2=" +
      String(co2 > CO2_THRESHOLD ? 1 : 0);

    http.begin(url);

    int responseCode = http.GET();

    if (responseCode > 0) {
      Serial.println("Data Uploaded Successfully");
    } else {
      Serial.println("Data Upload Failed");
    }

    http.end();
  }

  delay(20000);
}

9. IoT Monitoring

ThingSpeak is used to monitor the system remotely.

- Field 1: CO₂ Level (PPM)
- Field 2: Absorber Status (1 = ON, 0 = OFF)
- Real-time data visualization.
- Remote environmental monitoring.

10. Expected Output

WiFi Connected!

CO2 Level: 650 ppm
Normal CO2 Level
Absorber Deactivated

CO2 Level: 1250 ppm
High CO2 Detected
Absorber Activated

Data Uploaded Successfully

Note: These are sample readings for demonstration.

11. Advantages

- Automatic operation.
- Real-time CO₂ monitoring.
- IoT-based remote monitoring.
- Reduced manual intervention.
- Easy environmental monitoring.
- Energy-efficient control.

12. Applications

- Industrial environments.
- Smart buildings.
- Indoor air monitoring.
- Laboratories.
- Environmental monitoring systems.

13. Future Enhancements

- AI-based air quality prediction.
- Mobile application integration.
- Multiple sensor integration.
- Solar-powered operation.
- Advanced carbon capture monitoring.
- Automatic alerts and notifications.

14. Conclusion

The Smart Carbon Absorber Using IoT project provides an automated approach to monitoring CO₂ levels and controlling a connected absorber unit. By combining ESP32, sensors, and IoT technology, the system supports real-time monitoring and intelligent environmental management.

---

Technologies Used: ESP32, Arduino C/C++, IoT, MH-Z19B Sensor, ThingSpeak.

Project Domain: Internet of Things (IoT) and Environmental Monitoring.# Smart-carbon-absorber-using-iot-
An IoT-based Smart Carbon Absorber system designed to monitor and reduce carbon dioxide levels in the environment. It uses sensors to detect air quality and collect real-time data, helping improve environmental monitoring and promote cleaner, healthier air through smart technology.
