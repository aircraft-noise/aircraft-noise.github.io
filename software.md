---
layout: default
title: Software
---

# Software

Open-source components of the system are published at **<https://github.com/aircraft-noise>**.

## asif-gen

Generates ASIF files for the FAA's [Aviation Environmental Design Tool](https://aedt.faa.gov). It takes a template describing the AEDT study and a JSON file of aircraft flights, with optional filters over those flights, and produces the input AEDT reads.

This is the piece that makes AEDT usable at scale. As the [Analysis](/analysis) page describes, AEDT is built around desktop use through its graphical interface, so running predictions over thousands of flights means generating its inputs programmatically.

Clojure. <https://github.com/aircraft-noise/asif-gen>

## Route-Classification

Classifies flight paths by the route a flight actually took, such as SERFR. Refining paths this way gives a better representation of the noise generated over particular areas, and makes noise heatmaps legible to a general audience rather than only to specialists.

Python. <https://github.com/aircraft-noise/Route-Classification>

## Classification_webapp

A web application for classification.

JavaScript and Python. <https://github.com/aircraft-noise/Classification_webapp>

## This site

The source for these pages, as static Markdown built by GitHub Pages.

<https://github.com/aircraft-noise/aircraft-noise.github.io>
