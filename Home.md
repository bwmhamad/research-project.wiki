# Introduction
Arduino project for Lebanese University. This project is built to measure the power consumption of base station in variation of data passing in and out, humidity, temperature and number of users. To simulate the behavior of base station it uses WIFI and Ethernet modules deployed together. Data coming from Ethernet is then shared upon variable number of WIFI users. To collect the measurements humidity/temperature sensor and current sensor were used. All data is stored on micro SD. The collected data was used to construct regression model that can predict power consumption. Project consists of two setups as described below.

# Setup 1

## Project Schematic
![Schematic](http://bwstudios.ru/project_bb.png)
## Components Used
* Arduino UNO
* NodeMCU ESP8266 WIFI Module
* ENC28J60 Ethernet Module
* ACS712 Low Current Sensor Board
* MicroSD Card Module
* DHT22 Temperature/Humidity Sensor Module
* 12v DC Power Supply

## Libraries Used
* esp-open-sdk [[1](https://github.com/pfalcon/esp-open-sdk)]
* DHT-sensor-library [[2](https://github.com/adafruit/DHT-sensor-library)]
* esp-lwip [[3](https://github.com/jonask1337/esp-lwip)]
* ESP8266 core [[4](https://github.com/esp8266/Arduino)]
* ESP-Now-Gateway [[5](https://github.com/PuceBaboon/ESP-Now-Gateway)]
* esp_wifi_repeater [[6](https://github.com/martin-ge/esp_wifi_repeater)]
* ESPTool [[7](https://github.com/espressif/esptool)]
* Software Serial [[8](https://github.com/PaulStoffregen/SoftwareSerial)]

## Architecture
ESP8266 gets connected to internet through ENC28J60 Ethernet module. ESP8266 and Arduino are connected through serial communication using 52000 baud. NodeMCU send data to Arduino approximately every 1 seconds. This data includes:
* timestamp
* bytes in
* bytes out
* packets in
* packets out
* number of clients
* voltage on NodeMCU power input pin

Arduino in its turn parses the data coming from ESP and updates the information from both ACD712 and DHT22 then stores all acquired data on MicroSD card.

## Building the source code
### arduino
Source code for Arduino can be built and flashed using official [Arduino IDE](https://www.arduino.cc/en/Main/Software). Open sketch with the IDE and select your Arduino port. Next, download the [DHTLib](https://github.com/adafruit/DHT-sensor-library) then on the Arduino IDE, Include the library, Sketch -> Include Library -> Add .zip library and select the DHT22.zip. Click upload button and the sketch should upload just fine.
### router
Compile code using esp-open-sdk library [[1](https://github.com/pfalcon/esp-open-sdk)]. Download [esp-tool](https://github.com/espressif/esptool) and flush the obtained binaries to appropriate port.

## Reading data from ACS712
ACS712 is low current sensor which is primarily designed for use with micro-controllers. it outputs values between 0 and 1024 on Arduino board. It's important to note that in order for the sensor to work correctly its output shall be connected to 5V compatible ADC (see issues encountered.) When no load is available ASC712 outputs ACD value 512 since it can measure both negative and positive current so we'll have to subtract 2.5V from the result. To get the proportional value of voltage, we multiply by Vcc/1024. Dividing the obtained value by the sensitivity (mV/A) provides the Input current. Sensitivity for the 5AMP sensor is given to be 100mV in its data sheet. [[9](https://www.sparkfun.com/datasheets/BreakoutBoards/0712.pdf)] The value of sensor's data is then quantised to measure the average current during consecutive data writes. [[10](http://henrysbench.capnfatz.com/henrys-bench/arduino-current-measurements/acs712-current-sensor-user-manual/)]

```c++
#define VPP 0.0048828125
#define SENSITIVITY 0.066
float update_sensor_value()
{
  if(sum_total == 0) return current;
  float voltage = (sum*1.0/sum_total) * VPP;
  voltage -= 2.25;
  return voltage / SENSITIVITY;
}
```

## Contribution to third party libraries
Since Ethernet was chosen to be the source of internet for connected devices, there esp-router-repeater library had no ability to set default route to be the ENC28J60 network. Additional commands were implemented that allows to add default route and save it in the default route to en0 interface.

## Issues
### Reading data from ACS712 on NodeMCU
One of the reasons why Arduino was used in parallel with NodeMCU was ESP8266's ACD limitation to read data from ACS712 sensor. While ACS712 needs 5V to operate correctly NodeMCU has only 3.3v output pins. In additions, Arduino ADC can accept 1024 values between 0v and 5v whereas, according to the ESP8266 datasheet [[11](https://www.espressif.com/sites/default/files/documentation/0a-esp8266ex_datasheet_en.pdf)], the ADC pin has 10 bit resolution. This means that analog reading can only converts voltage between 0 and 3.3V. So 1024 steps between 0v and 3.3v. However, there is a way to convert 5.5V ADC inputs to 3.3V using transistors. [[12](https://www.quora.com/ACS712-is-working-with-Arduino-but-not-with-NodeMCU-Why)].

### NodeMCU not booting with ENC28J60
This is actually an ESP problem, not a ENC28J60. The issue is that the chip-select for the external SPI is actually routed via GPIO15 which is one of the “magic” pins at boot-up/reset which changes the way that the ESP8266 behaves. Connecting CS line simply directly to GPIO15 caused the ESP to drop into programming mode. To resolve this issue a 2N3905 transistor was used to decouple GPIO15 pin [[13](https://esp8266hints.wordpress.com/category/ethernet/)].

### Nano V3 Ethernet Shield ENC28J60 issue
Trying to make ENC28J60 work with NodeMCU connection instructions were followed and 2N3905 transistor used for decoupling GPIO15 along with 3.3k resistor. NodeMCU was booting fine but from Serial output it seems to fail starting ENC28J60. It looks like ESP-Now-Gateway that was used to connect ESP to ENC28J60 is not compatible with Nano V3 Ethernet Shield ENC28J60. Issue was posted on their Github.

### NodeMCU users limitation
NodeMCU router failed to collect data from large number of users due to hardware/software limitations in ESP library. According to [this](https://github.com/esp8266/Arduino/issues/4460) Github issue, ESP8266 can handle maximum of 4 simultaneous connections. However, this number was increased to 7 in our implementation. That's why number of subjects for data gathering was decreased. 

### NodeMCU collecting data
It was first intended to use second NodeMCU to store data on remote server. This NodeMCU was connected to the first NodeMCU that was serving as router through WiFi and acting as one of its clients. Data collection was handled using serial communication with Arduino and telnet connection with router. However, this approach was changed because of low ESP8266 user limitation, which resulted in decrease in number of actual router users. Moreover, not only telnet connection was slowing the router, but also it was unreliable since router needs casual restarts due to power failures or it was too busy to respond.

### NodeMCU code limitations
Due to large number of libraries used and enormous number of code lines, `.text` section of NodeMCU run out of space to flash additional functions. Some code refactoring was made and some functions were moved to FLASH storage.

### Arduino memory limitations
Due to large number of variables used in Arduino sketch, usage of SD card library, and since Arduino Uno only has 2K bytes of SRAM [[14](https://cdn-learn.adafruit.com/downloads/pdf/memories-of-an-arduino.pdf)], SRAM limit was reached what caused Arduino code crashes. Some refactoring was made to use minimum number of variables possible and removing some libraries (like JSON parsing.) Mostly all dynamically allocated variables (local) were eliminated in favor of global variables. 

### Power failures
Due to large power consumption of NodeMCU and ENC28J60 the whole setup experienced many power failures what caused the router to freeze. Anti-freeing software protection was implemented for router and many power sources were tested before we could find stable one.

# Setup 2

## Description
This setup came to solve multiple problems faced in the first setup. In this setup, NodeMCU ESP8266 chip was replaced by a stationary router and ENC28J60 Ethernet Module was replaced by W5100 Arduino Ethernet Shield. This setup has tremendously improved the stability of measurement gathering and addressed multiple issues that are discussed below.

## Project Schematic
![Schematic](http://bwstudios.ru/project_bb_2.png)
## Components Used
* Arduino UNO
* Arduino UNO Ethernet Shield (V1)
* Stationary Router (SHIRO WR54-01 and DLink DIR-601)
* ACS712 Low Current Sensor Board
* DHT22 Temperature/Humidity Sensor Module
* 9v DC Power Supply

## Libraries Used
* DHT-sensor-library [[2](https://github.com/adafruit/DHT-sensor-library)]
* Arduino SD library [[15](https://www.arduino.cc/en/reference/SD)]

## Architecture
Home route is connected to the Internet through WAN port by using static IP address. Arduino is connected to the router through Arduino Ethernet Shield to collect data from the router. Following data is accessible:
* timestamp
* packets in
* packets out
* number of clients

Arduino in its turn parses the data coming from router and updates the information from both ACD712 and DHT22 then stores all acquired data on MicroSD card that is located on Arduino Ethernet Shield.
Two router models were tested; SHIRO WR54-01 and DLink DIR-601.

## Project Enhancements
* **Increased number of WIFI clients:** While first setup was limited to 6-8 WIFI clients, the collected data was insufficient to convict results regarding the power consumption. Second setup came to solve this issue by using a more powerful router that supports more wireless clients. In this sight, by using the SHIRO WR54-01 router the setup was able to handle up to 13 wireless client stations (based on the trials). While using DLink DIR-601 this number was further increased to 15 remote stations [[16](https://eu.dlink.com/uk/en/support/faq/routers/mydlink-routers/dir-868l/how-many-simultaneous-users-can-my-wifi-network-handle)].
* **Power failures:** In the first setup, Ethernet shield and SD module were using a lot of power which lead to certain power failures during measurements gathering. While the issue was addressed in the first setup, second setup is considered to be more stable in terms of power failures.
* **Ethernet and Routing stability:** Since first setup was based on a custom routing software installed on NodeMCU chip, it had some issues with routing packets coming from wireless clients to the Ethernet interface. This minor issues were solved by using a stationary router that handles packet routing using hardware.
* **Simplified Setup:** First setup was harder to maintain as it had a custom NodeMCU firmware as well as arduino code. Second setup is only based on Arduino standard libraries as well as additional library for DHT sensor.

## Building from source code
Second setup only has native Arduino code for Arduino IDE. There are two versions for the same setup; one using SHIRO WR54-01 router and second using DLink DIR-601 router. Source code for Arduino can be built and flashed using official [Arduino IDE](https://www.arduino.cc/en/Main/Software). Open sketch with the IDE and select your Arduino port. Next, download the [DHTLib](https://github.com/adafruit/DHT-sensor-library) then on the Arduino IDE, Include the library, Sketch -> Include Library -> Add .zip library and select the DHT22.zip. Click upload button and the sketch will be flushed to the board. Please note that Arduino SD library is included in Arduino IDE so no additional libraries need to be downloaded.

## Reading data from ACS712
ACS712 is low current sensor which is primarily designed for use with micro-controllers. it outputs values between 0 and 1024 on Arduino board. It's important to note that in order for the sensor to work correctly its output shall be connected to 5V compatible ADC. When no load is available ASC712 outputs ACD value 512 since it can measure both negative and positive current so we'll have to subtract 2.5V from the result. To get the proportional value of voltage, we multiply by Vcc/1024. Dividing the obtained value by the sensitivity (mV/A) provides the Input current. Sensitivity for the 5AMP sensor is given to be 100mV in its data sheet. [[9](https://www.sparkfun.com/datasheets/BreakoutBoards/0712.pdf)] The value of sensor's data is then quantised to measure the average current during consecutive data writes. [[10](http://henrysbench.capnfatz.com/henrys-bench/arduino-current-measurements/acs712-current-sensor-user-manual/)]

## Reading data from the routers
Data from both routers (SHIRO WR54-01 and DLink DIR-601) was acquired by accessing the administrator panel by performing HTTP calls. However, accessing administrator dashboard required an access token and maintaining a session between router and Aduino in order to access the information. Following are the procedures of maintaining session for both routers:
### SHIRO WR54-01 router
For SHIRO WR54-01 router that supports Basic HTTP authentication method it was enough to add the md5 hash of credentials to the Arduino script after extracting it using Burp packet interceptor. Burp or Burp Suite is a set of tools used for penetration testing of web applications [[17](https://portswigger.net/burp)].
### DLink DIR-601
The communication of DLink DIR-601 router with the browser was studied using Burp Suite [[17](https://portswigger.net/burp)]. Router first receives the username and password from the browser through a login form. Later on, router stores the IP address of the machine that requested login and authenticates each request using that IP. Hence, administrator's username and password were stored in the Arduino sketch. After that, first request for login is sent to the login endpoint. All requests after that are authenticated by sending the client's IP address. If session is expired, Arduino script detects that by parsing the response and communicates with the login endpoint again.

## Issues

### Relatively small number of users
While first setup was only able to handle 6-7 wireless clients at the same time, second setup has doubled the number of users that can be connected to the client. However, 13 users using SHIRO WR54-01 was still relatively small number to perform the analysis. That's why SHIRO router was replaced by DLink DIR-601 which has more number of clients available.

### Clients disconnecting from the router
When sending many requests at the same time to the router it was spending a lot of processing power to handle the HTTP requests sent to the admin panel, hence disconnecting the wireless clients that were connected. To address this issue, the timestamp of each request was stored in the Arduino memory and next request was performed with a random delay to avoid any delay in routing the client's packets.

### Missing metrics
First setup had more data available for analysis where it was possible to collect number of bytes that flow in and out from the router. However, in second setup both router only provide number of packets that flow in and out.