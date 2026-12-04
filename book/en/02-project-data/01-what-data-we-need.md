---
title: "What data does the project need, and what is each dataset for?"
---

## Where we left off

We know what we want to get: the growth rate of the forest by patch around Puerto de Pajares, with its uncertainty. We know what we measure with: airborne LiDAR, which sees both the top of the forest and the ground beneath it. We know that over our 8 by 8 km square there are six PNOA surveys, three coverages on each side of the pass, and that we take all three. But point clouds alone are not enough to answer the question. Before downloading anything, we work out what else is needed and why.

## What we want to know

Which data the project needs – each dataset for a step of its own, nothing 'just in case'. And what has to be written down about each dataset so that in six months both we and anyone else can find it, get it, read it and use it lawfully. The result of the lesson is a data table. It will go into the `canopy-growth` repository as the file `docs/data.md`.

## From the question to the data

The easiest way is to start not from the data ('what could we download') but from what we are going to calculate. The growth rate in one cell is

```
rate = (h_new - h_old) / years
```

where `h_new` and `h_old` are the canopy height in the new and the old survey, and `years` is how many growing seasons passed between them. We go along this line from left to right and, for each piece of it, ask where it will come from.

**Canopy height.** The point clouds give it: a surface of the ground is built from the ground points, a surface of the forest from the top points, and the difference is the height. So we need the clouds of all six surveys over the frame: three coverages of Asturias and three of Castilla y León. They are distributed by the CNIG download centre [1].

**How many years.** The coverage years will not do: we need the days when the aircraft flew over our area. These come from the strip tables, with the date and instrument of each strip, which CNIG distributes together with the clouds [1].

**Whether the difference can be trusted.** A metre of growth against an error of half a metre is something quite different from a metre against an error of five centimetres. How large an error each survey is allowed to have is written in the PNOA technical specifications for the contractor [2]. These are documents, not data, but without them there is nothing to compare the difference with.

**Where the forest is and what kind.** The rate is needed for forest, not for meadows and roads, and it differs between beech, oak and pine. So we need a forest map: which forest is where, and which species is the main one. In Spain this is the Mapa Forestal de España at 1:25,000, MFE25. It serves as the cartographic basis of the fourth National Forest Inventory [3].

**What growth to expect.** To check ourselves, we need an independent order of magnitude. It comes from the growth tables of the IFN4 forest inventory, which we have already opened for the beech [4].

**Growth or felling.** If the forest was felled or fell between the surveys, the difference will be negative, and it must not be counted as growth. So we need a layer that marks when and where the forest disappeared. For the whole of Europe such a layer is the European Forest Disturbance Atlas, an atlas of forest disturbance from Landsat satellite images [5].

**The ground and the slopes.** The clouds give the ground themselves, but we also need a ready-made terrain model. Against it we check the heights of the clouds, take the slopes from it (on a slope any horizontal error turns into a height error) and divide the forest into elevation belts. This is MDT02 – a terrain model with a 2 m grid from the same CNIG [1].

**Where the answer is needed most.** Our client is whoever is responsible for the lines. So we need the position of the 400 kV lines. It comes from OpenStreetMap, the open map of the world drawn by its contributors [6]. And the regulation itself on distances to trees [7].

That is where the list ends. It does not include, for example, satellite images: they do not give forest height, and for disturbance we already have the atlas made from them. The rule is simple: a dataset goes into the table only if it answers its own piece of our line.

## Four questions for each dataset

Finding the data is half the job. In six months we will need to remember where they came from, which version they are and what we are allowed to do with them. And another person who wants to repeat our work must get exactly the same thing. For this, science has a short list of principles, FAIR [8]. Data should be possible to **find** (*Findable*), to **get** (*Accessible*), to **read** together with other data (*Interoperable*) and to **use again** (*Reusable*). For us this turns into four questions for each dataset:

1. Where it lies and what it is called: a permanent link, version, date.
2. How to get it: whether it is free, whether registration or a key is needed.
3. What format and what coordinate system it is in.
4. What may be done with it: the licence and the compulsory attribution.

The answers to these questions become the columns of our table.

## Licences: what they allow and what they require

Open data does not mean 'without conditions'. The conditions are written in the licence, and our datasets mostly have one of two.

**CC BY 4.0** – for all CNIG data: clouds, strip tables, terrain model [10]. It allows copying, changing and using the data, including in commercial work. There is one condition: credit the author and the licence and indicate what we changed [9]. IGN requires the attribution to be visible, next to the data [10]. The disturbance atlas has the same licence [5].

**ODbL** – for OpenStreetMap [6], and it has a second condition. The attribution '© OpenStreetMap contributors' is always needed, on any map where their data can be seen. And if we changed the data themselves and publish them as a database (for example, a refined position of the towers), that database must also be released under ODbL [11]. An image of the map can be published however we like, but with the attribution. A database made from their database – only under the same licence.

