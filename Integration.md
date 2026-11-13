# Integration - top level view of integrations

## Software & Ecosystem Integration

Collecting weather data has little value unless we process it.  By building within the Frugal-IoT framework, a number of data integrations come for free. 

* Weather APIs 
	* Wunderground
	* [weewx](https://weewx.com/) (Javier)
	* public weather-data (Javier - unsure what that might be)
	* Windguru (Javier)
	* [Open Weather Maps](https://openweathermap.org/api/stations?collection=other) (Javier)
	* [PWSweather.com](http://www.pwsweather.com/), [CWOP](http://www.wxqa.com/), [WOW](http://wow.metoffice.gov.uk/), and [AWEKAS](http://awekas.at/) and [others](https://github.com/weewx/weewx/wiki);
* AI Farmer Advisory
	* Formats currently unknown
* Graphing tools
	* Elastic-Search & Kibana / OpenSearch ✔
	* Grafana ✔
* Raw data export
	* CSV files ✔
	* Google Sheets ✔
* Integration with other weather stations - via their  standard (name)


## More details on some of these

I (or you) can create pages for any of these worth exploring in more details, but here are just some collected notes.
#### Weewx
Looks like an interesting project, it seems to be both a weather data analysis setup AND an integration into other projects (mentioning 
* [Wunderground](https://wunderground.com)
* [PWSweather.com](http://www.pwsweather.com/),
* [CWOP](http://www.wxqa.com/),
* [WOW](http://wow.metoffice.gov.uk/), 
* [AWEKAS](http://awekas.at/) 
* [others](https://github.com/weewx/weewx/wiki);

#### Weather Station's own standards (name?)

There seems to be a standard to read stations via either RS485 or at 433MHz and decoding a packet of data, should support this from both sides,
* reading from existing weather stations
* Outputing that format (maybe via flashed alternative with either RS485 or Radio)

I've seen some suggestions - that need tracking down, that the radios used in LoRa devices can be reprogrammed to work on this standard, though they probably need an antenna swap.