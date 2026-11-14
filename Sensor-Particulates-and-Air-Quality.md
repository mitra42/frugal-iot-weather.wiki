# Sensor Particulates and Air Quality

A specific need has been identified for Air Quality (AQ) monitoring in areas subject to seasonal fires.  There is a huge range of costs of sensors from 



| PARTICULATES                                                          | Cost [^1]<br>USD                                                | Supported in Frugal-IoT | Accuracy | PM1.0   | PM2.5   | PM10    | Notes                                                                                       |
| --------------------------------------------------------------------- | --------------------------------------------------------------- | ----------------------- | -------- | ------- | ------- | ------- | ------------------------------------------------------------------------------------------- |
| [GP2Y1010AU0F](https://www.aliexpress.com/item/1005006386455428.html) | 4                                                               |                         | Low      | N/A     | N/A     | N/A     | Cheap, low quality, measures dust, mostly good for e.g. fan automation. Kopernik have these |
| Plantronics                                                           | 9-15                                                            |                         | Good     | Various | Various | Various |                                                                                             |
| **Plantronics**                                                       |                                                                 |                         |          |         |         |         |                                                                                             |
| - PMS1003                                                             |                                                                 |                         |          |         | ✔       |         |                                                                                             |
| - PMS7003                                                             | [10.34](https://www.aliexpress.com/item/1005003233840012.html)  |                         |          |         | ✔       | ✔?      |                                                                                             |
| - PMSA003A                                                            | [$16.65](https://www.aliexpress.com/item/1005003233840012.html) |                         |          |         | ✔       | ✔?      |                                                                                             |
| - PMS5003                                                             | [$13](https://www.aliexpress.com/item/1005003233840012.html)    |                         |          |         | ✔       | ✔?      |                                                                                             |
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


#### Analysis of different products 

| Variant  | Maker     | Price now (USD) | List price | Measures                                             | Size (mm)                   | Notes                                                    |
| -------- | --------- | --------------- | ---------- | ---------------------------------------------------- | --------------------------- | -------------------------------------------------------- |
| ZPH02    | Winsen    | 3.03            | 3.83       | PM2.5, possibly VOC level                            | Not found                   | Infrared LED type, not laser; no PM1 or PM10             |
| ZH03B    | Winsen    | 8.87            | 11.23      | PM1, PM2.5, PM10                                     | Not found                   | Laser; UART and PWM; different protocol from Plantower   |
| PMS9103M | Plantower | 11.15           | 14.12      | Particulates, min 0.3 µm                             | 12 thick                    | Shielded on all six sides; Chinese-only datasheet        |
| PMS7003  | Plantower | 12.29           | 15.56      | PM1, PM2.5, PM10, 6 size bins                        | 48×37×12                    | Thin; needs an adapter board                             |
| PMS5003  | Plantower | 12.48           | 15.80      | PM1, PM2.5, PM10, 6 size bins                        | 50×38×21                    | The common default; 8-pin connector                      |
| PMS3003  | Plantower | 13.06           | 16.53      | PM1, PM2.5, PM10                                     | 43×50×21 (sources conflict) | Older generation; no serial control or passive mode      |
| PMS7003T | Plantower | 13.77           | 17.43      | Not verified                                         | Not verified                | I found no spec source for this one                      |
| PMSA003  | Plantower | 15.04           | 19.04      | PM1, PM2.5, PM10, 6 size bins                        | 38×35×12                    | Smallest; lowest standby current; needs an adapter board |
| PMS5003T | Plantower | 16.60           | 21.01      | PM1, PM2.5, PM10, 4 size bins, temperature, humidity | 38×50×21                    | Different data frame from the PMS5003                    |
Common to the three main Plantower models: active current ≤100 mA, working range -10 to +60 °C, effective range 0–500 µg/m³, and UART at 9600 8N1 with 3.3 V logic. One retailer notes that technically there is very little difference between them beyond size (via  [The Pi Hut](https://thepihut.com/products/pms5003-particulate-matter-sensor-with-cable)

**ZPH02 sources conflict.** Winsen’s datasheet says it detects VOC and PM2.5 at the same time, while Winsen’s own shop says it only detects dust. [directindustry](https://pdf.directindustry.com/pdf/zhengzhou-winsen-electronics-technology-co-ltd/zph02/244812-1084765.html)[winsen-sensor](https://shop.winsen-sensor.com/products/winsen-zph01b-zph02-zph03-zph04-zh03b-zh06-zh07-dust-sensor-series)

Prices are as read from [this supplier](https://www.aliexpress.com/item/1005003192292412.html) in your Chrome just now, before the $1.86 shipping and tax. All nine show roughly 9,900+ in stock. Specs are from the sources cited in my previous message.

Three things stand out:

- **The oldest part is not the cheapest.** The PMS3003 costs more than the PMS5003 and PMS7003 while doing less, so there is little reason to pick it unless you are replacing one.
- **This listing is not a bargain on the PMS5003.** The related listings on the same page showed one at $10.47 with a cable, against $12.48 here.
- **Whether a cable or adapter board is included is unknown.** The listing text I read does not say, and the PMS7003 and PMSA003 are awkward to wire without one.- 
- **Genuine versus clone is unresolved.** Nothing on the page settles it, and the seller is a general components trader, not Plantower. The prices are in the normal range for these parts, which neither confirms nor rules it out.

#### Regarding the adapter board for Plantower.

**The source for my claim** was The Pi Hut’s product pages, which say the PMS7003 and PMSA003 have small 2x5 block connectors that their included adapter board slots into. [thepihut](https://thepihut.com/collections/environment-air-quality-sensors/products/pmsa003-particulate-matter-sensor-with-adapter-board)

**Where to get one**, roughly in order of convenience:

- **Bundled with the sensor.** One of the related listings on the AliExpress page you sent was a PMS7003 “G7” at $10.24 + $6 shipping that says it includes a transfer board and cable. That is cheaper than the bare PMS7003 at $12.29 in your listing. The Pi Hut also sells the PMSA003 with an adapter board in the package, at a much higher price. [thepihut](https://thepihut.com/collections/environment-air-quality-sensors/products/pmsa003-particulate-matter-sensor-with-adapter-board)
- **Bought separately.** Botland sells an adapter for the PMS7003 at €4.50 that goes from the 10-pin 1.27 mm connector to a Molex PicoBlade plus four 2.54 mm pins. It also has a microUSB version that connects the sensor directly to a computer. [botland](https://botland.store/air-quality-sensors/13746-idc-adapter-10pin-127mm-molex-picoblade-125mm-v2-connectors-for-pms7003-sensor-5904422372187.html)[botland](https://botland.com.pl/en/sensors-clean-air/16479-idc-10pin-127mm-microusb-adapter-for-pms7003-sensor-soldered-pins.html)
- **Made yourself.** There is an open design on PCBWay that converts the 1.27 mm 10-pin connector to 2.54 mm using a 2x5 1.27 mm female socket, a 1x6 2.54 mm header and one capacitor. EasyEDA has a similar PMS7003 breakout under CC BY-SA 4.0. [pcbway](https://www.pcbway.com/project/shareproject/PMS7003_adapter_board.html)[easyeda](https://easyeda.com/fabiano.riccardi/pms7003-breakout-board)

One thing to check before buying: the Pi Hut notes its bundled board only brings out VCC, GND, RX and TX on the 2.54 mm pins, not SET or RST. If you want to put the sensor to sleep between readings by pin, you need a board that exposes SET, such as the six-pin PCBWay design. [thepihut](https://thepihut.com/collections/environment-air-quality-sensors/products/pmsa003-particulate-matter-sensor-with-adapter-board)

I have not confirmed whether your original listing includes any board or cable with the PMS7003 or PMSA003 variants. I can look at its description images in Chrome if you want that settled.

#### For the PM5003 which looks like a good first one to try 
Two things to get right when ordering:

- **Make sure a cable is included.** The PMS5003 doesn’t need an adapter board, but its 8-pin connector is a fine-pitch PicoBlade type, not something jumper wires fit. Your original listing doesn’t say whether a cable comes with it. The related listing on that page, “PMS5003 PM2.5 PM10+Cable” at $10.47, names the cable and is $2 cheaper than the $12.48 variant.
- **Avoid the PMS5003T unless you want its built-in temperature and humidity.** It looks identical but uses a different data frame and reports four size bins instead of six, so a plain PMS5003 driver setting will misread it.

For wiring, it needs a 5 V supply for the fan, but the serial lines are 3.3 V logic, so it connects straight to an ESP32 or ESP8266 without level shifting.