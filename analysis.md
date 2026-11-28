---
layout: default
title: Analysis
---

# Analysis

Once trajectories and measured noise are captured and stored, they are processed, analyzed, quantified, compared, categorized, and summarized into noise impacts.

## Attributing sound to aircraft

A sound-level monitor records every source, and only the noise from aircraft overflights is relevant. Separating them is the first problem.

Several approaches appear in the literature: threshold-and-duration, directional or arrayed microphones, and spectral identification. The method that proved effective is Determined Aircraft Position/Location for Aircraft Noise Extraction, or DAPLANE. It computes the time and distance of an aircraft's closest approach to the monitor from the ADS-B trajectory, which gives the estimated time at which that aircraft's sound peak should arrive. Time-series filtering and analysis then locate peaks above the background in the sound profile around that time.

This is where the trajectory representation pays off: the point, distance, and time of closest approach for any trajectory and monitor location are computed directly by [PostGIS](https://postgis.net/).

## Geographic aggregation

Estimating effects on affected populations means aggregating overflight counts and noise metrics over areas rather than points. The system does this two ways.

**Civic regions.** City, county, and US Congressional district boundaries are published in common GIS formats, used with PostGIS and client-side GIS libraries to aggregate and report metrics per region. These are the units in which policy is actually discussed.

**Grids.** A regular grid represents metrics with uniform granularity across an area. The system uses the [H3 hexagonal hierarchical geospatial indexing system](https://h3geo.org) at a range of resolutions, as a standard grid defined for the entire Earth. Hexagon grids are fused with other geographic data: population estimates per hexagon are computed by apportioning US Census block population according to how much of each block boundary falls within the hexagon. Weighting a metric by the population of its hexagon turns a noise measurement into an estimate of how many people it reached.

## Noise prediction

Deploying sound-level monitors densely enough to measure an entire metroplex is infeasible on cost and logistics. Capturing all flight traffic via ADS-B with a relatively small number of receivers is not. If the collected trajectories can be used to predict the noise from every aircraft on a fine-grained receptor grid, noise metrics can be estimated across the whole region.

The FAA's [Aviation Environmental Design Tool](https://aedt.faa.gov) is the required software for assessment of US regulatory actions involving aircraft noise and emissions, which makes it the right prediction engine despite being built for a different use. Driving it at this scale took three pieces of work:

- **Automation.** AEDT's implementation and workflows are built around desktop use through its graphical interface, which does not support automated processing of thousands of flights per day. Study creation, execution, and metric extraction had to be driven programmatically. [asif-gen](/software) generates its input files.
- **Trajectory modeling.** Representing an ADS-B trajectory accurately as an AEDT flight.
- **Validation.** Evaluating AEDT's predictions against measured noise levels.

The [large-scale validation study](/publications) is what that produced.
