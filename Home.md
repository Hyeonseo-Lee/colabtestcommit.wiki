📌 MQTT(Message Queueing Telemetry Transport)
---
✔️ Why MQTT?
- SSL/TLS encryption and client authentication and communication encryption can be used to secure MQTT communication. In implementing multi-to-one communication, the mqtt protocol was used to establish a simple and efficient communication structure network that can share data between multiple terminals.

✔️ Purpose
- It aims to secure IoT transmission using TLS authentication and MQTT communication to safely send sensor data and photos from Arduino and Raspberry Pi to HiveMQ brokers.

✔️ System structure
- Two Arduino (sensor data provided)
- Raspberry Pi (captured and provided by photo)
- HiveMQ Broker (Data Received and Relay)
--- 
### 1. Arduino sensor data processing and transmission

- Sensor data collection and JSON shaping
- Use Adafruit MQTT library to connect with HiveMQ broker
- Establishing SSL/TLS connections and loading certificates and private keys
- Publish sensor data to HiveMQ broker in JSON format
- Separate password and certificate files from code, improving security
- Establish an mqtt broker support failure handling mechanism 

💻 code
<details>
    <summary> Sensor </summary>

```sh
#include <WiFi.h>
#include <PubSubClient.h>
#include <WiFiClientSecure.h>
#include <ArduinoJson.h>
#include <DHT.h>
#include "time.h"
#include "credentials.h"

#define dhtPin D9
#define dhtType DHT22

DHT dht(dhtPin, dhtType);
WiFiClientSecure wifiClient;

const char* mqttServer[] = {"5fef5d8821b044b1afd39bd5b19388bc.s1.eu.hivemq.cloud", "9c500c1053df40c795c005da44aee8f0.s2.eu.hivemq.cloud" };
const int mqttPort = 8883;
const char* ntpServer = "kr.pool.ntp.org";
const long  gmtOffsetSeconds = 9 * 3600;
const int   daylightOffsetSeconds = 0;
String macAddress = WiFi.macAddress();
int photoResistor = A1;
int currentBrokerIndex = 0;

//root certificate
static const char *root_ca PROGMEM = R"EOF(
-----BEGIN CERTIFICATE-----
MIIFazCCA1OgAwIBAgIRAIIQz7DSQONZRGPgu2OCiwAwDQYJKoZIhvcNAQELBQAw
TzELMAkGA1UEBhMCVVMxKTAnBgNVBAoTIEludGVybmV0IFNlY3VyaXR5IFJlc2Vh
cmNoIEdyb3VwMRUwEwYDVQQDEwxJU1JHIFJvb3QgWDEwHhcNMTUwNjA0MTEwNDM4
WhcNMzUwNjA0MTEwNDM4WjBPMQswCQYDVQQGEwJVUzEpMCcGA1UEChMgSW50ZXJu
ZXQgU2VjdXJpdHkgUmVzZWFyY2ggR3JvdXAxFTATBgNVBAMTDElTUkcgUm9vdCBY
MTCCAiIwDQYJKoZIhvcNAQEBBQADggIPADCCAgoCggIBAK3oJHP0FDfzm54rVygc
h77ct984kIxuPOZXoHj3dcKi/vVqbvYATyjb3miGbESTtrFj/RQSa78f0uoxmyF+
0TM8ukj13Xnfs7j/EvEhmkvBioZxaUpmZmyPfjxwv60pIgbz5MDmgK7iS4+3mX6U
A5/TR5d8mUgjU+g4rk8Kb4Mu0UlXjIB0ttov0DiNewNwIRt18jA8+o+u3dpjq+sW
T8KOEUt+zwvo/7V3LvSye0rgTBIlDHCNAymg4VMk7BPZ7hm/ELNKjD+Jo2FR3qyH
B5T0Y3HsLuJvW5iB4YlcNHlsdu87kGJ55tukmi8mxdAQ4Q7e2RCOFvu396j3x+UC
B5iPNgiV5+I3lg02dZ77DnKxHZu8A/lJBdiB3QW0KtZB6awBdpUKD9jf1b0SHzUv
KBds0pjBqAlkd25HN7rOrFleaJ1/ctaJxQZBKT5ZPt0m9STJEadao0xAH0ahmbWn
OlFuhjuefXKnEgV4We0+UXgVCwOPjdAvBbI+e0ocS3MFEvzG6uBQE3xDk3SzynTn
jh8BCNAw1FtxNrQHusEwMFxIt4I7mKZ9YIqioymCzLq9gwQbooMDQaHWBfEbwrbw
qHyGO0aoSCqI3Haadr8faqU9GY/rOPNk3sgrDQoo//fb4hVC1CLQJ13hef4Y53CI
rU7m2Ys6xt0nUW7/vGT1M0NPAgMBAAGjQjBAMA4GA1UdDwEB/wQEAwIBBjAPBgNV
HRMBAf8EBTADAQH/MB0GA1UdDgQWBBR5tFnme7bl5AFzgAiIyBpY9umbbjANBgkq
hkiG9w0BAQsFAAOCAgEAVR9YqbyyqFDQDLHYGmkgJykIrGF1XIpu+ILlaS/V9lZL
ubhzEFnTIZd+50xx+7LSYK05qAvqFyFWhfFQDlnrzuBZ6brJFe+GnY+EgPbk6ZGQ
3BebYhtF8GaV0nxvwuo77x/Py9auJ/GpsMiu/X1+mvoiBOv/2X/qkSsisRcOj/KK
NFtY2PwByVS5uCbMiogziUwthDyC3+6WVwW6LLv3xLfHTjuCvjHIInNzktHCgKQ5
ORAzI4JMPJ+GslWYHb4phowim57iaztXOoJwTdwJx4nLCgdNbOhdjsnvzqvHu7Ur
TkXWStAmzOVyyghqpZXjFaH3pO3JLF+l+/+sKAIuvtd7u+Nxe5AW0wdeRlN8NwdC
jNPElpzVmbUq4JUagEiuTDkHzsxHpFKVK7q4+63SM1N95R1NbdWhscdCb+ZAJzVc
oyi3B43njTOQ5yOf+1CceWxG1bQVs5ZufpsMljq4Ui0/1lvh+wjChP4kqKOJ2qxq
4RgqsahDYVvTH9w7jXbyLeiNdd8XM2w9U/t7y0Ff/9yi0GE44Za4rF2LN9d11TPA
mRGunUHBcnWEvgJBQl9nJEiU0Zsnvgc/ubhPgXRR4Xq37Z0j4r7g1SgEEzwxA57d
emyPxgcYxn/eR44/KJ4EBs+lVDR3veyJm+kXQ99b21/+jh5Xos1AnX5iItreGCc=
-----END CERTIFICATE-----
)EOF";

PubSubClient mqttClient(wifiClient);

struct sensorData {
    int illuminance;
    float humidityValue;
    float degreeCelsius;

};


void setup(void) {
  Serial.begin(115200);
  dht.begin();
  setupWifi();
  configTime(gmtOffsetSeconds, daylightOffsetSeconds, ntpServer);
  mqttClient.setServer(mqttServer[0], mqttPort);
  wifiClient.setInsecure();
  wifiClient.setCACert(root_ca);
  Serial.println("MQTT client initializing!");  
}

void setupWifi() {
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  Serial.print("Connecting to ");
  Serial.print(ssid);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.print("Connected to ");
  Serial.println(ssid);
  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());
}

void maintainConnection() {
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("Success connected to WiFi");
}

int mqttBrokerIndex = 0;
int mqttConnectAttempt = 0;
const int mqttBrokerCount = sizeof(mqttServer) / sizeof(mqttServer[0]);

void connectMqtt() {
  while (!mqttClient.connected()) {
    mqttConnectAttempt++;
    Serial.printf("MQTT connection try: %d회\n", mqttConnectAttempt);
    mqttClient.setServer(mqttServer[mqttBrokerIndex], mqttPort);

    if (mqttClient.connect("UniqueClientID", mqttUsername, mqttPassword)) {
      Serial.println("success to connect Mqtt");
      mqttConnectAttempt = 0;
      break;
    } else {
      Serial.printf("failed to connect rc=%d\n", mqttClient.state());
      if (mqttConnectAttempt >= 5) {
        Serial.println("change Mqtt broker");
        mqttConnectAttempt = 0;
        if (mqttBrokerIndex < mqttBrokerCount - 1) {
          mqttBrokerIndex++;
        } else {
          mqttBrokerIndex = 0;
        }
      } else {
        Serial.println("try again in 5 seconds...");
        delay(5000);
      }
    }
  }
}

void loop() {
  maintainConnection();
  connectMqtt();
  mqttClient.loop();
  char currentTime[20];
  getTimeString(currentTime, sizeof(currentTime));
  sensorData data = readSensorData();
  StaticJsonDocument<200> jsonDocument;
  createJsonMessage(macAddress, data, currentTime, jsonDocument);
  sendData(jsonDocument);
  printInSerial(data, currentTime);

  delay(5000);
}

//read sensor using dht22
sensorData readSensorData() {
  sensorData data;
  data.illuminance = analogRead(photoResistor);
  data.humidityValue = dht.readHumidity();
  data.degreeCelsius = dht.readTemperature();

  if (isnan(data.humidityValue) || isnan(data.degreeCelsius)) {
    Serial.println("Failed to read from DHT sensor!");
    return sensorData{};
  }

  return data;
}

void getTimeString(char* buffer, size_t bufferSize)
{
  struct tm timeinfo;
  if(!getLocalTime(&timeinfo)){
    Serial.println("failed to get time!");
    return;
  }
  strftime(buffer, bufferSize, "%H:%M:%S", &timeinfo);
}



//make data to json format
void createJsonMessage(String macAddress, sensorData sensorData, char* currentTime, StaticJsonDocument<200>& jsonDocument) {
  jsonDocument["macAddress"] = macAddress;
  jsonDocument["currentTime"] = currentTime;
  jsonDocument["illuminance"] = sensorData.illuminance;
  jsonDocument["humidity"] = sensorData.humidityValue;
  jsonDocument["temperatureCelsius"] = sensorData.degreeCelsius;
}

//send data to mqtt broker
void sendData(StaticJsonDocument<200>& jsonDocument) {
  char buffer[256];
  serializeJson(jsonDocument, buffer);
  mqttClient.publish("smartfarm/sensor", buffer);
}

void printInSerial(sensorData sensorData, char* currentTime) {
    Serial.print("Mac Address: ");
    Serial.println(macAddress);
    Serial.print("Current Time: ");
    Serial.println(currentTime);    
    Serial.print("Illuminance: ");
    Serial.println(sensorData.illuminance);
    Serial.print("Humidity: ");
    Serial.println(sensorData.humidityValue);
    Serial.print("Temperature Celsius: ");
    Serial.print(sensorData.degreeCelsius);
    Serial.println("C");
  
}

```

