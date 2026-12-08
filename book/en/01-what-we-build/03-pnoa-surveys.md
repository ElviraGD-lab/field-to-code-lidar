---
title: "What is PNOA, and which surveys exist over Puerto de Pajares?"
---

## Where we left off

We know that LiDAR from an aircraft gives a point cloud that contains both the top of the forest and the ground beneath it. The difference gives the canopy height, and two surveys of the same place, years apart, give the growth. So now we need the surveys themselves: real ones, of our place, made in different years. We do not need to fly ourselves: the state has already done it.

## What we want to know

What PNOA is, which laser surveys it has made over Puerto de Pajares and when. And also which area we take, and why exactly all three coverages. By the end of the lesson we will have a table of our surveys: region, coverage, when it was flown and what is already known about each one.

## A national programme

PNOA is the Plan Nacional de Ortofotografía Aérea, Spain's national aerial photography plan [1]. At first it took only photographs from aircraft. In 2009 LiDAR was added to it, and that is how its PNOA-LiDAR part came about [1]. The aim is stated plainly: to obtain three-dimensional information about the whole territory of Spain with airborne LiDAR and to make point clouds and terrain models from it [1]. The programme is run by the Instituto Geográfico Nacional, but the project is a joint one: several ministries and the autonomous communities take part in it [1]. The point clouds and everything made from them are distributed by the Centro de Descargas del CNIG [1].

The key word here is **coverage**. A coverage is one complete flight over the whole country. A country cannot be surveyed in one season, so one coverage stretches over several years. The country is divided into large areas, lots, and each lot is flown in its own time. There have been three coverages. The years in the table run from the first to the last flight, according to the tables of lots [2], [3], [4]:

| Coverage | Years | Density |
|---|---|---|
| 1st | 2008–2016 | 0.5 points/m² |
| 2nd | 2015–2021 | 0.5 to 4 points/m², by lot |
| 3rd | 2021–2026 | 5 points/m² |

On the programme's page the same coverages carry rounder years: 2009–2015, 2015–2021 and 2022–2025 [1]. The tables of lots are more precise. The earliest flight of the first coverage was in April 2008, in Catalunya, and the latest in May 2016, in south-western Andalucía [2]. The third coverage began in Catalunya as early as 2021, and the other communities were flown from June 2023 to March 2026 [4]. When sources disagree, we take the dates of the flights themselves.

The density of the second coverage varies from lot to lot: the programme's page says exactly that it was flown with uneven density, from 0.5 to 4 points per square metre [3]. Over these years the height accuracy improved from 40 cm in the first coverage to 10 cm in the third [1]. What these centimetres mean we will work out when we get to accuracy. Right now something else matters: for one and the same place we have three surveys made with different instruments, years apart. That is exactly what we need to measure growth.

And one caveat that will be useful straight away. 'First coverage, 2008–2016' does not mean that our pass was flown in 2008 or in 2016. These are the years for the whole country. When our particular place was flown has to be looked up by lot, and within the lot by the strips themselves.

## Why there are six surveys over the pass, not three

Puerto de Pajares stands on the border between Asturias and Castilla y León. In PNOA each autonomous community has its own lots, and Asturias and the north-west of Castilla y León were flown separately: in different years, by different contractors, with different instruments. The programme's pages show this for each coverage [2], [3], [4]. So over our area there are not three surveys but six: two in each coverage, one from each side of the pass.

The lot dates are windows, sometimes a year long. When the aircraft flew over our particular area is recorded in the strip tables that CNIG publishes together with the data [5]. We will read them in detail later in the book, but for now we look at what they hold for our place.

| Side | Coverage | Lot survey window [2]–[4] | Over our area [5] | Lot density | In leaf |
|---|---|---|---|---|---|
| Asturias | 1st | May – October 2012 | 16–17 July 2012, one strip on 26 August | 0.5 | yes |
| León | 1st | October – November 2010 | 26 October 2010 | 0.5 | start of leaf fall |
| Asturias | 2nd | November 2020 – July 2021 | date not given in the tables | 1 | unknown |
| León | 2nd | June – October 2021 | 19 July 2021, one strip on 7 October | 2 | yes |
| Asturias | 3rd | May 2024 – February 2026 | 19 August 2024, two strips on 3 August 2025 | 5 | yes |
| León | 3rd | September 2025 – March 2026 | 26 and 30 September 2025 | 5 | yes |

```{figure} ../../images/ch01-03-survey-timeline.svg
:alt: The six surveys over our area: window of the lot and flight dates over the area

The six surveys over our area: window of the lot and flight dates over the area
```

This table already shows where difficulties are waiting for us.

The first is October 2010. At that time beech begins to lose its leaves, and we remember from the previous lesson that in a broadleaved forest the laser sees above all the foliage: the first return comes from it. A forest that has lost some of its leaves looks different to the laser, and it has to be compared with a summer forest carefully.

