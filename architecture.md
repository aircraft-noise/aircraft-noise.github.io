---
layout: default
title: Architecture
---

# Architecture

Quantifying the noise impact of an overflight requires knowing both the trajectory of the aircraft and the resulting noise on the ground. The system collects aircraft positions and speed over ground via ADS-B, sound levels, flight and aircraft metadata, air traffic routes and procedures, and wind and weather conditions, then joins them.

## Collection

A distributed network of sensors is mounted outdoors across the region of interest. Each [sensor controller](/measurement) integrates a single-board computer and a GPS receiver in a weatherproof enclosure, powered and networked over Power over Ethernet. The GPS pulse per second drives an NTP daemon to give each station a Stratum-1 timebase, which keeps time differences between distributed sensors small enough that sound and position can be related.

Software daemons on the controller capture each sensor's output and publish it in real time to a centralized aggregator in a data center, implemented as an [Apache Kafka](https://kafka.apache.org/) cluster. Receiver metadata, including GPS location and controller status, is published to the same aggregator.

## Storage

Real-time ADS-B messages, sound-level measurements, and FAA [System Wide Information Management](https://www.faa.gov/air_traffic/technology/swim/) feeds are received and stored by Kafka, then processed and ingested into a [Postgres](https://www.postgresql.org/) database augmented with [PostGIS](https://postgis.net/) for geospatial queries and [TimescaleDB](https://www.timescale.com/) for very large time-series tables.

ADS-B messages from multiple receivers are de-duplicated, segmented into flights, and annotated with metadata. The trajectory is included in each flight record, encoded as a PostGIS 4D LineString. That representation is what makes the rest of the system tractable: arbitrary spatio-temporal queries support statistical analyses over vast numbers of flights across arbitrary time periods.

A recurring requirement is the point, distance, and time of closest approach of a trajectory to a location of interest, such as the position of a sound-level monitor. PostGIS computes, filters, and returns these dynamically for any stored trajectory and location pair, which is the foundation of [sound attribution](/analysis).

## Analysis

Raw data is processed, analyzed, quantified, compared, categorized, and summarized into noise impacts. This covers attributing measured sound peaks to specific overflights, computing noise metrics, aggregating them geographically, and predicting noise with the FAA's [Aviation Environmental Design Tool](https://aedt.faa.gov) for comparison against measurement. The [Analysis](/analysis) page describes each.

## Visualization

Flight traffic and noise metric contours are rendered by a [web application providing 3D geospatial views](/visualization).

## Relationship to the [OpenSky Network](https://opensky-network.org)

The ADS-B collection subsystem provides similar functionality to the OpenSky Network at a much smaller scale, focused on the project's specific needs. What it adds for this purpose:

- Real-time access to ADS-B messages received by every receiver in the network.
- Messages from all receivers aggregated, de-duplicated, segmented into flights, and stored in a local Postgres database, which gives high-performance access to flight and trajectory data.
- Trajectories represented as PostGIS 4D LineStrings, enabling geo-temporal queries.
- Specialized trajectory representations optimized for high-performance visualization, particularly animation.
