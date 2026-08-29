#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// LCD address 0x27 or 0x3F
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Ultrasonic pins
#define trigPin 5
#define echoPin 18

// Relay pins
#define relay1 26
#define relay2 27

long duration;
int distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  pinMode(relay1, OUTPUT);
  pinMode(relay2, OUTPUT);

  digitalWrite(relay1, HIGH); // relay OFF
  digitalWrite(relay2, HIGH);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0,0);
  lcd.print("WELCOME BOT");
  lcd.setCursor(0,1);
  lcd.print("Initializing");

  delay(2000);
  lcd.clear();
}

void loop() {
  // Ultrasonic trigger
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2;

  if (distance > 0 && distance <= 30) {   // detection range
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("HELLO :)");
    lcd.setCursor(0,1);
    lcd.print("PLEASE TAKE CARD");

    digitalWrite(relay1, LOW);   // motor ON
    delay(3000);

    digitalWrite(relay1, HIGH);  // motor OFF
    delay(2000);

    lcd.clear();
  }
}
