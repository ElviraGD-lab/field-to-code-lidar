---
title: "What do we know about each survey strip?"
site:
  hide_footer_links: true
---

## Where we left off

Over our 8 by 8 km square at Puerto de Pajares there are six PNOA surveys, two in each coverage: an Asturian one and a León one. All 186 tiles of these surveys are on the disk, sorted into three folders: `pnoa_cov1`, `pnoa_cov2`, `pnoa_cov3`. The square is defined in the ETRS89 / UTM zone 30N system (EPSG:25830): X from 270,000 to 278,000 m, Y from 4,759,000 to 4,767,000 m. Ground elevations in it range from 704 to 2,029 m.

We already know the survey dates over the square, except one: for the second coverage of Asturias the flight date is not recorded. The first step of the solution plan is the strip passport: for each strip, the date, season and instrument. From the studies we read we know one more thing: an old sparse survey underestimates tree height more than a new one does. So we need to know not only when the survey was flown but also how dense it is.

## What we want to know

A cloud tile is a square on the map, but the aircraft surveys in strips. A strip is a ribbon of points from one pass, and each one has its own day, its own flying height and its own instrument. CNIG publishes all of this together with the clouds, as strip tables.

In this lesson we download these tables for our six surveys and work out what is recorded in them and in which units. Then from these numbers we calculate two things the tables do not contain: how wide each strip is on the ground and how many points per square metre it gives. Along the way it will become clear which strips touch our square and what the tables do not contain at all.

By the end of the lesson we will have the passport of the six surveys – one row per survey.

## Where the strip information lives

On the page of each coverage in the CNIG download centre there is a menu of auxiliary content. It holds three archives: the technical specifications, «Calibraciones y fechas» (calibrations and dates) and the documentation with the file `LEEME.txt` [1], [2], [3]. We have already read the technical specifications when we dealt with accuracy. Now we need the middle archive, one for each coverage:

| Coverage | Archive | Size |
|---|---|---|
| 1st | `Calibraciones_y_fechas_LIDAR_1_cobertura.zip` [4] | 45 MB |
| 2nd | `Calibraciones_y_fechas_LIDAR_2_cobertura.zip` [5] | 768 MB |
| 3rd | `Calibraciones_y_fechas_LIDAR_3_cobertura.zip` [6] | 196 MB |

The archive is downloaded simply by clicking the menu item. No registration is needed: it is a single file, not a basket of tiles. The second archive is large because it holds all the lots of the second coverage for the whole of Spain. We unpack each archive into a folder with the same name.

```{figure} ../../images/ch02-03-cnig-auxiliary-menu.png
:alt: The first-coverage page in the CNIG download centre, with the auxiliary content menu open and its three items

The first-coverage page in the CNIG download centre, with the auxiliary content menu open and its three items
```

Inside the archives there are folders by lot. We need six of them:

| Survey | Folder inside the archive | Strip table | Scanner calibration reports |
|---|---|---|---|
| Asturias, 1st | `2012_Asturias/` | `2012_ASTURIAS_info-pasadas` | none |
| León, 1st | `2010_CyL_NW/` | `2010_CyL_NW_info-pasadas` | `SN048_ALS50_Calibration_Report_290410.pdf`, `SN073_ALS50_Calibration_Report_290410.pdf` |
| Asturias, 2nd | `Calibraciones_y_fechas_LIDAR_2C/2021_ASTURIAS-2020/` | `VL_graf_plan_AST_tray` | `VL_cal-sen_AST_optech_prime_feb_2020.pdf`, `VL_cal-sen_AST_optech_T2000_dic_2020.pdf` |
| León, 2nd | `Calibraciones_y_fechas_LIDAR_2C/CYL/2021_CyL_NW/` | `VL_graf_real_CYL-NW_tray` | `VL_cal-sen_CYL-NW_optech_T2000_dic_2020.pdf` |
| Asturias, 3rd | `Calibraciones_y_fechas/2024_ASTURIAS/` | `etrs89_utm29n_PNOA_2024_GAL-AST_Lineas_VLC_Ejecutado` | four reports for scanners 5060463 and 5060489, January 2023 – April 2025 |
| León, 3rd | `Calibraciones_y_fechas/2025_CASTILLA Y LEON/` | `VL_graf_real_CYL_tray` | `VL_cal-sen_CYL_5060466 - July 2024.pdf`, `VL_cal-sen_CYL_5060503 - July 2024.pdf` |

