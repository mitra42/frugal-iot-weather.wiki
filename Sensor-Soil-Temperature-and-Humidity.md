# Sensor Soil Temperature and Humidity

Soil temperature and humidity are relevant to farmers, especially in colder and dryer climates.

One challenge is that the optimum position for a weather sensor is high, while soil temperature & humidity is low.  Its probably more cost-effective, and more reliable to build independant devices talking to the weather station by WiFi or BLE.

|                         | Cost [^1]<br>USD                                               | Supported <br>in Frugal-IoT | Interface | Temperature | Humidity | Notes                                                 |
| ----------------------- | -------------------------------------------------------------- | --------------------------- | --------- | ----------- | -------- | ----------------------------------------------------- |
| DS18B20                 | [1.00](https://www.aliexpress.com/item/1005004105448773.html)  | ✔                           | OneWire   | ✔           |          | Comes on a 1m cable                                   |
| Capacitive Soil Sensors | [1.20](https://www.aliexpress.com/item/1005007353966390.html)  | ✔                           | Analog    |             | ✔        | Need to be close to Dev Board                         |
| Generic 3-prong         | [18.43](https://www.aliexpress.com/item/1005005260411098.html) | ✔ [^2]                      | RS485     | ✔           | ✔        | Can be on long cable, but cheaper to do separate unit |


See [Sensor](https://github.com/mitra42/frugal-iot-weather/wiki/Sensor) for other sensors.

[^1]: Prices are indicative, sourced from Ali Express, 10x where available, and including shipping to Australia. 

[^2]: Implemented but not tested on physical hardware as of Nov 2026
