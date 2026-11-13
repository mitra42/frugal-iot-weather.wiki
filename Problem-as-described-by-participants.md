# The problem, or aspects of it, as described by participants

The summary of the problem is in [Concept](https://github.com/mitra42/frugal-iot-weather/wiki/Concept#the-problem). Below is how participants have described it, or aspects of it, starting with their comments on the concept note.

To add your own description, add it underneath with your name.

> **Javier Jorge** (28 Oct 2026), on "The total cost of ownership is the real barrier": We designed a similar project still not in development. I agree that total cost of ownership is the real barrier. One suggestion: quantify it. In our validation stage [+30 days next to a commercial station + continuous outdoor exposure tests] we will record failure and drift of conventional sensors (rain bucket, anemometer, vane), which could give the project real maintenance numbers to justify the solid-state approach, or to show where a conventional sensor is still the better trade-off.
>
> > **Mitra Ardron** (28 Oct 2026): Agreed - quantifying the tradeoffs between accuracy; functionality; reliability; and cost is key.
> > It has become clear that functionality becomes a choice - does a particular install need wind-speed - its not clear yet whether accuracy/reliability can also be per-project choices.

> **andriani kesa** (24 Aug 2026), on "The Problem":
>
> Weather Stations & Sensors (fish ponds and marine deployments)
>
> Common Room has deployed weather stations and sensors at fish ponds (tambak) and coastal/marine sites in Indonesia.
>
> The Problem;
>
> Technology
> - Limited durability of prototype components
> - Comprehensive testing is still needed for sensor calibration and data quality
> - Power management remains inefficient
> - Harsh environmental conditions — extreme weather, unfriendly terrain, and potential wildlife interference — pose ongoing risks to hardware
> - Mismatched PCB-to-enclosure fit, resulting in an inefficient shape/dimension footprint
> - Unstable electricity supply
> - LoRa connectivity currently reaches only ~700 meters due to obstacles, including ketapang (Indian almond) trees and bakau (mangrove) trees, limiting range in vegetated coastal areas
>
> Open Source Solar-Powered Irrigation Tool (OSPIT)
>
> Common Room has also piloted smart farming/irrigation approaches, with OSPIT as a core part of that experience. Deploying OSPIT alongside these weather stations/sensors has surfaced its own set of limitations:
>
> 1. No flexible watering schedule yet — despite receiving temperature, humidity, and soil moisture data, the system can currently only trigger irrigation once per day
> 2. Durability still needs upgrading
> 3. The system can only be configured for a single location/single crop, with no support for polyculture setups
> 4. No plant-needs (water requirement) library yet to inform irrigation decisions per crop type
>
> > **Mitra Ardron** (24 Aug 2026): Thanks Kesa - this proposal is specific to weather stations. The rest of the Frugal-IoT project however covers your other points and I have previously sent email regarding some of the other issues - especially power management). Frugal-IoT as currently setup should be easy to configure to give you a flexible watering schedule either from current sensors or future weather station. I haven't looked at the OSPIT code/hardware yet, so don't know why this is not possible. Happy to cooperate to get that working independent of this Weather Station project.