In the second and third coverages the tables lie deeper, in the subfolder `03_TRAYECTORIAS`, and the reports in `01_CALIBRACIONES`.

Each strip table is a shapefile: several files with the same name and different extensions. The `.shp` holds the lines, one per strip: this is the strip axis, the aircraft's path over the ground. The `.dbf` holds the table, one row per strip. The other files are auxiliary, for example `.prj` with the coordinate system. The `.dbf` table opens in any GIS program, but the lines cannot be seen without such a program. We have not got to GIS yet. So we copied the rows of all the strips that touch our square into an ordinary table, `pajares_strips.csv` [7]. It opens in any spreadsheet program, and each row says which archive and which file it was taken from.

```{figure} ../../images/ch02-03-strips-table.png
:alt: The file pajares_strips.csv in a spreadsheet program – the first rows, the Asturias 2012 and León 2010 surveys, with the columns height_m, fov_deg, prf_khz, speed and source

The file pajares_strips.csv in a spreadsheet program – the first rows, the Asturias 2012 and León 2010 surveys, with the columns height_m, fov_deg, prf_khz, speed and source
```

## What is recorded about a strip

The six tables were made by six different contractors, and each has its own column names. But the meaning is almost always the same, and once we have understood it, we can read the passport of any PNOA survey.

**Strip number.** A strip almost always has several designations. In the Asturias 2012 table, strip 71 is also called `071_120716_172818`: the number, the date 16 July 2012 and the start time 17:28:18. In León 2025 a strip is recorded as both `1181_20250926_111722` and `01181_20250926_111722`. It is one and the same strip; different fields are simply kept by different people. In the clouds themselves each point also has a strip number recorded. Which of these numbers is stored there we will see when we open a cloud file.

**Date.** The fields are called `Fecha`, `VOLADO`, `FECHA_AAM`, but they are written the same way: year, month and day run together, for example `20250926`. We found one exception: the plan of the second coverage of Asturias has no date at all. We will come back to it.

**Aircraft and scanner.** The aircraft is recorded by type (`C-421`) or by registration (`EC-ERS`, `F-HVEY`). The scanner is sometimes recorded in great detail. In the León 2010 table it is called `ALS_50_073_290410`: a Leica ALS50 instrument with serial number 073, calibrated on 29 April 2010. The calibration report with this number and date lies next to it, in the same folder. Calibration is a check of the instrument over a test field with known points: how far the scanner is rotated relative to the inertial measurement unit and how far it sits from the GNSS antenna. Without these numbers the points would not fall in their proper places. For our six surveys one thing matters: which instrument, with which calibration, flew each strip.

**Flying height.** It is called `Ho_media`, `HO`, `ALTITUD_ME`. This is the height of the aircraft above sea level, not above the ground. The Asturias 2012 table has two height fields at once, `Ho_media` and `he_media`, and over our square the second is 56.1–56.5 m greater than the first. A surveyor knows this difference. `Ho` is the orthometric height, from sea level, and `he` is the ellipsoidal height, from the ellipsoid in which GNSS works. The difference between them is the height of the geoid above the ellipsoid, `N = h − H` [8]. The other tables do not say which height is recorded. For our calculations this is small: 56 m is about 4% of the height above the ground for Asturias 2012 (1,382 m, calculated below) and 2–3% for the other surveys, which flew higher. The strip width and the density would be off by the same percentage.