For the inventory tables, MITECO asks for the source to be credited [4]. For the forest map we did not find a licence on its page [3], so in the table we write exactly that: 'check when downloading'. Until we have checked, we do not use it in a publication.

## The project data table

This is the result of the lesson. It will go into the `canopy-growth` repository as the file `docs/data.md`, next to the code. That way anyone who opens the tool will see what it stands on.

| Data | What for | Published by | Where [n] | Format, coordinate system | Licence | Attribution |
|---|---|---|---|---|---|---|
| PNOA-LiDAR point clouds, coverages 1–3, Asturias and Castilla y León | ground and forest height at three dates | IGN, CNIG | [1] | LAZ; ETRS89 / UTM 30N | CC BY 4.0 | `LiDAR-PNOA-cob1 2012 CC-BY 4.0 scne.es` – CNIG wording, one per coverage and year |
| Strip and calibration tables | date and instrument of each strip | IGN, CNIG | [1] | shapefile, PDF | CC BY 4.0 | the same |
| PNOA technical specifications | permitted errors of each survey | IGN | [2] | PDF | CC BY 4.0 | the same |
| MDT02, 2nd coverage | checking heights, slopes, elevation belts | IGN, CNIG | [1] | 2 m raster; ETRS89 / UTM 30N | CC BY 4.0 | «MDT02-cob2 2015-2021 CC-BY 4.0 scne.es» |
| Mapa Forestal de España, MFE25 | where the forest is and which species | MITECO | [3] | map layer | check when downloading | check |
| IFN4 growth tables | expected growth, order-of-magnitude check | MITECO | [4] | Excel tables | credit the source | «Fuente: MITECO, IFN4» |
| European Forest Disturbance Atlas | where the forest disappeared between surveys | Viana-Soto, Senf (TUM) | [5] | 30 m raster; ETRS89-LAEA (EPSG:3035) | CC BY 4.0 | authors, version, DOI |
| 400 kV lines, OpenStreetMap | where the answer is needed most | OSM contributors | [6] | vector layer | ODbL 1.0 | «© OpenStreetMap contributors» |
| ITC-LAT 07 | distance from conductors to trees | BOE | [7] | text of the regulation | official text | link to the BOE |

The coordinate system of the disturbance atlas is a pan-European one, not the one our clouds use. This is exactly the case for which the table has a 'format, coordinate system' column: it is better to notice such a thing before the work than after it.

## Did you know

The MDT02 terrain model, against which we will check the heights of the clouds, was itself made from LiDAR – from the ground points of the second PNOA coverage [1]. So it is not a fully independent check: if the second coverage has an error somewhere, the error sits in the model too. For our task this is no great problem – we are checking for gross failures, such as a whole survey sitting a metre higher. But we need to know that the check is half our own: otherwise it is easy to trust it more than it deserves.

## Programmer's secrets

- **The data table lives next to the code.** Not in a separate 'documents' folder but in the tool's repository: the code and the description of its data change together.
- **What goes into git is not the data but the way to get them.** Clouds weigh gigabytes and are not put in the repository. What goes in is where and how to get them.
- **The licence as a standard code.** Licences have short SPDX names: `CC-BY-4.0`, `ODbL-1.0`. Programs that check licences understand exactly these.
- **The attribution word for word.** We copy the attribution text exactly as the source asks for it, rather than paraphrasing it.

## New terms

| Term | What it is |
|---|---|
| data table | the list of the project's datasets: what, what for, from where, in what format, on what conditions |
| FAIR | principles: data can be found, got, read and used again |
| licence | the conditions on which the author allows the data to be used |
| CC BY 4.0 | an open licence: anything is allowed, provided the author, the licence and the changes are credited |
| ODbL | an open database licence: attribution always, and a changed database under the same licence |
| attribution | the compulsory text that stands next to the data or the map |
| MFE25 | Mapa Forestal de España 1:25,000, the forest map of Spain |
| forest disturbance atlas | a layer that marks when and where the forest disappeared |
| SPDX | standard short names of licences |

## If something goes wrong

- **Data 'just in case'.** A dataset without a step of its own in the calculation only takes up disk space and time. If we cannot say which piece of the calculation it answers, it is not needed.
- **The licence 'later'.** In six months, before publication, it can no longer be recalled. We write it down on the same day we find the dataset.
- **Attribution in our own words.** The source asks for a specific text; a paraphrase may not meet the condition of the licence.
- **'Open' is taken to mean 'without conditions'.** Almost all open data have at least one condition – the attribution.
- **The version is not recorded.** The disturbance atlas we have described already has a newer version on its page [5]. Without a version number, nobody will repeat our result a year from now.

## Your data

