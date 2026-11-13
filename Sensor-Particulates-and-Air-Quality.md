# Sensor Particulates and Air Quality

A specific need has been identified for Air Quality (AQ) monitoring in areas subject to seasonal fires.  There is a huge range of costs of sensors from 



| PARTICULATES                                                          | Cost [^1]                                                       | Supported in Frugal-IoT | Accuracy | PM1.0   | PM2.5   | PM10    | Notes                                                                                       |
| --------------------------------------------------------------------- | --------------------------------------------------------------- | ----------------------- | -------- | ------- | ------- | ------- | ------------------------------------------------------------------------------------------- |
| [GP2Y1010AU0F](https://www.aliexpress.com/item/1005006386455428.html) | $4                                                              |                         | Low      | N/A     | N/A     | N/A     | Cheap, low quality, measures dust, mostly good for e.g. fan automation. Kopernik have these |
| Plantronics                                                           | $9-$15                                                          |                         | Good     | Various | Various | Various |                                                                                             |
| Nova SDS011                                                           | [$20](https://www.aliexpress.com/item/1005008303508944.html)    | ✔ [^2]                  |          |         | ✔       |         | MikeJ has one                                                                               |
| HM3301                                                                | [$27.60](https://www.aliexpress.com/item/1005007797723487.html) | ✔ [^2]                  |          |         | ✔       |         | MikeJ has one                                                                               |

| GASES       | Cost [^1]<br>USD | Supported<br>in Frugal-IoT | CO2 | NO  |
| ----------- | ---------------- | -------------------------- | --- | --- |
| SCD40,SCD41 | 10               |                            | ✔   |     |
|             |                  |                            |     |     |


See [Sensor](Sensor) for other sensors.

Other projects doing Particulate Sensing include
* [AirROHR](https://sensor.community/en/sensors/airrohr/)

There needs to be an effort to identify which projects are active, and worth the effort to integrate with. 

[^1]: Prices are indicative, sourced from Ali Express, 10x where available, and including shipping to Australia. 

[^2]: Implemented but not tested on physical hardware as of Nov 2026
