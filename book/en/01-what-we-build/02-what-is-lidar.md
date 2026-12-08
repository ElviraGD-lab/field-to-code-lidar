---
title: "What is LiDAR, and why does it see the forest?"
---

## Where we left off

We have a question and a page of specification. We want to know how fast the forest grows by the lines, and not as one number for the whole province but as a map, because according to the foresters' table beech on neighbouring slopes grows at rates that differ severalfold. A map cannot be built from sample plots; there are too few of them. We need a way to measure forest height everywhere at once, and in the prologue we named it: laser survey from an aircraft, LiDAR. It is time to work out what that is.

## What we want to know

How LiDAR measures, what it gets in a forest and why it sees what a photograph does not. By the end of the lesson it will be clear how forest height comes out of a laser survey, and how its growth comes out of two surveys.

## A rangefinder on an aircraft

The word 'LiDAR' is short for *Light Detection and Ranging*, that is, detecting things and measuring distance with light [1]. To a surveyor the principle itself is familiar: the reflectorless rangefinder of a total station does the same thing. The instrument sends out light, catches the reflection and from it works out how far away the object is. LiDAR sends out short flashes, pulses, and measures the time it takes a pulse to reach the ground and come back. Light travels at a known speed, and the path is covered twice, there and back, so:

```
range = c * t / 2
```

- `range` – the distance to whatever reflected the pulse, in metres;
- `c` – the speed of light, 299,792,458 m/s; this number is exact, because the metre itself is defined through it [4];
- `t` – the time from the pulse leaving to its return, in seconds.

The division by two is that very 'there and back'. If we forget it, everything comes out twice as far, and this is the most common mistake in such calculations.

One distance is not enough; we need a point with coordinates. Here LiDAR is no longer like a rangefinder but like a total station set up on a station: from a station with known coordinates, knowing the direction and the distance, we get the coordinates of a point. This is the direct geodetic problem. In LiDAR the station flies, so the aircraft carries three instruments: the laser, a scanner that sweeps the beam, and a special receiver of satellite signals [1]. The GNSS receiver tells us where the aircraft is. The inertial measurement unit, IMU, tells us how the aircraft is tilted. The scanner knows at what angle each pulse went out. Together with the range and the calibration data, this gives a point cloud: each point has coordinates on the ground and a height [1].

The scanner sweeps the beam across the direction of flight, to the right and to the left, while the aircraft flies forward. So on each pass a ribbon of points is left under the aircraft – a flight strip. To survey a large area, the aircraft flies many parallel strips.

## What happens to a pulse in the forest

A pulse is not a thin line but a spot of light. On its way to the ground it may meet first the top of a crown, then a lower branch, then the ground in a gap between the leaves. Part of the light comes back from each such surface. So one pulse can give not one point but several: as many returns as there are reflecting surfaces in its path [2]. Modern instruments record up to five returns from a single pulse [3].

The first return usually comes from the highest object in the path, which in a forest is the top of the crown [3]. The last often comes from the ground, but not always. If the pulse hit a thick branch and went no further, its last return is from the branch, not from the ground [2]. And in a very dense forest the pulse may not reach the ground at all. A simple check from a LiDAR course: if no sky can be seen through the crown, the laser will most likely not get to the ground either [3].

This is why LiDAR sees the forest differently from a photograph. An aerial photograph shows only what is on top: the crowns. Where the ground lies beneath them, the image cannot say. In the same forest LiDAR gets points both from the tops of the crowns and from the ground in the gaps. And since we have both, we can calculate the height of the forest.

The figure shows it all together: the aircraft, the strip and one pulse that gives three returns – from the top of the crown, from a branch and from the ground.

```{figure} ../../images/ch01-02-lidar-pulse-forest.svg
:alt: One laser pulse in a forest on a slope – flight strip, three returns, canopy height

One laser pulse in a forest on a slope – flight strip, three returns, canopy height
```

## From point cloud to forest growth

A point cloud is millions of points with coordinates and height, and by itself it does not yet answer our question. The answer comes in three moves.