The second is the second coverage of Asturias. The lot was flown from November 2020 to July 2021, and the date of the flight over our area is not recorded in the tables. If it was flown in winter, the forest is leafless; if in July, it is in leaf, and that matters to us. We will try to find the date from the points themselves once we have learnt to read them. For now we write honestly: unknown.

The third is different instruments. Even within one lot of the second coverage of Asturias, two different scanners are listed [3]. Each instrument sees the forest a little in its own way, and this too will have to be taken into account.

```{figure} ../../images/ch01-03-pnoa-third-coverage-dates.png
:alt: Page of the third PNOA coverage, table of dates by community, with the rows Principado de Asturias and Castilla y León visible

Page of the third PNOA coverage, table of dates by community, with the rows Principado de Asturias and Castilla y León visible
```

## Our area

We work not with the whole of Asturias but with a square of 8 by 8 kilometres around the pass. Its boundaries in coordinates are X from 270,000 to 278,000 m and Y from 4,759,000 to 4,767,000 m, in the ETRS89 / UTM zone 30N system. The system has a short code, EPSG:25830, by which any program recognises it. ETRS89 is the official geodetic system of Spain [7], and the PNOA surveys over our area are in it too.

The square was chosen on several grounds at once. It takes in the saddle of the pass and both sides of the border: the municipality of Lena in Asturias and Villamanín in León. Both 400 kV lines run through it [8]. Elevations in it range from 704 to 2,029 m [6], that is, from the valley floor to the summits, with forest at every elevation where it grows. And it is small enough for all the surveys to fit on one computer – 64 km². We could have taken a larger square, but everything we are here for is already in this one.

## Why all three coverages

Two surveys would be enough for growth: subtract the old height from the new one. Why, then, a third?

Two surveys give one difference, and there is nothing to check it against. If one of the surveys sits a little higher than it should, that error goes entirely into the growth, and we will not notice it. With three surveys we have two differences. If the forest grew steadily, the middle survey should lie on the straight line between the first and the last. If it does not, something is wrong: either the surveys do not agree with one another, or the forest in that place was felled or fell. A surveyor knows this from the triangle: two angles give the third by calculation, whereas three measured angles give a misclosure that shows how far the measurements can be trusted.

```{figure} ../../images/ch01-03-three-surveys-line.svg
:alt: Three surveys and a straight line: if one survey is shifted, the middle point leaves the line; schematic, no real values

Three surveys and a straight line: if one survey is shifted, the middle point leaves the line; schematic, no real values
```

That is why we take all three coverages. The main series is the Asturian one: the 2012 and 2024 surveys were made in summer, in leaf, and there are twelve growing seasons between them. The León series runs alongside it. Comparing the two series on the forest they share is one more check: two independent series of the same forest should give similar growth.

## Did you know

The page of the first coverage shows that the height accuracy requirements changed during the coverage. For the first lots, from Catalunya to the north-west of Castilla y León, it is 0.40 m, and for the later ones, starting with western Galicia, 0.20 m [2]. The boundary ran right across our pass. León was flown in 2010 under the old requirement, Asturias in 2012 under the new one, twice as strict. One and the same coverage, one pass, yet the accuracy differs on either side.

## Programmer's secrets

- **Dates in year-month-day format.** `2010-10-26`, not '26.10.2010': such dates sort correctly as text, and programs read them without errors.
- **Each survey gets a short name.** Region and year: `AST_2012`, `CYL_2010`. Then one survey is always called the same in tables, files and code.
- **We write down where a date comes from.** The lot window and the strip date are different things. Next to each date we note which table it was taken from.

## New terms

| Term | What it is |
|---|---|
| PNOA | Plan Nacional de Ortofotografía Aérea – Spain's national aerial photography plan; PNOA-LiDAR is its laser part |
| coverage (cobertura) | one complete flight over the whole country; it lasts several years |
| lot (lote) | a large area flown under one contract; a lot has its own dates, contractor and instrument |
| CNIG | Centro Nacional de Información Geográfica: distributes PNOA data through its download centre |
| EPSG:25830 | code of the ETRS89 / UTM zone 30N coordinate system |
| survey series | the three surveys of one region over one place: the Asturian and the León series |
| leaf-fall period | the time when broadleaved trees lose their leaves; the laser sees such a forest differently |

## If something goes wrong

- **The coverage years are taken for the survey date.** '2008–2016' are the years for the whole country. The date for our place is looked up by lot and by strip.
- **The lot window is taken for the flight date.** The lot of the second coverage of Asturias was flown over nine months; the aircraft flew over our area on one single day within those months.
- **The two sides of the pass are merged into one series.** The Asturian and León surveys were made in different years and with different instruments. They are not mixed but compared.
- **An unknown date is replaced by a guess.** If there is no date, we write exactly that: 'unknown'. A guess in a data table looks like a fact a month later.

## Your data