```{figure} ../../images/ch02-03-heights-geoid.svg
:alt: Two heights of one aircraft – the ellipsoidal height `he`, from the ellipsoid, and the orthometric height `Ho`, from the geoid, which is close to sea level; between the ellipsoid and the geoid over our square there are about 56 m

Two heights of one aircraft – the ellipsoidal height `he`, from the ellipsoid, and the orthometric height `Ho`, from the geoid, which is close to sea level; between the ellipsoid and the geoid over our square there are about 56 m
```

**Field of view (FOV).** The scanner swings the beam across the direction of flight, from edge to edge. The angle between the outermost positions of the beam is the field of view. In the tables it ranges from 26° for León 2010 to 60° for Asturias 2012.

**Pulse repetition frequency (PRF)** – how many pulses per second the laser sends out. Here the tables differ the most, and one and the same quantity is written in four ways: `70 Khz` as text, `68200` (hertz), `700` (kilohertz) and `1100000` (hertz again). We tell them apart by size: a number larger than a few thousand is in hertz. In our table all the values are converted to kilohertz. Next to it stands the mirror scan frequency (`scan_hz`) – how many times a second the beam goes from edge to edge.

**Speed.** Only one table states its units: `120 kts`, 120 knots. The others have bare numbers: 150, 159.4, 120. We can check that these are knots too from the table itself. For strip 171 of León 2021, the start and end of the axis and the start and end times are recorded. The 89,885 m axis was flown in 1,091.7 s, which is 82.34 m/s. A knot is a nautical mile per hour, 1852/3600 m/s [9], so 82.34 m/s is 160.0 knots. The table says `160.0`. So these are knots.

**Overlap** – by what percentage neighbouring strips run over each other. It is recorded only in the second and third coverages: 15–18%.

## A strip is a ribbon, not a line

The line in the shapefile is the axis, the aircraft's path. But the points fall on a ribbon around the axis. The width of this ribbon is set by two numbers: the height above the ground and the field of view.

The figure below shows a strip in cross-section, across the direction of flight: the aircraft flies away from us, 'into the page'. It flies at a height `h_agl` above the ground (height above ground level). The beam swings away from the vertical by half the field of view, `fov/2`, to each side, and on the ground it moves away from the axis to the right and to the left. The table does not give the aircraft's height above the ground: it records the height above sea level, `h_asl`, and from that we have to subtract the ground elevation, `z_ground`.

```{figure} ../../images/ch02-03-strip-cross-section.svg
:alt: A strip in cross-section across the direction of flight – the aircraft, the strip axis beneath it, the height above ground `h_agl`, the half fields of view `fov/2`, the strip width on the ground `swath`; on the left, the height above sea level `h_asl` and the ground elevation `z_ground`

A strip in cross-section across the direction of flight – the aircraft, the strip axis beneath it, the height above ground `h_agl`, the half fields of view `fov/2`, the strip width on the ground `swath`; on the left, the height above sea level `h_asl` and the ground elevation `z_ground`
```

A beam swung out by `fov/2` moves away from the axis by `h_agl · tan(fov / 2)` – this is a leg of the right-angled triangle in the figure. The same again on the other side. The full width of the ribbon:

```
swath = 2 * h_agl * tan(fov / 2)
h_agl = h_asl - z_ground
```

**Data for the calculation**

| Symbol | What it is | Value | Units | Source |
|---|---|---|---|---|
| `h_asl` | flying height above sea level, mean of the 12 Asturias 2012 strips whose axes cross the square | 2,749 | m | `pajares_strips.csv` [7], column `height_m` (field `Ho_media`) |
| `z_ground` | ground elevation: the middle of the square's range, 704–2,029 m | 1,367 | m | elevations of the square from the terrain model |
| `fov` | field of view | 60 | ° | the same table, column `fov_deg` |

```
h_agl = 2749 - 1367 = 1382 m
swath = 2 * 1382 * tan(30°) = 2 * 1382 * 0.5774 = 1596 m
```

A first-coverage strip of Asturias, at the middle of the square's elevations, is about 1.6 km wide.

