Kóði:
`
/*
  SimpleMQTTClient.ino
  The purpose of this exemple is to illustrate a simple handling of MQTT and Wifi connection.
  Once it connects successfully to a Wifi network and a MQTT broker, it subscribe to a topic and send a message to it.
  It will also send a message delayed 5 seconds later.
*/

#include "EspMQTTClient.h"
#include "DHT.h"
#include <WiFi.h>
#include <HTTPClient.h>
#define DHTTYPE DHT11   // DHT 22  (AM2302), AM2321
#define AOUT_PIN 36
//#define IFTTT_Key "kWnZMPzMdcK9Habx7hSJ2czOV8E-DgBJVxW5xmmYLLC"
//#define IFTTT_Event "plant_watered"

void onConnectionEstablishedClient2();

EspMQTTClient client(
  "H3",
  "haukd03Best",//
  "test.mosquitto.org",  // MQTT Broker server ip
  "test_server96",     // Client name that uniquely identify your device
  1883              // The MQTT port, default to 1883. this line can be omitted
);

EspMQTTClient client2(
  "H3",
  "haukd03Best",//
  "maker.ifttt.com",
  "kWnZMPzMdcK9Habx7hSJ2czOV8E-DgBJVxW5xmmYLLC",
  //"ifttt_req",
  80
);


// Motor A
int motor1Pin1 = 27; 
int motor1Pin2 = 26; 
int enable1Pin = 14; 

// Setting PWM properties
const int freq = 30000;
const int pwmChannel = 0;
const int resolution = 8;
int dutyCycle = 255;

float temperature = 0;
float humidity = 0;
const int ledPin = 34;
uint8_t DHTPin = 17; 
DHT dht(DHTPin, DHTTYPE);                



void setup()
{  // sets the pins as outputs:
  pinMode(motor1Pin1, OUTPUT);
  pinMode(motor1Pin2, OUTPUT);
  pinMode(enable1Pin, OUTPUT);
  
  // configure LED PWM functionalitites
  ledcSetup(pwmChannel, freq, resolution);
  
  // attach the channel to the GPIO to be controlled
  ledcAttachPin(enable1Pin, pwmChannel);

  Serial.begin(115200);

  // testing
  Serial.print("Testing DC Motor...");
  dht.begin();            

  // Optional functionalities of EspMQTTClient
  client.enableDebuggingMessages(); // Enable debugging messages sent to serial output
  client.enableHTTPWebUpdater(); // Enable the web updater. User and password default to values of MQTTUsername and MQTTPassword. These can be overridded with enableHTTPWebUpdater("user", "password").
  client.enableOTA(); // Enable OTA (Over The Air) updates. Password defaults to MQTTPassword. Port is the default OTA port. Can be overridden with enableOTA("password", port).
  client.enableLastWillMessage("TestClient/lastwill", "I am going offline");  // You can activate the retain flag by setting the third parameter to true
  pinMode(ledPin, OUTPUT);   
  pinMode(DHTPin, INPUT);
  client2.setOnConnectionEstablishedCallback(onConnectionEstablishedClient2); 
}

// This function is called once everything is connected (Wifi and MQTT)
// WARNING : YOU MUST IMPLEMENT IT IF YOU USE EspMQTTClient
void onConnectionEstablished()
{
  client.subscribe("esp32/temperature", [](const String & tempstr) {
    Serial.println(tempstr);
  });

  client.subscribe("esp32/moisture", [](const String & moiststr) {
    Serial.println(moiststr);
    if (moiststr.toInt() > 2000){
        // Move the DC motor forward at maximum speed
        Serial.println("Moving Forward");
        digitalWrite(motor1Pin1, LOW);
        digitalWrite(motor1Pin2, HIGH); 
        delay(5000);
      
        // Stop the DC motor
        Serial.println("Motor stopped");
        digitalWrite(motor1Pin1, LOW);
        digitalWrite(motor1Pin2, LOW);
        //send_webhook(IFTTT_Event,IFTTT_Key,"Hi its Wemos!","value 2","value 3");
    }
  });
  
  client.subscribe("esp32/humidity", [](const String & humiditystr) {
    Serial.println(humiditystr);
  });

    // Temperature in Celsius
  temperature = dht.readTemperature();   
  // Convert the value to a char array
  char tempString[8];
  dtostrf(temperature, 1, 2, tempString);
  //String temp = String(temperature);
  Serial.print("Temperature: ");
  Serial.println(tempString);
  client.publish("esp32/temperature", tempString);

  humidity = dht.readHumidity();
  //String hum = String(humidity);
  // Convert the value to a char array
  char humString[8];
  dtostrf(humidity, 1, 2, humString);
  Serial.print("Humidity: ");
  Serial.println(humString);
  client.publish("esp32/humidity", humString);

  int value = analogRead(AOUT_PIN);
  Serial.print("Moisture: ");
  Serial.println(value);
  client.publish("esp32/moisture", String(value));

  ledcWrite(pwmChannel, dutyCycle);   

}

void onConnectionEstablishedClient2()
{
  Serial.println("connected ifttt");

  client2.subscribe("/trigger/plant_watered/with/key/kWnZMPzMdcK9Habx7hSJ2czOV8E-DgBJVxW5xmmYLLC", [](const String & water) {
    Serial.println(water);
  });
  client2.publish("/trigger/plant_watered/with/key/kWnZMPzMdcK9Habx7hSJ2czOV8E-DgBJVxW5xmmYLLC", "This is a message from client2");
}

void loop()
{
  client.loop();
  client2.loop();
}`