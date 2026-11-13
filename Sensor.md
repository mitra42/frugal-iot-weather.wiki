# Sensor - top level view of sensor options

There are a number of sensing options. 

An open question, which will be a focus of a lot of the development effort, is the balance between cost, reliability, functionality and accuracy. 

A key insight is that a classic weather station really only serves one purpose - while in practical use the station needs functionality tailored to the use-case. For example farmers might need UV Light; Soil Temperature & Pressure; while those engaged in monitoring the annual fires in Indonesia want particulate measurement, while rain & wind measurement might only be needed for integration with Met offices. 

In terms of functionality, the most likely solution will be a core module with some of the cheaper sensors built in, plus those three sets of add-ons to allow easy extension for specific needs. 

The sensors are explored in more detail on other pages, but in summary.

| Sensing                                                             | Notes                                                                                                                                                                            |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Temperature, Humidity, Pressure](Sensor-Basic)                     | Will be on core PCB                                                                                                                                                              |
| [Light Ambient](Sensor-Light)                                       |                                                                                                                                                                                  |
| [Light UltraViolet](Sensor-Light)                                   | Relevant to farmers                                                                                                                                                              |
| [Soil Temperature & Humidity](Sensor-Soil-Temperature-and-Humidity) | May be better in separate sensor (ground vs pole)                                                                                                                                |
| [Particulates](Sensor-Particulates-and-Air-Quality)                 | For Air Quality Monitoring - especially Indonesia                                                                                                                                |
| [Wind Speed & Direction](Sensor-Wind)                               | Expensive or Unreliable - needs research, may not be required for agri-focussed weather                                                                                          |
| [Rain](Sensor-Rain)                                                 | Accumulated and Intensity is expensive if accurate, prone to maintenance issues. Presence/absence is less useful but cheap. There may be alternative solutions - needs research. |
| What else ?                                                         |                                                                                                                                                                                  |