The formula can be checked against the data of the second coverage of Asturias. For this lot the table has not only the height but also the width: the plan sets a height above ground of 2,000 m (field `BASE_ALT`), a field of view of 48° and a strip width of 1,781 m (field `SWATH`). The formula gives `2 * 2000 * tan(24°) = 1781` m – the same, to the metre.

In the mountains there is one peculiarity. The aircraft holds one height above sea level, while the ground beneath it rises and falls. Over the valley floor, at 704 m, the same Asturias 2012 strip is 2,361 m wide. Over a summit at 2,029 m it is only 831 m. The ribbon narrows over the ridges and widens over the valleys.

```{figure} ../../images/ch02-03-swath-valley-summit.svg
:alt: One and the same Asturias 2012 aircraft at 2,749 m above sea level – over the valley floor (2,045 m above the ground, strip 2,361 m) and over a summit (720 m and 831 m)

One and the same Asturias 2012 aircraft at 2,749 m above sea level – over the valley floor (2,045 m above the ground, strip 2,361 m) and over a summit (720 m and 831 m)
```

## Which strips fall on our square

It follows at once that the strips of our square cannot be counted by their axes alone. An axis may pass a hundred metres from the edge of the square, and the ribbon will still touch it. So we searched for strips like this: we took the axis and widened it into a ribbon with the ground at the lowest elevation in the square, 704 m. That way the ribbon comes out at its widest, and no strip gets lost.

The axes of 45 strips of the six surveys cross the square, and the ribbons of another 11 touch it. That is 56 strips in all, and they are all in the table [7]: the column `axis_crosses_frame` shows whether the axis crosses the square, and `axis_distance_m` how many metres away from it the axis lies.

The figure shows this for the 2010 León survey, drawn from the real axis coordinates in its table.

```{figure} ../../images/ch02-03-strips-over-frame.svg
:alt: The strips of the León 2010 survey over our square, seen from above – the axes of strips 44–52 of 26 October 2010 and their ribbons, and the cross strip TR-09 of 20 October 2010; in the north-west corner of the square there is not a single axis

The strips of the León 2010 survey over our square, seen from above – the axes of strips 44–52 of 26 October 2010 and their ribbons, and the cross strip TR-09 of 20 October 2010; in the north-west corner of the square there is not a single axis
```

These 11 strips added no new dates, except one. Strip `TR-09` is a cross strip: it was flown not from west to east like the others but from north to south, and on 20 October, not the 26th. Its axis passes 681 m west of the square. If the ground beneath it is at 704 m, the ribbon reaches 150 m into the square. If it is at 1,367 m, only 2 m.

The figure also shows something we did not expect. The axes of strips 44–48 begin only at X ≈ 272,200, two kilometres east of the edge of the square. The north-west corner, roughly 2 by 4 km, is crossed by no axis of this survey, and the ribbons reach it only with their edges. Whether this corner has points, and from which day, cannot be told from the strip table. This is the first thing we will check when we open the clouds: if the corner turns out to be empty or flown on another day, León 2010 will need rules of its own there.

## How many points per square metre

Now the second quantity the tables do not contain: density. We look at the strip from above and take one second of flight. In that second the aircraft covers `speed` metres, and the ribbon covers a rectangle of length `speed` and width `swath`. In the same second the laser sends out `prf` pulses, and the mirror lays them out in a zigzag across the ribbon. Each pulse gives at least one return, the first.

```{figure} ../../images/ch02-03-density-one-second.svg
:alt: One second of flight, seen from above – a rectangle of length `speed × 1 s` and width `swath`, with the scan zigzag and the pulse points inside; not to scale

One second of flight, seen from above – a rectangle of length `speed × 1 s` and width `swath`, with the scan zigzag and the pulse points inside; not to scale
```

So the number of first returns per square metre is:

```
density = prf / (speed * swath)
```

This is exactly how the PNOA technical specifications define density. The 2012 specifications speak of 0.5 first-return points per square metre within a single strip, without the points from the overlap of neighbouring strips [10].

**Data for the calculation**