First, the points that fell on the ground are picked out of the cloud, and from them a surface of the ground is built – a terrain model. Then a surface of the top of the forest is built from the highest points. The difference between these two surfaces at each place is the canopy height, that is, how far the top of the forest rises above the ground (in the figure this is the black arrow). The slope does not get in the way: we subtract the ground under each tree, not one height for all of them.

Now we take two surveys of the same place, made years apart. We calculate the canopy height from each and subtract one from the other. The difference divided by the number of years is the growth rate, that same `rate` from the previous lesson, only now it is not one number for the province but a number of its own for each patch of forest. In one line, this is the whole idea of our tool.

```{figure} ../../images/ch01-02-growth-two-surveys.svg
:alt: Canopy height is the top of the forest minus the ground at each place; growth is the difference in canopy height between two surveys divided by the years

Canopy height is the top of the forest minus the ground at each place; growth is the difference in canopy height between two surveys divided by the years
```

Both halves of this idea rest on assumptions, and it is worth naming them straight away. The canopy height is right only if the pulses hit the very tops of the trees. If there are few points, the laser often hits the crown from the side, and the tree in the cloud comes out lower than it really is. We wrote about this in the prologue, when we said that the old survey is much sparser than the new one. And the terrain model is right only if enough pulses reached the ground, and in dense forest it has to be filled in here and there. Both of these questions will stay with us through the whole book.

And a word about what LiDAR cannot do. It will not tell us whether a tree is beech or oak: it measures distances, not species. It will not tell us why a tree grew. And the instrument itself has an accuracy: every distance and every coordinate is measured with an error. How large it is in our surveys we will find out in due course.

## Did you know

Light travels about 30 centimetres in a nanosecond. For LiDAR to know a distance to the centimetre, the return time of the pulse has to be measured to about 67 picoseconds: 2 × 0.01 / 299,792,458 ≈ 6.7 · 10⁻¹¹ s. In that time light covers two centimetres, there and back. An instrument that makes such measurements tens of thousands of times every second, and on a flying aircraft at that, is serious work for its clocks and electronics.

## Programmer's secrets

- **Divide by two.** In the range formula the path is double. Whenever something is calculated 'from time of flight', the first thing we check is whether the 'there and back' has been taken into account.
- **Units in the name.** LiDAR time is convenient to measure in nanoseconds, while the formula expects seconds. If the name carries the unit (`t_ns`, `range_m`), the conversion will not get lost.
- **Exact constants, exactly.** In code we write the speed of light in full, `299_792_458` (Python allows underscores to make numbers easier to read), and not '3e8': the difference is about 0.7 thousandths (0.07%), and over a distance of a kilometre that is 70 centimetres.

## New terms

| Term | What it is |
|---|---|
| LiDAR | laser survey: the instrument sends out pulses of light and measures distance from the time they take to return |
| pulse | a short flash of the laser |
| range | the distance from the instrument to whatever reflected the pulse |
| time of flight | the time from the pulse leaving to the return coming back |
| GNSS | satellite positioning systems (GPS and others) |
| IMU | inertial measurement unit: measures the tilts and turns of the aircraft |
| flight strip | a ribbon of points surveyed in one pass of the aircraft |
| return | the part of a pulse that came back from one surface; the first is usually the top of the crown, the last is often the ground |
| footprint | the spot of light a pulse makes on a surface |
| point cloud | a set of points with coordinates and height |
| digital terrain model (DTM) | a surface of the ground built from ground points |
| canopy height | how far the top of the forest rises above the ground at a given place |

## If something goes wrong

- **The division by two is forgotten.** The distance comes out twice the real one.
- **Nanoseconds are put in as seconds.** An error of a billion times; it shows at once if we estimate the order of magnitude.
- **The last return is taken for the ground.** Most often it is, but if the pulse got stuck in a dense crown or hit a branch, the last return is not the ground.
- **The height of a point is taken for the height of a tree.** The height of a point is measured from sea level, not from the ground. The height of a tree is the difference between its top and the ground beneath it.

## Your data

- **Your own forest.** Stand in your forest and look up. Can you see the sky through the crowns? Where you cannot, the laser also has trouble reaching the ground, and the terrain model there will be filled in.
- **Your own area.** Think whether you have a place where the forest grows on a slope. On which slope is it most important to calculate the difference 'top of forest minus ground' for each tree separately, rather than with one ground height for the whole area?

