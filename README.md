# ESI---EXP-06

# EXP 06 – IMPLEMENTATION OF AN OBSTACLE DETECTION SYSTEM USING AN ULTRASONIC SENSOR

**Name:** SIVACHARAN S
**Register Number:** 212225060267

## AIM
To design a distance measurement and obstacle detection system using the HC-SR04 ultrasonic sensor interfaced with an Arduino board, and to display the measured distance.

## HARDWARE / SOFTWARE TOOLS REQUIRED
1. Arduino UNO R4 (with built-in LED matrix)
2. HC-SR04 ultrasonic distance sensor
3. Jumper wires
4. USB cable
5. Arduino IDE

## THEORY
The HC-SR04 ultrasonic sensor measures distance without contact using echo-ranging. It sends out an ultrasonic pulse and waits for the reflection from an object. The time taken for the echo to return is proportional to the distance of the object.

The sensor has two signal pins: **Trig** and **Echo**. A 10 µs HIGH pulse on Trig makes the sensor send a burst of ultrasound, and the Echo pin stays HIGH for as long as the sound takes to travel to the object and back. The Arduino measures this time with `pulseIn()`.

The speed of sound in air is about 343 m/s, or 0.0343 cm/µs. Because the sound travels to the object and back, the time is divided by 2:

**Distance (cm) = (Duration × 0.0343) / 2**

The measured distance is printed on the Serial Monitor and shown as a two-digit number on the Arduino's LED matrix. This setup is used in robotics, parking sensors and obstacle detection systems.

## CIRCUIT CONNECTIONS
| HC-SR04 Pin | Arduino Pin |
| ----------- | ----------- |
| VCC         | 5V          |
| GND         | GND         |
| Trig        | D9          |
| Echo        | D10         |

## PROCEDURE
1. Place the Arduino and the HC-SR04 sensor on the bench.
2. Connect VCC to 5V, GND to GND, Trig to D9 and Echo to D10.
3. Connect the Arduino to the computer and open the Arduino IDE.
4. Select the correct board and COM port.
5. Type the program and upload it.
6. Open the Serial Monitor at 9600 baud.
7. Move an object in front of the sensor and observe the distance on the Serial Monitor and LED matrix.
8. Check that the reading changes correctly as the object moves closer or farther.

## PROGRAM
```cpp
#include "ArduinoGraphics.h"
#include "Arduino_LED_Matrix.h"

ArduinoLEDMatrix matrix;

#define TRIG_PIN 9
#define ECHO_PIN 10

// 3x5 font for digits
const byte digits[10][5] = {
  {0b111,0b101,0b101,0b101,0b111}, //0
  {0b010,0b110,0b010,0b010,0b111}, //1
  {0b111,0b001,0b111,0b100,0b111}, //2
  {0b111,0b001,0b111,0b001,0b111}, //3
  {0b101,0b101,0b111,0b001,0b001}, //4
  {0b111,0b100,0b111,0b001,0b111}, //5
  {0b111,0b100,0b111,0b101,0b111}, //6
  {0b111,0b001,0b010,0b100,0b100}, //7
  {0b111,0b101,0b111,0b101,0b111}, //8
  {0b111,0b101,0b111,0b001,0b111}  //9
};

void drawDigit(int digit, int x, int y)
{
  for (int row = 0; row < 5; row++)
  {
    for (int col = 0; col < 3; col++)
    {
      if (digits[digit][row] & (1 << (2 - col)))
        matrix.point(x + col, y + row);
    }
  }
}

void setup() {
  Serial.begin(9600);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  matrix.begin();
}

void loop() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH);
  float distance = duration * 0.0343 / 2.0;

  int d = (int)(distance + 0.5);
  if (d > 99) d = 99;
  if (d < 0) d = 0;

  Serial.print("Distance: ");
  Serial.print(d);
  Serial.println(" cm");

  int tens = d / 10;
  int ones = d % 10;

  matrix.beginDraw();
  matrix.clear();
  matrix.stroke(0xFFFFFFFF);
  drawDigit(tens, 1, 1);   // left digit
  drawDigit(ones, 7, 1);   // right digit
  matrix.endDraw();

  delay(100);
}
```

## OUTPUT
<img width="849" height="578" alt="Output" src="https://github.com/user-attachments/assets/3545ba33-7756-4bfe-a672-908af04a3542" />

## RESULT
The distance between the HC-SR04 ultrasonic sensor and the obstacle was measured successfully and displayed in centimetres on the Serial Monitor and the LED matrix.