| Symbol | What it is | Value | Units | Source |
|---|---|---|---|---|
| `prf` | pulse repetition frequency | 70,000 | 1/s | `pajares_strips.csv` [7], column `prf_khz` (70 kHz) |
| `speed` | aircraft speed: 120 knots × 1852/3600 | 61.73 | m/s | the same table, column `speed`; knot [9] |
| `swath` | strip width at the middle elevation, calculated above | 1,596 | m | calculation above |

```
density = 70000 / (61.73 * 1596) = 0.71 points/m2
```

The requirement for this survey is 0.5 points/m² [10], [11]; our calculation gives 0.71. There is a second check too. The specifications translate 0.5 points/m² into a point spacing of no more than 1.41 m [10]: that is `1 / sqrt(0.5)`. We get `1 / sqrt(0.71) = 1.19` m, also within the limit.

This calculation is rough, and that has to be remembered. It does not take into account the overlap of neighbouring strips, where there are more points. It assumes that every pulse gets there and back. And a single strip in the mountains is not uniform: for Asturias 2012 we get 0.48 points/m² over the valley and 1.36 over a summit. But to compare the surveys with one another, this accuracy is enough.

There is also one real uncertainty. The 2012 specifications allow a planned field of view of no more than 50° effective [10], yet the Asturias 2012 table says 60°. Either the field holds the scanner's full angle while it worked at 50°, or the survey was flown wider. At 50° the strip at the middle elevation would be 1,289 m wide, and the density 0.88 points/m². Which angle was really used the points themselves will show: each of them records the angle at which the beam went out.

## What the tables do not have

**The dates of the second coverage of Asturias.** The archive of this lot holds only planned lines: the file name says `plan`, not `real` as for the neighbouring León lot. A plan is how they intended to fly, not a record of how they flew. It has no date, no aircraft and no scanner, and there are two calibration reports: for two different Optech instruments, February and December 2020. Which of them surveyed our square cannot be found from the archive. The flight date remains unknown. We will look for it in the points themselves: each point records its GNSS time.

**A calibration report for Asturias 2012.** Besides the table, the lot folder holds only `zon_AST-CANT.pdf`. The scanner is recorded as `LiteMapper6800`, with no serial number, and we have nothing to check its calibration against.

**The real trajectory.** The tables have the strip axis, the height and the speed, but not what the aircraft itself recorded: its position and tilts second by second. PNOA does not publish this trajectory. The passport does not need it, but it means we cannot recompute the points from scratch. If something in a survey turns out to be shifted, it will have to be corrected from the clouds themselves.

## The passport of the six surveys

We bring everything together in one table. The height above sea level is the mean over the strips whose axes cross the square. Width and density are calculated for the ground at the middle elevation, 1,367 m, as above.

| Survey | Dates over the square | Aircraft | Scanner | Flying height, m | Field of view | Frequency, kHz | Speed, knots | Strip width, m | Calculated density, points/m² | Density required for the lot [11]–[13] |
|---|---|---|---|---|---|---|---|---|---|---|
| Asturias 2012 | 16–17 July 2012, one strip 26 August 2012 | Azt | LiteMapper6800 | 2,749 | 60° | 70 | 120 | 1,596 | 0.71 | 0.5 |
| León 2010 | 26 October 2010; north-west corner unclear | C-421 | Leica ALS50 no. 073, calibrated 29 April 2010 | 4,845 and 4,300 | 26° and 36° | 68.2 and 79 | 150 | 1,606 and 1,906 | 0.55 and 0.54 | 0.5 |
| Asturias 2020–21 | not recorded (plan only) | — | Optech, one of two | plan: 2,000 above ground | 48° | 200 | — | 1,781 (plan) | 1.36 (plan) | 1 |
| León 2021 | 19 July 2021, one strip 7 October 2021 | EC-ERS | Optech Galaxy T2000, calibrated December 2020 | 4,410 | 50° | 700 | about 159 | 2,838 | 3.0 | 2 |
| Asturias 2024 | 19 August 2024, two strips 3 August 2025 | F-HVEY | Optech Galaxy T2000 no. 5060463 | 3,655 | 42° | 500 and 600 | 120 | 1,757 | 4.6 and 5.5 | 5 |
| León 2025 | 26 and 30 September 2025 | EC-ERS | Optech Galaxy T2000 no. 5060503, calibrated July 2024 | 3,790 | 36.5° | 900 | about 159 | 1,598 | 6.9 | 5 |

