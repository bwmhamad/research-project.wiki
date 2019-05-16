## Introduction
Arduino project for Lebanese University. This project is built to measure the power consumption of base station in variation of data passing in and out, humidity, temperature and number of users. To simulate the behavior of base station it uses  WIFI and Ethernet modules deployed together. Data coming from Ethernet is then shared upon variable number of WIFI users. To collect the measurements humidity/temperature sensor and current sensor were used. All data is stored on micro SD. The collected data was used to construct regression model that can predict power consumption.

## Project Schematic

## Components Used
* Arduino UNO
* NodeMCU ESP8266 WIFI Module
* ENC28J60 Ethernet Module
* ACS712 Low Current Sensor Board
* MicroSD Card Module
* DHT22 Temperature/Humidity Sensor Module
* 12v DC Power Supply

## Libraries Used
* esp-open-sdk [[link](https://github.com/pfalcon/esp-open-sdk)]
* DHT-sensor-library [[link](https://github.com/adafruit/DHT-sensor-library)]
* esp-lwip [[link](https://github.com/jonask1337/esp-lwip)]
* ESP8266 core [[link](https://github.com/esp8266/Arduino)]
* esp_wifi_repeater [[link](https://github.com/martin-ge/esp_wifi_repeater)]


## Architecture
ESP8266 gets connected to internet through ENC28J60 Ethernet module. ESP8266 and Arduino are connected through serial communication using 52000 baud. NodeMCU send data to Arduino approximately every 1 seconds. This data includes:
* timestamp
* bytes in
* bytes out
* packets in
* packets out
* number of clients
* voltage on NodeMCU power input pin

Arduino in its turn parses the data coming from ESP and also updates the information from other connected sensors then stores acquired data on MicroSD card.

