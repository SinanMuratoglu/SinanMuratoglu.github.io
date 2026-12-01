---
title: Modular Guitar Pedal
---

# Modular Guitar Pedal

*In progress*

A distortion pedal built around a breadboard instead of a soldered board, so the circuit can be swapped or reworked without opening up a finished build. The enclosure is a welded sheet-metal housing designed in SolidWorks, with the tolerancing and functional dimensioning (GD&T) done properly so the parts actually fit together.

## Circuit

Breadboard-stage parts are from Tayda Electronics. There are two controls on the top panel, gain and level, plus a stomp switch, and the input/output jacks are on the sides.

<img src="breadboard.jpg" alt="Distortion circuit on a breadboard with footswitch, 9 V battery, pots, and input/output jacks" width="50%">

*The working circuit on the breadboard, before soldering*

<a href="schematic.png"><img src="schematic.png" alt="Schematic of the breadboard test circuit: TL072 gain stage with 1N4148 clipping diodes, tone filter, buffer, level pot, and 4.5 V bias supply" style="width:100%; max-width:900px; height:auto; background:#fff; border-radius:6px;"></a>

*Breadboard test circuit schematic (click to enlarge)*

- The first stage boosts the signal about 12–33× (roughly 21–30 dB, depending on the gain pot), and the 1N4148 diodes clip it
- The tone filter's corner sweeps from about 48 kHz down to about 480 Hz
- After that come a buffer and the level pot

## Demo

<div style="display:flex; flex-wrap:wrap; gap:20px;">
  <div style="flex:1; min-width:220px;">
    <p><strong>Distortion off</strong></p>
    <video src="distortion-off.mp4" controls playsinline width="100%"></video>
  </div>
  <div style="flex:1; min-width:220px;">
    <p><strong>Distortion on</strong></p>
    <video src="distortion-on.mp4" controls playsinline width="100%"></video>
  </div>
</div>

## Enclosure

- Uniform 1.5 mm steel (the shop brake tops out around there)
- 65 × 150 × 50 mm interior
- Base and walls welded; the lid and end panel form a hood hinged at the back
- Breadboard sits on a sheet-metal tray that slides in on four guide brackets from the open end
- Parts waterjet cut from flat-pattern sketches

[← Back to projects](../)