- **Your own surveys.** On the pages of the three PNOA coverages, find the lot your area falls into and write down the survey windows for each coverage.
- **Your own border.** If your area lies on the border of two communities, there are twice as many surveys over it. Count how many you have.
- **Your own foliage.** For each survey, note in which month it could have been made, and think about whether the forest was in leaf.

## Three questions to think about

1. Why are there six surveys over Puerto de Pajares, not three?

::::{dropdown} Answer
The pass stands on the border of two autonomous communities, and in PNOA each has its own lots. Asturias and Castilla y León were flown separately in each of the three coverages, so over our area there are two surveys in each coverage.
::::

2. What does the third survey give us, if growth can be calculated from two?

::::{dropdown} Answer
A check. Two surveys give one difference, and an error in one of the surveys cannot be told from growth. With three surveys, the middle one should lie on the straight line between the outer two if the forest grew steadily. If it does not, we see that something is wrong: the surveys disagree or the forest was felled. It is like the misclosure in a triangle with three measured angles.
::::

3. Why are we concerned about the León survey of October 2010 and the second coverage of Asturias?

::::{dropdown} Answer
Both may show the forest without its foliage. In October beech begins to lose its leaves. And for the second coverage of Asturias the date over our area is unknown; the lot was flown from November to July. In a broadleaved forest the laser sees above all the foliage, so it sees a leafless forest differently, and such a survey has to be compared with a summer one carefully.
::::

## Three exercises

1. The density of the first coverage is 0.5 points/m², that of the third 5 points/m². How many points on average fall in a 25 × 25 m square in each coverage, and how many times more are there in the third?

::::{dropdown} Answer

```
area = 25 * 25 = 625 m2
points_cov1 = 0.5 * 625 = 312.5
points_cov3 = 5 * 625 = 3125
ratio = 3125 / 312.5 = 10
```

About three hundred points against three thousand, ten times more. This is the 'old survey is ten times sparser than the new one' from the prologue.
::::

2. A laser pulse came back after 8 microseconds. What distance did it measure?

::::{dropdown} Answer

```
range = c * t / 2 = 299792458 * 8e-6 / 2 = 1199 m
```

About 1,200 m. We divide by two because the light covered this path twice, there and back.
::::

3. Sessile oak in Asturias gains 0.124 m/year [9]. In how many years would it cover the whole distance of 4.30 m that the regulation requires for a 400 kV line?

::::{dropdown} Answer

```
years = 4.30 / 0.124 = 34.7
```

About thirty-five years: a little faster than beech on average in Asturias, which came out at about thirty-seven.
::::

## Notes and sources

1. PNOA, Instituto Geográfico Nacional. PNOA-LiDAR: Presentación. https://pnoa.ign.es/web/portal/pnoa-lidar/presentacion – 8 December 2026.
2. PNOA, IGN. PNOA-LiDAR: Primera cobertura (table of lots: AST, CYL NW). https://pnoa.ign.es/web/portal/pnoa-lidar/primera-cobertura – 8 December 2026.
3. PNOA, IGN. PNOA-LiDAR: Segunda cobertura (table of lots: AST, CyL-NW). https://pnoa.ign.es/web/portal/pnoa-lidar/segunda-cobertura – 8 December 2026.
4. PNOA, IGN. PNOA-LiDAR: Tercera cobertura (table by community: Principado de Asturias, Castilla y León). https://pnoa.ign.es/web/portal/pnoa-lidar/tercera-cobertura – 8 December 2026.
5. Instituto Geográfico Nacional. PNOA-LiDAR, Información auxiliar: strip tables of the 1st, 2nd and 3rd coverages, Asturias and Castilla y León. Centro de Descargas del CNIG: https://centrodedescargas.cnig.es – 1 December 2026. Attribution: the CNIG wording for each coverage, for example `LiDAR-PNOA-cob1 2012 CC-BY 4.0 scne.es`.
6. CNIG, IGN. MDT02, 2nd coverage, sheets MTN25 0078-3 and 0103-1; elevations within the frame X 270,000–278,000, Y 4,759,000–4,767,000 (EPSG:25830); our calculation, 1 December 2026. https://centrodedescargas.cnig.es – «Obra derivada de MDT02-cob2 2015-2021 CC-BY 4.0 scne.es».
7. Real Decreto 1071/2007, de 27 de julio, under which ETRS89 is adopted as the official geodetic system in Spain (BOE-A-2007-15822). https://www.boe.es/buscar/pdf/2007/BOE-A-2007-15822-consolidado.pdf – 2 December 2026.
8. © OpenStreetMap contributors (ODbL): 400 kV lines within the frame. https://www.openstreetmap.org – project data, 4 October 2026.
9. MITECO. Cuarto Inventario Forestal Nacional, Principado de Asturias, table 926, file `33-926.xls`, sessile oak – code 042, weighted mean over 694 trees; our calculation, 2 December 2026. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html
