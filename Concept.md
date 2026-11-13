# Concept - Frugal-IoT Weather Station

*A low-cost, open-source, solid-state, field-deployable weather station for smallholder and community applications*

From the concept note of 17 August 2026.

|  |  |
| :- | :- |
| **Stage** | Concept / early design / SEEKING FEEDBACK |
| **Context** | Frugal-IoT ecosystem |
| **Target users** | Smallholder farmers, agri-extension services, community organisations |
| **Interested regions** | Senegal, Mali, India, Indonesia, Guatemala - and growing |
| **Key constraint** | Cost: of acquisition and of maintenance, adapted to local context |

## The Problem

Commercial weather stations are simply unaffordable for smallholder farmer applications. This isn't a marginal cost problem - it's an order-of-magnitude gap. Across conversations with practitioners in Senegal, Mali, India, Indonesia, Guatemala and elsewhere, the same message surfaces: the data would be valuable, but no viable product exists at a price point that makes sense.

The purchase price is only part of the story. Conventional weather stations rely on moving parts - anemometers for wind speed, wind vanes for direction, tipping-bucket rain gauges - each of which requires regular maintenance, calibration, and eventual replacement. In remote or resource-constrained deployments, this maintenance cost is often prohibitive, and stations fall into disuse. The total cost of ownership is the real barrier.

**More detail: [the problem, or aspects of it, as described by participants](https://github.com/mitra42/frugal-iot-weather/wiki/Problem-as-described-by-participants).**

See also [Tradeoffs](https://github.com/mitra42/frugal-iot-weather/wiki/Tradeoffs).

## The Opportunity

Advances in sensors and solid-state electronics have made it theoretically possible to build a fully solid-state weather station - one with no moving parts, and therefore near-zero ongoing maintenance requirements. Despite this, we are not aware of any open, affordable implementation designed specifically for last-mile deployment.

This is the gap we want to fill. As a component of the Frugal-IoT ecosystem, a weather station of this kind would immediately serve a range of applications: precision agriculture, climate monitoring, early warning systems, and research in areas with little existing meteorological infrastructure.

The design will be fully open-source - hardware schematics, firmware, and assembly documentation included. This is a deliberate choice. It allows local manufacturers including technically competent community groups, to build, adapt, and customise the station without licensing costs or dependency on a hardware company, and it means the design can evolve with the communities using it. The overhead structures of a traditional hardware product are precisely what make commercial stations unaffordable in these contexts; open-source sidesteps that entirely, while moving support to the (mostly remote) support of local partners.

> **andriani kesa** (24 Aug 2026), on "The Opportunity": Following a dissemination event held on 19 August 2026, we secured permission from BMKG (Indonesia's national meteorological, climatological, and geophysical agency) to access their calibration facilities, along with a knowledge transfer on how to calibrate data from our installed sensors. BMKG is also preparing a simple SOP for micro-scale data collection that can be carried out by non-specialists — a development that directly supports the kind of community-operated, last-mile deployment this design is built for. Together, these steps begin to close the gap between an open-source solid-state station and nationally recognised data quality standards, strengthening the case for adoption beyond the pilot stage.
>
> > **commonroom_id** (24 Aug 2026): BMKG also opens up possibility in develop collaboration in citizen science approach for climate data collection & analysis.
>
> > **Mitra Ardron** (24 Aug 2026): Would be great to cooperate with BMKG on this.

> **Kokaib Saloj** (27 Aug 2026), on "The Opportunity": I think it's also a chance to make agriculture more appealing to young people. Right now a lot of them don't want to stick with farming, and I believe using tech can make it more attractive or spark more interest among the youth.

## Proposed Approach

The design requires work across multiple areas.

- Sensing - affordable; easy to build; reliable - see [Sensor](https://github.com/mitra42/frugal-iot-weather/wiki/Sensor)
- [Connectivity](https://github.com/mitra42/frugal-iot-weather/wiki/Connectivity) - for a variety of contexts
- [Power](https://github.com/mitra42/frugal-iot-weather/wiki/Power)
- [Enclosure](https://github.com/mitra42/frugal-iot-weather/wiki/Enclosure)
- [Installation & Local Manufacturing](https://github.com/mitra42/frugal-iot-weather/wiki/Installation-and-Local-Manufacturing)
- Software, ecosystem integration and data processing - see [Integration](https://github.com/mitra42/frugal-iot-weather/wiki/Integration)

## What We Are Looking For

We are at concept stage and looking to develop this collaboratively. Specifically, we are interested in:

- Research or engineering partners with experience in solid-state wind sensing or low-cost meteorological instrumentation
- Agronomic or climate-science partners who can help define minimum viable accuracy requirements for key use cases
- Field deployment partners in target regions who could co-design pilots and validate the hardware in real conditions
- Funders willing to support a proof-of-concept build and field validation phase

## Why Now

The combination of falling sensor costs, the maturity of the Frugal-IoT platform, and a clearly identified demand signal across multiple regions makes this the right moment for a focused development effort to move this from concept to prototype, and following this for field validation in a variety of contexts.

For further discussion, please [open an issue](https://github.com/mitra42/frugal-iot-weather/issues/new/choose) or join the [Frugal IoT weather whatsapp](https://chat.whatsapp.com/Kdy9ZvCH1zi2Q7qTNQMAMl?mode=gi_t).