- **Your own calculation line.** Write down what your task calculates in one line, like our `rate = (h_new - h_old) / years`, and find a dataset for each piece of it.
- **Your own four questions.** For each dataset, answer where it lies, how to get it, what format it is in and what may be done with it.
- **Your own attributions.** On the page of each source, find the attribution it asks for and copy it word for word.

## Three questions to think about

1. Why are point clouds alone not enough to get the growth rate of the forest?

::::{dropdown} Answer
The clouds give only heights. To get a rate we need to know how much time has passed (strip tables), whether the difference can be trusted (technical specifications), where the forest is and what kind (forest map), whether it was felled (disturbance atlas) and where the answer is needed most (the lines).
::::

2. How do the CC BY 4.0 and ODbL licences differ for us?

::::{dropdown} Answer
Both require attribution. CC BY 4.0 stops there: we can do anything with the CNIG data, provided we credit the author, the licence and the changes. ODbL adds a second condition: if we changed the OpenStreetMap data and publish them as a database, it must be released under the same licence. An image of a map with their lines can be published however we like, but with the attribution.
::::

3. Why write the licence and the attribution in the table straight away, rather than before publication?

::::{dropdown} Answer
Before publication they can no longer be recalled, and a mistake with a licence is a breach of the conditions on which we were given the data. A table filled in on the day of finding turns 'we must not forget' into a rule: before publication we do not try to remember, we look.
::::

## Three exercises

1. We want to publish in a paper a map of canopy height built from PNOA clouds, with lines from OpenStreetMap on top of it. Which attributions are needed? Must the map itself be released under ODbL? And what if we publish our refined position of the towers as a separate data file?

::::{dropdown} Answer
Under the map two attributions are needed: `Obra derivada de LiDAR-PNOA-cob3 2022-2025 CC-BY 4.0 scne.es` – the CNIG wording for something built from the data, which already states the licence and that the map is derived (for another coverage, its number and year) – and '© OpenStreetMap contributors'. The map itself is an image, not a database, so it does not need to be released under ODbL, but the attribution is compulsory. The file with the refined towers is a database made from the OSM database, so it must be released under ODbL.
::::

2. Survey density for Asturias: first coverage – 0.5 points/m², second – 1, third – 5. How many points on average fall in a 20 × 20 m cell in each coverage?

::::{dropdown} Answer

```
area = 20 * 20 = 400 m2
points_cov1 = 0.5 * 400 = 200
points_cov2 = 1 * 400 = 400
points_cov3 = 5 * 400 = 2000
```

200, 400 and 2,000 points.
::::

3. A made-up example. A pulse went vertically down and gave two returns: the first from the top of the crown, the last from the ground, 0.2 microseconds later. How tall is the tree?

::::{dropdown} Answer

```
height = c * dt / 2 = 299792458 * 0.2e-6 / 2 = 30.0 m
```

Thirty metres. We divide by two because the light covered this difference twice, down and back.
::::

## Notes and sources

1. Centro de Descargas del CNIG: LiDAR 1ª, 2ª and 3ª Cobertura; MDT02. https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura, https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura, https://centrodedescargas.cnig.es/CentroDescargas/lidar-tercera-cobertura – 2 December 2026.
2. PNOA, Instituto Geográfico Nacional. PNOA-LiDAR: Especificaciones técnicas. https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas – 2 December 2026.
3. MITECO. Mapa Forestal de España a escala 1:25.000 (MFE25). https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/mapa-forestal-espana/mfe_25.html – 2 December 2026.
4. MITECO. Inventario Forestal Nacional. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html – 2 December 2026.
5. Viana-Soto A., Senf C. European Forest Disturbance Atlas, version 2.1.1, 2024. Zenodo. https://zenodo.org/records/13333034 – 2 December 2026 (the page notes that a newer version exists).
6. OpenStreetMap. Copyright and License. https://www.openstreetmap.org/copyright – 2 December 2026.
7. Real Decreto 223/2008, ITC-LAT 07; official consolidated text BOE-A-2008-5269: https://www.boe.es/eli/es/rd/2008/02/15/223/con – 2 December 2026.
8. Wilkinson M. D. et al. 2016. The FAIR Guiding Principles for scientific data management and stewardship. *Scientific Data* 3: 160018. https://doi.org/10.1038/sdata.2016.18
9. Creative Commons. Attribution 4.0 International (CC BY 4.0). https://creativecommons.org/licenses/by/4.0/ – 2 December 2026.
10. Instituto Geográfico Nacional. Conditions of use of IGN-CNIG digital geographic information (Orden FOM/2807/2015). https://www.ign.es/web/resources/docs/IGNCnig/FOOT-Condiciones_Uso_eng.pdf – 2 December 2026.
11. Open Data Commons. Open Database License (ODbL) v1.0, sections 4.3 and 4.4. https://opendatacommons.org/licenses/odbl/1-0/ – 2 December 2026.
