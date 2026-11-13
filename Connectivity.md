# Connectivity

Remote deployment demands flexible connectivity, to avoid stations in better connected locations paying the costs of LoRa or GSM required in remote contexts.

- Wi-Fi - for sites with local network access \~[€3](https://www.aliexpress.com/item/1005004609057820.html)-[€6](https://www.aliexpress.com/item/1005003145192016.html)
- LoRaMesher - for low-power wide-area coverage in off-grid or rural contexts adds [\~€20](https://www.aliexpress.com/item/1005005167194386.html)
- GSM / cellular - for locations where LoRa infrastructure is absent adds [\~€30](https://www.aliexpress.com/item/1005003036514769.html)+SIM

> **Javier Jorge** (28 Oct 2026), on "Connectivity": In our context, weather stations are usually installed outdoors far from WiFi coverage, so a single connectivity option is not enough. We suggest a dual approach: (1) a direct LoRa link between the station and a nearby gateway node, which carries the station's data and gives the station its range and low power use, and (2) a WiFi/Ethernet uplink at the gateway. WiFi integration is vital, because it is what lets the data reach other open weather software and APIs (e.g. weewx or public weather-data networks) and local dashboards. Stations in covered sites could skip the gateway and connect over WiFi directly. This keeps the base station cheap while still covering remote sites.
>
> > **Mitra Ardron** (28 Oct 2026): I think I agree that going straight to LoRa mesh is the right solution with a LoRa<>WiFi gateway. We've already got this functionality in Frugal-IoT but I think what you are saying is that LoRa should be be the base level, not an add-on.