León 2010 and Asturias 2024 have two values each: some strips were flown with one set of settings, some with another. The speed of León 2021 and 2025 varies in the tables from strip to strip, 150–165 knots. For both surveys we took 159 knots: that is what comes out from the axis length and time for the strips we checked.

For Asturias 2020–21 the width and the density come from the plan, fields `SWATH` and `AVR_PD`. The plan gives no speed, so we cannot calculate the density ourselves. If the plan calculated it with the same formula, 1.36 points/m² at 200 kHz and a width of 1,781 m mean a speed of 82.6 m/s, about 160 knots – almost the same as the León surveys of 2021 and 2025. For now this is a guess; we will check it against the points.

What matters most in this table for our project is the last two columns. From the old surveys to the new ones, density has grown about tenfold: 0.5–0.7 points/m² in the first coverage and 5–7 in the third. This is the very difference that can make the old survey underestimate tree height. Now we know it in numbers for each of the six surveys. How well these numbers agree with the real points we will check when we open the clouds.

## Did you know

The speed in a table is not always the speed that was flown. For strip 71 of Asturias 2012, the 22,491 m axis was flown in 402.6 s. That is 55.87 m/s, or 108.6 knots, while the table says '120 kts'. For strip 80 of the same survey we get 110.4 knots. And for León 2021 the calculation from time matched the table to a tenth of a knot. It looks as though the 2012 Asturian table was given the planned speed, one for all strips, and the 2021 León table the real one. For density this matters: at 109 knots instead of 120, the calculated density of Asturias 2012 rises from 0.71 to 0.78 points/m².

## Programmer's secrets

- **A column name is not a promise.** `DEM_ALT` in the Asturias plan sounds like 'terrain model height', but it is the aircraft's height above sea level. The height above ground is recorded as `BASE_ALT`. Check the meaning of a field against other fields in the same row: the width of 1,781 m matched only a height of 2,000 m above the ground.
- **Units by size and by recalculation.** If there are no units, look in the same table for a second way to calculate the quantity: speed from the axis length and time, frequency from the order of the number.
- **Keep the original names.** Our table has a `source` column: the archive and the path to the file each row was taken from. Six months from now, any number can be traced back to where it came from in a minute.
- **Search for the ribbon with a margin.** When it is unclear whether a strip touches the area, take the lowest ground: the ribbon comes out wider, and an extra strip in the list is better than a lost one.

## New terms

| Term | What it is |
|---|---|
| strip table | a CNIG shapefile: the axis of each strip and a row with its date, aircraft, scanner and settings |
| strip axis | the aircraft's path over the ground; the line in the strip table |
| swath width (swath) | the width of the ribbon of points on the ground: `2 * h_agl * tan(fov / 2)` |
| field of view (FOV) | the angle between the outermost positions of the beam across the direction of flight |
| pulse repetition frequency (PRF) | how many pulses per second the laser sends out |
| scan frequency | how many times a second the beam goes from one edge of the strip to the other |
| height above ground (`h_agl`) | the aircraft's height above the ground beneath it: height above sea level minus ground elevation |
| point density | the number of first-return points per square metre in a single strip |
| scanner calibration | a check of the instrument over a test field: the rotations and offsets of the scanner relative to the inertial measurement unit and the GNSS antenna |
| geoid height (`N`) | the difference between ellipsoidal and orthometric heights, `N = h − H` |
| knot | a nautical mile per hour, 1852/3600 m/s |

## If something goes wrong

