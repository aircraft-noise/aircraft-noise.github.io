---
layout: default
title: Publications
---

# Publications

Both papers come from the **Metroplex Overflight Noise Analysis project**, a collaboration with the [Department of Aeronautics & Astronautics](https://aa.stanford.edu) at Stanford University. MONA built the system described on this site and is complete.

## The system

**A System for Measurement and Analysis of Aircraft Noise Impacts**
Donald C. Jackson, [Thomas C. Rindfleisch](https://tcracs.org/1acn-sum/), [Juan J. Alonso](https://aa.stanford.edu/people/juan-alonso)
Department of Aeronautics & Astronautics, Stanford University
*Engineering Proceedings* **2021**, 13, 6. <https://doi.org/10.3390/engproc2021013006>
Presented at the 9th OpenSky Symposium, Brussels, 18-19 November 2021. Published 29 December 2021. Open access.

Describes the MONA system architecture, its design, and its capabilities: the sensor controllers, the ADS-B and sound-level collection path, the Kafka and [Postgres](https://www.postgresql.org/) storage layer, attribution of sound to overflights, geographic aggregation, AEDT-based prediction, and visualization. It is the source for everything on this site.

## The research it produced

**A large-scale validation study of aircraft noise modeling for airport arrivals**
Thomas C. Rindfleisch, Juan J. Alonso, Donald C. Jackson, Brian C. Munguía, Nicholas W. Bowman
*Journal of the Acoustical Society of America* **155**, 1928-1949 (2024). <https://doi.org/10.1121/10.0025276>
Published 11 March 2024.

Validating noise models at scale needs exactly what MONA was built to produce: measured ground noise attributed to identified aircraft, across many flights, with the trajectory of each one known. This study is that comparison carried out for airport arrivals, and it is the research result the project set out to make possible.

## Related work

Thomas C. Rindfleisch keeps a body of aircraft noise work at **[Aircraft Overflight Noise in Palo Alto](https://tcracs.org/1acn-sum/)**: measurement reports from 2015 and 2016, a Palo Alto and Santa Cruz comparison, a model for the shape of an overflight sound peak, an analysis of herringbone approaches, and a historical note on where the FAA's DNL 65 dB criterion came from.
