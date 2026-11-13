# Requirements - documenting requirements of specific potential users

From the concept note:

- Target users: smallholder farmers, agri-extension services, community organisations.
- Interested regions: Senegal, Mali, India, Indonesia, Guatemala, Argentina - and growing.
- Minimum viable accuracy requirements for key use cases are still to be defined - see "What We Are Looking For" in [Concept](https://github.com/mitra42/frugal-iot-weather/wiki/Concept#what-we-are-looking-for).

Requirements raised by specific groups, in comment threads on other pages:

- Common Room (Indonesia) - fish pond and marine deployments, OSPIT irrigation, [the problem as described by participants](https://github.com/mitra42/frugal-iot-weather/wiki/Problem-as-described-by-participants); BMKG calibration - [Concept](https://github.com/mitra42/frugal-iot-weather/wiki/Concept#the-opportunity); local manufacturing in Bandung - [Installation & Local Manufacturing](https://github.com/mitra42/frugal-iot-weather/wiki/Installation-and-Local-Manufacturing)
- Javier Jorge - stations far from WiFi coverage, LoRa to a gateway - [Connectivity](https://github.com/mitra42/frugal-iot-weather/wiki/Connectivity); accumulated rainfall - [Sensor Rain](https://github.com/mitra42/frugal-iot-weather/wiki/Sensor-Rain); a cheaper wind fallback - [Sensor Wind](https://github.com/mitra42/frugal-iot-weather/wiki/Sensor-Wind)
- Data processing - Elastic Search dashboards, AI driven farmer advisory - [Integration](https://github.com/mitra42/frugal-iot-weather/wiki/Integration#data-processing)

Below is a table of identified needs. I am presuming it is far from complete, and welcome edits.

|                                | Core | Cost[^1]<br>(USD) | Common<br>Room | Alter<br>Mundi | Add <br>yourself! |
| ------------------------------ | ---- | ----------------- | -------------- | -------------- | ----------------- |
| **Sensors**                    |      |                   |                |                |                   |
| Temperature, Humidity          | ✔    |                   |                |                |                   |
| Wind Speed & Direction         |      | ?                 |                |                |                   |
| Soil Temperature & Moisture    |      | 2                 |                |                |                   |
| Rain (accumulated / intensity) |      | ?                 |                |                |                   |
| Rain (presence)                |      | 1                 |                |                |                   |
| Particulates                   |      | 8-16              |                |                |                   |
| **Connectivity**               |      |                   |                |                |                   |
| WiFi                           | ✔    |                   |                |                |                   |
| LoRa                           |      | 4.50              |                | ✔              |                   |
| **Integrations**               |      |                   |                |                |                   |
| Meteorological Dept Approval   |      |                   | ✔              |                |                   |
| **Add features !**             |      |                   |                |                |                   |

[^1]: Cost is an estimated cost in addition to the "Core" unit