- **Strips are selected by the axis only.** Then the strips that touch the edge of the square with their ribbon are lost. We have 11 such strips out of 56, and one of them was flown on another day.
- **The frequency is taken without units.** 68200 and 700 in different tables are 68.2 and 700 kHz. If 68200 is taken as kilohertz, the density comes out a thousand times larger.
- **The height above sea level is taken for the height above the ground.** Then the strip width of Asturias 2012 would come out at 3,174 m instead of 1,596, and the density half as large.
- **Coordinates in the wrong UTM zone.** The Asturias 2024 table is recorded in zone 29: this shows in `utm29n` in the file name and in the field `HUSO`. In the Asturias 2012 table, strips that cross the zone boundary have their start recorded in one zone and their end in another (fields `Huso_Inici` and `Huso_Final`). Before comparing with our square, we convert everything to zone 30.
- **A plan is taken for a completed flight.** A file with `plan` in its name is an intention, not a record. Dates and instruments cannot be taken from it.

## Your data

- **Your own strips.** On the page of your coverage, download the calibrations and dates archive, find the folder of your lot and write down, for the strips over your area, the date, scanner, height, field of view, frequency and speed.
- **Your own units.** Check the speed of at least one strip from the axis length and time, if the table has them.
- **Your own density.** Calculate the strip width and density for the lowest and the highest point of your area, and compare them with the density the lot requires.

## Three questions to think about

1. The aircraft holds one height above sea level. Why are there more points per square metre over a summit than over a valley?

::::{dropdown} Answer
Over a summit the aircraft is closer to the ground, `h_agl` is smaller, and the ribbon is narrower. In the same second the same number of pulses falls on a smaller area. For Asturias 2012 this is 1.36 points/m² over the summit at 2,029 m and 0.48 over the valley floor at 704 m.
::::

2. Why did we search for the strips touching our square by the ribbon rather than by the axis, and what did that change?

::::{dropdown} Answer
The points lie not on the axis but on a ribbon one and a half to three kilometres wide. The axis may pass beside the square while the ribbon touches it. By axes we found 45 strips, by ribbons another 11. Among them is the cross strip `TR-09` of 20 October 2010, that is, another day of the León 2010 survey, even though its ribbon touches at most the very edge of the square.
::::

3. Why do we know neither the date nor the scanner for the second coverage of Asturias, even though this lot has a table?

::::{dropdown} Answer
The archive holds only the plan – how they intended to fly. The plan has no date, no aircraft and no instrument. There are two calibration reports, for two scanners, and which one surveyed our square cannot be found from the archive.
::::

## Three exercises

1. Strip `1221_20250930_103910` of the León 2025 survey: flying height 3,850.555 m, field of view 36.5°, frequency 900 kHz, speed in the table 149.7 knots. The ground beneath it is at 1,500 m. Calculate the strip width and the density.

::::{dropdown} Answer

```
h_agl   = 3850.555 - 1500 = 2350.6 m
swath   = 2 * 2350.6 * tan(18.25°) = 2 * 2350.6 * 0.3297 = 1550 m
speed   = 149.7 * 1852 / 3600 = 77.01 m/s
density = 900000 / (77.01 * 1550) = 7.54 points/m2
```

About 7.5 points/m², more than the required 5. If we take the speed from the axis length and time of the same strip, 96,615 m in 1,178.1 s, that is 159.4 knots, and the density comes out at 7.08 points/m².
::::

2. The axis of one of the strips passes through the point X = 273,500, Y = 4,761,200 (EPSG:25830). Which first- and third-coverage tiles does this point fall in (only the corner in the tile name)?

::::{dropdown} Answer

```
2 km: x_km = floor(273500 / 2000) * 2 = 136 * 2 = 272
      y_km = ceil(4761200 / 2000) * 2 = 2381 * 2 = 4762
1 km: x_km = floor(273500 / 1000) = 273
      y_km = ceil(4761200 / 1000) = 4762
```

In the first coverage `272-4762`, in the third `273-4762`.
::::

3. In the Asturias 2024 survey, two strips were flown on 3 August 2025 and the rest on 19 August 2024. Beech grows in height by 0.117 m/year on average. How much will it grow between these dates? Can these strips be compared with each other and the growth seen, if the height accuracy of the third coverage is 10 cm?

