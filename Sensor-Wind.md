# Sensor Wind

Wind - direction, speed and gusts, is probably a "nice to have". It will probably be required for integration with weather services, but is not as useful to agriculture. 

You can get wind speed & direction on cheap weather kits, but anecdotally they are seriously unreliable because they are moving parts.  There are zero-moving part solutions, but we haven't seen anything under [USD110](https://www.aliexpress.com/item/1005007798498855.html) yet. 

This may be something we can build ourselves for a lot less, but it remains a topic for later research.

Comments ...
> **Javier Jorge** (28 Oct 2026), on "Wind speed & direction - under investigation; cheapest solution so far is": ~€100 is the main cost barrier of the whole design. Adapting commercial anemometers and vanes with simple pulse/analog interfaces to an ESP32 and document the resulting cost and reliability as a fallback option while solid-state wind sensing is investigated would be great.
>
> > **Mitra Ardron** (28 Oct 2026): Agreed - that cost is the key, the reliability of the cheaper commercial anemometers / vanes is the question that makes me think solid-state. It might also be possible to replicate the solid-state, the hardware isn't expensive (4 simple ultrasonic pairs at around €3 each), its the algorithms that are hard.

See [Sensor](https://github.com/mitra42/frugal-iot-weather/wiki/Sensor) for other sensors.
