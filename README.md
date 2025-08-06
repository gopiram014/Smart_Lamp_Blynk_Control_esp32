# 🌟 Smart E-Kuthuvilakku Lamp using ESP32 and Blynk

A modern, IoT-based version of the traditional South Indian kuthuvilakku (lamp), this project allows users to control multiple LEDs wirelessly using a mobile app via the Blynk IoT platform. It’s designed to enhance cultural and festive events with a smart twist.

---

## 📌 Features

- 🔌 *Wi-Fi Controlled* via Blynk App  
- 🕯 *20 LEDs* arranged like a kuthuvilakku  
- 📱 *Mobile App Interface* for LED control  
- ⚙ *Customizable LED count and patterns*  
- 🧠 *Easy to modify* for stage or home use

---

## 🔧 Components Used

| Component         | Quantity |
|------------------|----------|
| ESP32 Dev Board   | 1        |
| LEDs              | 20       |
| Resistors (220Ω)  | 20       |
| Jumper Wires      | As needed |
| Blynk IoT App     | 1 account |
| Breadboard/PCB    | 1        |
| Wi-Fi Connection  | Required |

---

## 📲 Blynk Setup

1. Download the *Blynk IoT* app from Play Store or App Store.
2. Create a new project.
3. Choose *ESP32* as device.
4. Add *5 Button widgets* and link them to virtual pins *V0 to V4*.
5. Copy your *Auth Token* from the app.

---

## 🧠 Code Overview

```cpp
#define BLYNK_TEMPLATE_ID "YourTemplateID"
#define BLYNK_TEMPLATE_NAME "YourTemplateName"
#define BLYNK_AUTH_TOKEN "YourAuthToken"

#include <WiFi.h>
#include <WiFiClient.h>
#include <BlynkSimpleEsp32.h>

char auth[] = "YourAuthToken";
char ssid[] = "YourWiFiSSID";
char pass[] = "YourWiFiPassword";

int ledPins[] = {2, 4, 5, 18, 19}; // ESP32 GPIO pins connected to LEDs

void setup()
{
  for (int i = 0; i < 5; i++) {
    pinMode(ledPins[i], OUTPUT);
  }
  Blynk.begin(auth, ssid, pass);
}

BLYNK_WRITE(V0) { digitalWrite(ledPins[0], param.asInt()); }
BLYNK_WRITE(V1) { digitalWrite(ledPins[1], param.asInt()); }
BLYNK_WRITE(V2) { digitalWrite(ledPins[2], param.asInt()); }
BLYNK_WRITE(V3) { digitalWrite(ledPins[3], param.asInt()); }
BLYNK_WRITE(V4) { digitalWrite(ledPins[4], param.asInt()); }

void loop()
{
  Blynk.run();
}


---

📸 Project Preview


Decorative view of the E-Kuthuvilakku used during a college event.


---

🚀 Future Improvements

Add more LED controls (up to 20 or more)

Enable animation or blinking effects

Include voice assistant support

Integrate with Google Home or Alexa
