---
title: "What data does the project need, and what is each dataset for?"
---

## Where we left off

We have the specification, the review of other people's studies and a ten-step solution plan: from the strip passport to the plugin. We have already opened some of the sources. We opened the inventory table for the beech. The terrain model – when we calculated the elevation range in the square. The PNOA technical specifications – for the permitted error of 0.20 m. The strip tables – for the dates of the six surveys. The point clouds themselves, which we will work with, are not on the disk yet.

## What we want to know

Which data the project needs. We take everything the plan requires and nothing 'just in case'. And what to write down about each dataset so that in six months both we and anyone else can find it, get it, read it and use it lawfully. The result of the lesson is the project data table.

## From the steps of the plan to the data

The easiest way is to start not from what lies in the download centres but from the plan. For each step we ask: what does it need as input?

| Step of the plan | What it needs | Which data provide it |
|---|---|---|
| 1. Strip passport | date, season and instrument of each strip | strip tables and documents on the scanners |
| 2. Survey alignment | places that do not grow; slopes, because on a slope a shift in plan gives a height error | we look for stable surfaces in the clouds themselves; the terrain model gives the slopes |
| 3. Common ground model | ground points of all the surveys and an independent surface to check it against | point clouds; the MDT02 terrain model |
| 4. Strip review | the same as for steps 1–3 | no new data needed |
| 5. Canopy height | the clouds of all six surveys over the frame | PNOA-LiDAR clouds of three coverages, Asturias and Castilla y León |
| 6. Noise and rate | how large an error each survey is allowed to have | PNOA technical specifications |
| 7. Forest, edge, corridor | where the forest is and what kind; where the lines are; where the forest disappeared between surveys | forest map; 400 kV lines; forest disturbance atlas |
| 8. Field check | growth measured without LiDAR | IFN4 inventory growth table |
| 9. Blind run | data of the second area | not now; we explain why below |
| 10. Tool | — | no new data needed |

That makes eight datasets. For six of them we already know where they come from. Two are new.

**The forest map.** Step 7 needs to know where the forest is and which species is the main one in it. In Spain this is the Mapa Forestal de España at 1:25,000, MFE25. Besides that, MITECO states that this map is the cartographic basis of the fourth National Forest Inventory, IFN4 [3]. So the map and the growth table from which we calculated the beech speak the same language.

**The forest disturbance atlas.** If the forest was felled or fell between the surveys, the height difference will mix growth and intervention. We need a layer that marks when and where the forest disappeared. For the whole of Europe such a layer exists: the European Forest Disturbance Atlas. Its authors are Alba Viana-Soto and Cornelius Senf of the Technical University of Munich, and it covers the years 1985 to 2023 [5].

## What is not on the list, and why

**The data of the second area, Galicia.** In the plan this is the blind run: the code and the settings are fixed before we open these data. If we take them now and look at them, the run will no longer be blind. Galicia will enter the table in chapter 17.

**Satellite maps of forest height.** In the review we saw how much coarser they are than LiDAR: global maps differ from PNOA LiDAR by 2.9–7.8 m, and GEDI showed the forest taller in every region compared, by 6.7 m on average in Asturias. They are no use for growth of tens of centimetres a year.

**The flights that grid companies order for their own lines.** These data are closed, and we promised that every number of ours can be recalculated.

## Four questions for each dataset

Finding the data is half the job. In six months we will need to remember where they came from, which version they are and what we are allowed to do with them. And whoever wants to repeat our work must get exactly the same thing. For this, science has a short list of principles, FAIR: data should be possible to find, to get, to read together with other data and to use again [9]. For us these are four questions:

1. Where the dataset lies and what it is called: link, version, date.
2. How to get it: whether it is free, whether registration is needed.
3. What format it is in and what coordinate system.
4. What may be done with it: the licence and the compulsory attribution.

The answers become the columns of the data table.

## Licences: what they allow and what they require

'Open' does not mean 'without conditions'. Our datasets come with three kinds of conditions.

**CC BY 4.0 and licences compatible with it.** This applies to CNIG (clouds, strip tables, terrain model), to the forest map and to the disturbance atlas. The data may be copied, changed and used, including in paid work, provided the author and the licence are credited. CNIG releases its data under its own licence, compatible with CC BY 4.0, which requires the origin and the owner to be stated. The centre gives the exact attribution wording on the page of each coverage [1]. On the page of the forest map no licence is written at all [3]. It turned up in the national metadata catalogue IDEE: there MFE25 is recorded as 'Creative Commons Attribution 4.0' [4]. For the disturbance atlas the licence is stated right on its page: Creative Commons Attribution 4.0 International [5].

