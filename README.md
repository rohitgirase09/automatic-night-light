# automatic-night-light
Automatic Night Light using Arduino Uno and LDR sensor.
# Automatic Night Light Using Arduino and LDR Sensor

## 1. Project Overview

The Automatic Night Light is an electronics project that uses an LDR (Light Dependent Resistor) sensor to detect the surrounding light intensity and automatically control an LED.

When the surrounding environment becomes dark, the LED turns ON automatically. When sufficient light is detected, the LED turns OFF.

This project demonstrates how a sensor can control an output device using an Arduino Uno.

## 2. Objectives

- To understand how an LDR sensor works.
- To read light intensity using an Arduino.
- To control an LED based on sensor readings.
- To understand the working of sensors and actuators.
- To simulate an electronic circuit using Tinkercad.

## 3. Components Required

1. Arduino Uno R3
2. LDR (Light Dependent Resistor)
3. LED
4. 10kΩ resistor
5. 220Ω resistor
6. Breadboard
7. Jumper wires

## 4. Circuit Connections

| Component | Arduino Connection |
|---|---|
| LDR first pin | 5V |
| LDR second pin | A0 |
| 10kΩ resistor | A0 to GND |
| LED positive leg | Digital pin 6 through 220Ω resistor |
| LED negative leg | GND |

## 5. Working Principle

The LDR sensor detects the intensity of surrounding light.

- When the light intensity is low, the sensor value decreases and the LED turns ON.
- When the light intensity is high, the sensor value increases and the LED turns OFF.

The Arduino continuously reads the LDR sensor through analog pin A0 and controls the LED connected to digital pin 6.

## 6. Arduino Code

```cpp
int sensorPin = A0;
int ledPin = 6;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int lightValue = analogRead(sensorPin);

  Serial.print("Light Value: ");
  Serial.print(lightValue);

  if (lightValue < 500) {
    digitalWrite(ledPin, HIGH);
    Serial.println(" | DARK - LED ON");
  }
  else {
    digitalWrite(ledPin, LOW);
    Serial.println(" | BRIGHT - LED OFF");
  }

  delay(500);
}
```

## 7. Expected Output

| Light Condition | LED Status |
|---|---|
| Bright environment | OFF |
| Dark environment | ON |

The sensor readings are displayed continuously in the Arduino Serial Monitor.

## 8. Simulation Software

**Tinkercad Circuits**

The project is designed and simulated using Tinkercad to test the sensor readings and LED response.

## 9. Applications

- Automatic street lighting
- Garden lighting systems
- Automatic home lighting
- Energy-saving lighting systems
- Smart lighting applications

## 10. Conclusion

The Automatic Night Light project demonstrates how a sensor and an actuator work together.

The LDR sensor detects changes in light intensity, and the Arduino controls the LED according to the sensor readings.

This project provides a basic understanding of sensor interfacing, output control, and automation.

## 11. Author

Created as part of the Sensor and Actuator Project.