::::{dropdown} Answer
Between 19 August 2024 and 3 August 2025 there are 349 days, which is 0.955 years. Beech will grow by 0.117 × 0.955 = 0.11 m. That is about the same as the permitted error, 0.10 m. Growth over this year cannot be told from the error, so we treat both dates as one survey. But where the 2025 strips lie, we record their own date in the passport: when the growth rate is calculated over a 12-year interval, a year's difference changes the result by about 8%: one year out of twelve.
::::

## Notes and sources

1. CNIG. Centro de Descargas: LiDAR – 1ª Cobertura (2008–2015), auxiliary content menu. https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura – 8 December 2026.
2. CNIG. Centro de Descargas: LiDAR – 2ª Cobertura (2015–2021), auxiliary content menu. https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura – 8 December 2026.
3. CNIG. Centro de Descargas: LiDAR – 3ª Cobertura (2022–2025), auxiliary content menu. https://centrodedescargas.cnig.es/CentroDescargas/lidar-tercera-cobertura – 8 December 2026.
4. CNIG. Calibraciones y fechas, LiDAR 1ª cobertura: archive of 45,153,537 bytes, updated 3 October 2019; folders `2012_Asturias`, `2010_CyL_NW`. https://centrodedescargas.cnig.es/CentroDescargas/documentos/Calibraciones_y_fechas_LIDAR_1_cobertura.zip – 8 December 2026.
5. CNIG. Calibraciones y fechas, LiDAR 2ª cobertura: archive of 767,804,340 bytes, updated 1 October 2026; folders `2021_ASTURIAS-2020`, `CYL/2021_CyL_NW`. https://centrodedescargas.cnig.es/CentroDescargas/documentos/Calibraciones_y_fechas_LIDAR_2_cobertura.zip – 8 December 2026.
6. CNIG. Calibraciones y fechas, LiDAR 3ª cobertura: archive of 195,929,692 bytes, updated 17 November 2026; folders `2024_ASTURIAS`, `2025_CASTILLA Y LEON`. https://centrodedescargas.cnig.es/CentroDescargas/documentos/Calibraciones_y_fechas_LIDAR_3_cobertura.zip – 8 December 2026.
7. Strip table of the six surveys over the square, copied from the archives [4]–[6]: 56 strips, with the source of each row in the `source` column. Book repository, `code/ch02/pajares_strips.csv`. https://github.com/ElviraGD-lab/field-to-code-lidar/blob/main/code/ch02/pajares_strips.csv – 8 December 2026.
8. Instituto Geográfico Nacional. El nuevo modelo de geoide para España EGM08-REDNAP: the relation `N = h − H`. https://datos-geodesia.ign.es/geoide/EGM08-REDNAP_Spain_IGN.pdf – 8 December 2026.
9. BIPM. The International System of Units (SI), 9th edition, table 8: nautical mile 1852 m, knot 1852/3600 m/s. https://www.bipm.org/documents/20126/41483022/SI-Brochure-9-EN.pdf – 8 December 2026.
10. Instituto Geográfico Nacional. Especificaciones técnicas PNOA 2012, version 120117: sections «Campo de visión transversal (FOV)», «Frecuencia de pulso», «Resolución espacial. Densidad promedio». https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas – 8 December 2026.
11. PNOA, IGN. PNOA-LiDAR: Primera cobertura, table of lots (density of AST and CYL NW). https://pnoa.ign.es/web/portal/pnoa-lidar/primera-cobertura – 8 December 2026.
12. PNOA, IGN. PNOA-LiDAR: Segunda cobertura, table of lots (density of AST and CyL-NW). https://pnoa.ign.es/web/portal/pnoa-lidar/segunda-cobertura – 8 December 2026.
13. PNOA, IGN. PNOA-LiDAR: Tercera cobertura, density 5 points/m². https://pnoa.ign.es/web/portal/pnoa-lidar/tercera-cobertura – 8 December 2026.