**ODbL – for OpenStreetMap.** Here there are two conditions. The first is attribution: OpenStreetMap must be credited, and it must be made clear that the data are available under the Open Database License. The second is 'share alike': if their data are changed or built upon, the result may only be distributed under the same licence [6]. For us this means that a map with their lines can be published with the attribution. But if we refine the position of the towers and publish it as a dataset, that dataset will be released under ODbL.

**Reuse under the law – for MITECO.** This concerns the inventory. There is no separate licence on the IFN page [7]; the rules are set out in the ministry's legal notice. The data may be used without special permission, provided the source is credited. The metadata on the date of update are kept and are neither changed nor removed. The basis is Ley 37/2007 on the reuse of public sector information [8].

## The project data table

| Data | Step of the plan | Published by | Where [n] | Format, coordinate system | Licence | Attribution |
|---|---|---|---|---|---|---|
| PNOA-LiDAR point clouds, coverages 1–3, Asturias and Castilla y León | 3, 5 | IGN, CNIG | [1] | LAZ; ETRS89 / UTM by zone; heights above sea level | compatible with CC BY 4.0 | CNIG wording, for example `LiDAR-PNOA-cob1 2012 CC-BY 4.0 scne.es` |
| Strip tables and documents on the scanners | 1, 4 | IGN, CNIG | [1] | shapefile, PDF | the same | the same |
| PNOA technical specifications | 6 | IGN | [2] | PDF | the same | the same |
| MDT02 terrain model, 2nd coverage | 2, 3 | IGN, CNIG | [1] | 2 m raster | the same | `MDT02-cob2 2015-2021 CC-BY 4.0 scne.es` |
| MFE25 forest map | 7 | MITECO | [3], [4] | vector layer | CC BY 4.0 | MITECO, MFE25 |
| 400 kV lines | 7 | OpenStreetMap contributors | [6] | vector layer | ODbL | © OpenStreetMap contributors |
| Forest disturbance atlas, version 2.1.1 | 7 | Viana-Soto, Senf | [5] | raster; ETRS89-LAEA (EPSG:3035) | CC BY 4.0 | authors, version, DOI |
| IFN4 growth, table 926 | 8 | MITECO | [7] | Excel table | reuse with credit to the source | Fuente: MITECO, IFN4 |

Two cells of the table need a word of their own. The coordinate system of the atlas is EPSG:3035 (ETRS89 / LAEA Europe), a pan-European one, not the one our clouds use [5]. Findings like this are the reason the 'format, coordinate system' column exists: it is better to notice this before the work than after it. And the atlas already has a new version: its page reports that a newer version of the record is available [5]. Which version we took we will write down on the day of download.

## Did you know

The licence of the forest map turned up where nobody looks for it. The page of the map itself says not a word about it [3]. But the national metadata catalogue IDEE has a separate record for the same map, and in it are both the licence and a note that there are no restrictions on public access to the dataset [4]. With Spanish public data this is often the case: the page explains what the data are, while the conditions of use lie in the metadata catalogue.

## Programmer's secrets

- **No licence on the page – look in the metadata catalogue.** For Spanish public data this is the IDEE catalogue: the record of the dataset, the constraints section.
- **Keep the data table next to the code**, in the tool's repository. The code and the description of its data change together.
- **Put the way to get the data into the repository, not the data themselves.** Clouds weigh gigabytes; the repository holds where and how to get them.
- **Write the licence as a standard code.** Licences have short SPDX names: `CC-BY-4.0`, `ODbL-1.0`. Programs that check licences understand exactly these.
- **Copy the attribution word for word**, as the source asks for it, rather than paraphrasing it in your own words.

## New terms

| Term | What it is |
|---|---|
| data table | the list of the project's datasets: what, for which step, from where, in what format, on what conditions |
| FAIR | principles: data can be found, accessed, read together with other data and used again |
| licence | the conditions on which the author allows the data to be used |
| CC BY 4.0 | an open licence: anything is allowed, provided the author and the licence are credited |
| ODbL | an open database licence: attribution always, and a changed database under the same licence |
| attribution | the compulsory text that stands next to the data or the map |
| MFE25 | Mapa Forestal de España 1:25,000, the forest map of Spain |
| forest disturbance atlas | a layer that marks when and where the forest disappeared |
| metadata catalogue | a register that records, for each dataset, what it is, who published it and on what conditions |

## If something goes wrong

