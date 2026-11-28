---
layout: default
title: Measurement
---

# Measurement

## Sensor controller

Each controller integrates a single-board computer with a GPS receiver, inside a waterproof enclosure built for long-term outdoor deployment. The GPS supplies both an accurate time pulse and a 3D location. Network connectivity and power both arrive over Power over Ethernet, so a station needs one cable.

Timekeeping matters more here than it first appears. The controller runs an NTP daemon configured to use the GPS pulse-per-second output, giving a Stratum-1 timebase and minimizing time differences across the distributed network of sensors. Relating a sound peak to the aircraft that caused it depends on that agreement.

A single sensor controller can support multiple sensors simultaneously.

## ADS-B receiver

The primary receivers run [PiAware](https://flightaware.com/adsb/piaware/) and dump1090-fa with a standard RTL-SDR dongle inside the controller enclosure, connected to an ADS-B antenna fixed to the same enclosure. Every second, a daemon captures the JSON output of dump1090-fa, minimally processes the messages within, and publishes them to the Kafka aggregator along with receiver metadata.

Sites preferring the commercial, fully integrated [Radarcape](https://shop.jetvision.de/radarcape_en) receiver are served by a variant of the collector daemon that captures and transmits messages and metadata from it.

## Sound-level monitor

Noise is measured with [Convergence Instruments](https://convergenceinstruments.com) sound-level monitors, connected to the sensor controller over USB. A daemon captures the monitor's output and publishes it in real time to the same Kafka cluster.

## Flight and aircraft metadata

ADS-B positions alone do not describe a flight. The missing pieces are the arrival and departure airports, the assigned runways, the routes and procedures assigned by air traffic control, and the airframe, engine, and ownership of the aircraft.

Airport information can be obtained through external APIs or inferred by comparing the first or last known ADS-B position against airport and runway locations. Assigned procedures, routes, and runways can be inferred by comparing the trajectory against the locations and sequence of waypoints and runways. The FAA's [System Wide Information Management](https://www.faa.gov/air_traffic/technology/swim/) feeds carry this metadata directly, and SWIM messages are ingested into Kafka topics for reliable reception.

Airframe, engine, and ownership come from joining the ICAO24 identifier in the ADS-B message against aircraft registration datasets: the [FAA Aircraft Registry](https://www.faa.gov/licenses_certificates/aircraft_certification/aircraft_registry/) for US aircraft, and OpenSky's [Aircraft Metadata Database](https://opensky-network.org/datasets/metadata/) for others.

## Air traffic routes and procedures

The FAA [Coded Instrument Flight Procedures](https://www.faa.gov/air_traffic/flight_info/aeronav/digital_products/cifp/) dataset is a definitive source, downloaded, parsed, and archived monthly. It supplies airport, runway, and waypoint locations used for geospatial processing and queries. Flight procedures are converted to a directed-graph representation and processed with both standard and custom graph algorithms.

## Wind and weather

ADS-B messages usually report ground speed but not airspeed, and airspeed is an important factor in predicting the resulting noise. Wind speed and direction come from NOAA's [High-Resolution Rapid Refresh](https://rapidrefresh.noaa.gov/hrrr/) dataset; combined with the ground speed and heading from ADS-B, they give an estimated net airspeed, which defines the trajectory used for noise prediction.
