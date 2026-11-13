# Tradeoffs

Making visible the reliability / functionality / accuracy / cost tradeoffs.

- The key constraint is cost: of acquisition and of maintenance, adapted to local context.
- An open question is the balance between cost, functionality, reliability and accuracy and this needs to be addressed in each design decision.

For example [Wind measurement](Sensor-Wind) either has moving parts and is unreliable, or uses ultrasonics and is expensive.  Omitting it gives us lower functionality, but might be the right solution for some application. 

- Moving parts (anemometers, wind vanes, tipping-bucket rain gauges) need regular maintenance, calibration and eventual replacement, so the total cost of ownership is the real barrier - see the comment thread on quantifying it in [the problem as described by participants](Problem-as-described-by-participants).

Tradeoffs discussed in comments on other pages:

- Wind - cost of solid-state (\~€100) against reliability of cheaper commercial anemometers / vanes - [Sensor Wind](Sensor-Wind)
- Rain - detection against measurement of accumulated rainfall - [Sensor Rain](Sensor-Rain)
- Connectivity - LoRa as the base level against as an add-on - [Connectivity](Connectivity)