</details>

<details>
    <summary> User information </summary>

```sh
const char* ssid = "AndroidHotspot06_A2_F1";
const char* password = "****";
const char* mqttUsername = "HyeonseoLee";
const char* mqttPassword = "****";
```

</details>

📷 View
<details>
    <summary> Arduino </summary>

![image](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/d037542d-b782-4274-a63d-f8aa62c4d863)

</details>

<details>
    <summary> MQTT explorer </summary>
<img width="751" alt="KakaoTalk_20230816_164047568" src="https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/582e7330-9de1-4d1d-ba6a-052f077223a3">

</details>

---
### 2. Capture and send raspberry pie images

- Capture pictures and save disks using the libcamera library
- Encoding stored pictures into base64 and converting them to JSON format
- Use the paho-mqtt library to connect with the Hive Broker
- Establishing SSL/TLS connections and loading certificates and private keys
- Publish image data to HiveMQ broker in JSON format
- Separate password and certificate files from code, improving security

<details>
    <summary> Raspberry pi </summary>

```sh
import time
import json
import base64
import paho.mqtt.client as mqtt
import ssl
import subprocess
from getmac import get_mac_address
import config



macAddress = get_mac_address()

def onConnect(client, userdata, flags, rc):
    client.subscribe("smartfarm/images")


def takePhoto():
    fileName = f'{time.strftime("%Y%m%d-%H%M%S")}.jpg'
    subprocess.run(["libcamera-still", "-o", fileName])
    return fileName


def mqttSetup(username, password, brokerAddress, port):
    client = mqtt.Client()
    client.username_pw_set(username, password)
    client.tls_set("/etc/ssl/certs/ca-certificates.crt")
    client.connect(brokerAddress, port)
    return client


def main(username, password, brokerAddress, targetHour, targetMinute):
    
    
    mqttClient = mqttSetup(username, password, brokerAddress, 8883)
    mqttClient.onConnect = onConnect
    mqttClient.loop_start()

    while True:
        #TIme checking
        currentTime = time.localtime()
        currentHour = currentTime.tm_hour
        currentMinute = currentTime.tm_min

        if currentHour == targetHour and currentMinute == targetMinute:
            try:
                photoTaken = takePhoto()
                print(f"took picture: {photoTaken}")

                with open(photoTaken, "rb") as imageFile:
                    base64Image = base64.b64encode(imageFile.read()).decode('utf-8')
                data = {
                    'macAddress': macAddress,
                    'time': photoTaken[:-4],
                    'image': base64Image
                }
                message = json.dumps(data)

                topic = "smartfarm/images"
                mqttClient.publish(topic, message)
                print(message)

                # Capture cycle 
                time.sleep(60 - time.time() % 60)

            except Exception as e:
                print(f"failed to take a picture: {e}")

        time.sleep(1)  


if __name__ == '__main__':
    userName = config.mqttUserName
    password = config.mqttPassword
    brokerAddress = config.mqttBrokerAddress
    
    main(userName, password, brokerAddress, 15, 6)

```
</details>