- **Data 'just in case'.** If a dataset answers no step of the plan, it is not needed.
- **The licence 'later'.** Before publication it can no longer be recalled. We write it down on the day we find the dataset.
- **Attribution in our own words.** A paraphrase may not meet the condition of the licence.
- **The version is not recorded.** The disturbance atlas already has a newer version than the one we described. Without a version number, nobody will repeat the result a year from now.
- **Another coordinate system goes unnoticed.** The atlas is in a pan-European system, the clouds in UTM. If this is not written down, the layers will not match, and finding the cause will take a long time.

## Your data

- **Your own steps.** Write down the steps of your plan and ask each one what it needs as input.
- **Your own four questions.** For each dataset, answer where it lies, how to get it, what format it is in and what may be done with it.
- **Your own attributions.** On the page of each source – or, if it is not there, in the metadata catalogue – find the attribution it asks for and copy it word for word.

## Three questions to think about

1. Why do we build the list of data from the steps of the plan, and not from what the download centres offer?

::::{dropdown} Answer
Because each dataset must answer a specific step. If we start from the download centres, it is easy to collect too much and miss what is needed. If we start from the plan, each dataset has a reason, and each step has its data.
::::

2. Why are the data of the second area, Galicia, not in the table?

::::{dropdown} Answer
That is the blind run: the code and settings are fixed before we open these data. If we take them now and look at them, the check stops being blind.
::::

3. How do CC BY 4.0 and ODbL differ for us?

::::{dropdown} Answer
Both require attribution. CC BY 4.0 stops there. ODbL adds a second condition: if we change OpenStreetMap data and publish them as a database, it must be released under the same licence. A map with their lines can be published however we like, but with the attribution.
::::

## Three exercises

1. We publish in a paper a map of canopy height built from PNOA clouds, with lines from OpenStreetMap on top of it. Which attributions are needed? And what if we publish our refined position of the towers as a separate file?

::::{dropdown} Answer
Under the map we need the CNIG attribution for the data it was built from (for what we have made from the clouds, CNIG puts the words `Obra derivada de` in front of the wording), and the OpenStreetMap attribution stating their licence. The map itself is an image, not a database, so it does not need to be released under ODbL. The file with the refined towers is a database built on the OpenStreetMap database, so it is released under ODbL.
::::

2. Which step of the plan is left without data if we do not take the disturbance atlas, and what error will that lead to?

::::{dropdown} Answer
Step 7, where forest is separated from the edge and the corridor, and growth from intervention. Without the atlas, a felling between the surveys will be mixed with growth. The most dangerous case is when the forest was cut and has grown back: the difference comes out small and looks like slow growth.
::::

3. The density of the first coverage is 0.5 points/m², that of the third 5. How many points on average fall in a 20 × 20 m patch in each coverage?

::::{dropdown} Answer

```
area = 20 * 20 = 400 m2
points_cov1 = 0.5 * 400 = 200
points_cov3 = 5 * 400 = 2000
```

200 points against 2,000. Even on our smallest patch the old survey has two hundred points, and that is enough to judge the canopy height.
::::

## Notes and sources

1. CNIG. Centro de Descargas: LiDAR – 1ª, 2ª and 3ª Cobertura; MDT02; section «Licencia y reconocimiento» and the attribution wording on the page of each coverage. https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura – 7 December 2026.
2. PNOA, IGN. PNOA-LiDAR: Especificaciones técnicas. https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas – 1 December 2026.
3. MITECO. Mapa Forestal de España a escala 1:25.000 (MFE25). https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/mapa-forestal-espana/mfe_25.html – 7 December 2026.
4. IDEE, metadata catalogue. Mapa Forestal de España 1:25.000 (MFE25), Base Cartográfica del Cuarto Inventario Forestal Nacional (IFN4): use constraints. https://www.idee.es/csw-inspire-idee/srv/spa/xml.metadata.get?uuid=ac11b891-6c6c-4458-b89c-2b73f593d019 – 7 December 2026.
5. Viana-Soto A., Senf C. European Forest Disturbance Atlas, version 2.1.1, 20 August 2024. Zenodo. https://zenodo.org/records/13333034 – 7 December 2026.
6. OpenStreetMap. Copyright and License. https://www.openstreetmap.org/copyright – 7 December 2026.
7. MITECO. Inventario Forestal Nacional. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html – 7 December 2026.
8. MITECO. Aviso legal (reuse of information, Ley 37/2007). https://www.miteco.gob.es/es/atencion-al-ciudadano/aviso-legal.html – 7 December 2026.
9. Wilkinson M. D. et al. 2016. The FAIR Guiding Principles for scientific data management and stewardship. *Scientific Data* 3: 160018. https://doi.org/10.1038/sdata.2016.18 – 7 December 2026.