## Three questions to think about

1. Why does LiDAR see the ground under the forest, while an aerial photograph does not?

::::{dropdown} Answer
A photograph records only the light reflected from above, that is, the crowns. LiDAR measures the distance to every surface from which part of a pulse came back. Some pulses pass through the gaps between the leaves and are reflected from the ground, so the cloud contains points both from the tops of the crowns and from the ground.
::::

2. One pulse gave three returns. Why is the last of them not always the ground?

::::{dropdown} Answer
Because the pulse may not have reached the ground: it may have hit a thick branch or lost all its light in a dense crown. Then the last return came from a branch or from foliage. That is why ground points are selected by special processing, rather than simply taking the last return of each pulse.
::::

3. How do we get the growth rate of the forest from two laser surveys of the same place, and what can distort it?

::::{dropdown} Answer
From each survey we build a surface of the ground and a surface of the top of the forest; their difference is the canopy height. We subtract the canopy height of the old survey from that of the new one and divide by the number of years. The result can be distorted because in a sparse survey the laser misses the treetops and the trees come out lower than they really are, and because in dense forest there are few ground points. On top of that, each survey has its own measurement error.
::::

## Three exercises

1. A made-up example: an aircraft flies 1,000 m above the ground, and the pulse goes straight down. After how many microseconds will the return from the ground come back? And how wrong will the range be if the instrument's clock is off by one nanosecond?

::::{dropdown} Answer

```
t = 2 * range / c = 2 * 1000 / 299792458 = 6.67e-6 s = 6.67 µs
range_error = c * dt / 2 = 299792458 * 1e-9 / 2 = 0.15 m
```

The return will come back after 6.67 microseconds. One nanosecond of clock error means 15 centimetres of range error.
::::

2. The regulation requires 4.30 m between the conductor of a 400 kV line and a tree. In how many years would beech at the elevation of the pass, gaining 0.104 m/year, cover this whole distance?

::::{dropdown} Answer

```
years = 4.30 / 0.104 = 41.3
```

About forty-one years. This is not a deadline for a span but an order of magnitude: the table describes forest, not regrowth in the corridor.
::::

3. Beech in the 1,201–1,400 m belt: shaded slope – 615 trees, 0.122 m/year; sunny slope – 155 trees, 0.029 m/year. Calculate the weighted mean of these two groups.

::::{dropdown} Answer

```
rate = (615 * 0.122 + 155 * 0.029) / (615 + 155)
     = (75.03 + 4.50) / 770 = 0.103
```

0.103 m/year: almost the same as on the shaded slope, because there are four times as many trees there.
::::

## Notes and sources

1. NOAA, National Ocean Service. What is LIDAR? https://oceanservice.noaa.gov/facts/lidar.html – 2 December 2026.
2. Esri. What is lidar data? – ArcGIS Pro, section on LAS datasets. https://doc.esri.com/en/arcgis-pro/latest/help/data/las-dataset/what-is-lidar-.html – 2 December 2026.
3. Cal Poly Humboldt, course GSP 216. Lidar data. https://gsp.humboldt.edu/olm/Courses/GSP_216/lessons/lidar/data.html – 2 December 2026.
4. BIPM. The International System of Units (SI), 9th edition, 2019: definition of the metre through the speed of light, c = 299,792,458 m/s. https://www.bipm.org/en/publications/si-brochure – 2 December 2026.
5. MITECO. Cuarto Inventario Forestal Nacional, Principado de Asturias, table 926, file `33-926.xls`, beech – code 071; our calculation, 1 December 2026. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html
6. Real Decreto 223/2008, ITC-LAT 07, sections 5.2 (table 15) and 5.12.1; official consolidated text BOE-A-2008-5269: https://www.boe.es/eli/es/rd/2008/02/15/223/con – 2 December 2026. Explanations – Guía técnica de aplicación ITC-LAT 07, Ministerio de Industria, abril 2019, revisión 2: https://industria.gob.es/Calidad-Industrial/seguridadindustrial/instalacionesindustriales/lineas-alta-tension/Paginas/lineas-alta-tension.aspx