<details>
    <summary> User information </summary>

```sh
mqttUserName = "HyeonseoLee"
mqttPassword = "****"
mqttBrokerAddress = "9c500c1053df40c795c005da44aee8f0.s2.eu.hivemq.cloud"
```

</details>

📷 View
<details>
    <summary> MQTT explorer </summary>
<img width="718" alt="KakaoTalk_20230819_140853347" src="https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/83b9dd4c-884f-493b-8a74-edc23fa8f8f9">

</details>

---
### 3. Configuring HiveMQ Brokers
- Build Your Own HiveMQ Broker
- Secure MQTT communication with TLS authentication
- Distributing certificates issued to Arduino and Raspberry Pi and establishing TLS connections

---
### 4. How to check your data
- Use MQTT Explorer to check the data sent to the HiveMQ broker
- Review of sensor data and base64 encoded image data in JSON format

📷 View
<details>
    <summary> MQTT explorer </summary>

<img width="948" alt="image (1)" src="https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/ef48743e-af80-4d43-9b45-1ea125f6d648">
</details>


---
### 5. Apply AlexNet

Using Kaggle data set, data was pretreated and then learned with the AlexNet model to enable classification. The momentum was set to determine the direction of progress based on previous weight updates and to improve model performance by reducing the learning rate when the verification loss did not improve. After learning, the following results were obtained for each of the train set and validation set, and we will develop an AI that effectively classifies weeds through future developments.

<details>
    <summary> Results </summary>

<img width="960" alt="AlexNet accuracy" src="https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/0d05ef3b-9ff2-4160-aa37-a21d21ec8d6a">

![AlexNet 학습 결과](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/e6e853bf-2c19-448f-8897-708a726be7ad)

![AlextNet valloss](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/1b64dfef-db69-4656-a8d5-afb5b42db094)
</details>


---
### 6. Conclusions

Through this project, we applied TLS authentication to MQTT communication between Arduino and Raspberry Pi to improve the security of data transmission. In the future, we will consider introducing stronger encryption technologies and optimizing the network of various sensor and device combinations.

---
### 7. References

﻿https://www.hivemq.com/article/mqtt-on-arduino-nodemcu-esp8266-hivemq-cloud/

﻿https://www.hivemq.com/article/mqtt-client-library-paho-python/

