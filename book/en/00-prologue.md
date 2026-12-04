---
title: "Prologue. The pass, the forest and the conductors"
---

## A place that is hard for everyone

Puerto de Pajares is a pass in the Cantabrian Mountains, on the border between Asturias and León. For a first project people usually choose somewhere easier: flat, well surveyed, with a simple forest. We deliberately did the opposite, because here it is hard for everyone at once. It is hard for those who live here, for those who are responsible for the power lines, and for those who try to measure something from an aircraft. If the method holds up in this place, we need not worry about it in easier ones. And if it does not, it is better to find out here than later.

We work in a square of 8 by 8 kilometres around the pass. When we calculated its elevation range from the digital terrain model, it came out at 704 to 2,029 metres [1]. That is more than a kilometre of height over an area that can be crossed on foot in a couple of hours. Half of the territory is steeper than 27°, and more than a third is steeper than 30°. Thirty degrees is roughly the slope of a staircase in an ordinary house, so the easiest way to picture our square is as a staircase several kilometres long, overgrown with beech. Two 400 kV lines run up this staircase; the eastern one has 33 towers and 34 spans in our square [9].

What is most dangerous here for the forest and the conductors is not frost or wind in themselves, but wet snow out of season. If it falls in late autumn, while the beech is still in leaf, or at the end of winter, the crown takes on a weight the tree cannot bear, and it falls – onto a conductor or onto a road.

What this looks like in real life is clear from February 2018. The 112 Asturias service then reported about 10,000 customers without electricity, around 2,500 of them in Mieres, Aller and Lena, and named the causes: fallen trees, landslides, ice and snow [3]. But the most important thing in that report is something else. The crews could not reach the faults, because the roads and passes were blocked by snow and by the same fallen trees. And the telephone exchanges were left without power, and communication came back only after the lines were repaired. The result is a closed chain. One tree falls on a conductor, another blocks the road to that conductor, and there is no longer any way to report where exactly the trouble is.

In October of the same year something similar happened, and this case we know not from newspapers but from data. At our request, the emergency service of Asturias sent a table of 112 calls about trees and lines over fourteen years – 35,461 incidents [2]. For 28 October 2018 it holds 259 incidents across Asturias; that is the fifth largest day in the whole period. More than half are trees and branches on roads and on vehicles, another 79 are fallen trees, 30 calls report that there is no electricity, and 17 report fallen conductors and towers. In the municipality of Lena, where the pass stands, there were twenty calls that day.

These numbers must be read with care, and the service itself warns why. They are calls, not verified damage, and one event could enter the table twice under different types [2]. And a tree that fell where there was nobody to call did not enter it at all. So damage cannot be counted from the table. But the storm itself is clearly visible in it, and so is its signature: trees, roads and conductors – on one and the same day.

The pass also holds a difficulty for us, for those who measure. Spain has surveyed the whole country three times by laser from an aircraft – this is the PNOA programme. But the border between two regions runs through Puerto de Pajares, and each region surveyed on its own: in its own year, with its own contractor and its own instrument. So over our square there are not three surveys but six [4]. On the Asturias side they flew in July 2012, then once more – we did not find the date of that flight in the metadata – and in August 2024. On the León side they flew on 26 October 2010, in July 2021 and in September 2025. October 2010 put us on our guard at once: by then the beech is already losing its leaves, and the laser sees such a forest quite differently from a summer one. The instruments differ too: one has a field of view of 60°, the other 26°. Comparing such surveys with one another is a job in itself, and it is the main difficulty of this book.

## The Pajares project

In Spain the distance from conductors to trees is set by the regulation ITC-LAT 07. It requires one and a half metres between conductor and tree plus an allowance for voltage; for a 400 kV line that makes 4.30 metres. Separately, the regulation orders the felling of trees that would reach the conductors if they leaned or fell [6].

The rule is sensible, but the question in it is narrow: will the tree reach the conductor if it falls. The position of the conductors is taken by temperature; wind plays no part in this requirement [6]. And whether the tree will actually fall, the regulation does not ask at all. On a mountain line this is especially noticeable. The forest stands on the slope above the conductors, and almost any tall tree in the zone along the line counts as 'will reach'. There are thousands of such trees; they cannot all be felled, nor is there any need. What is needed is an order: which ones to start with.

That order is what we want to obtain, and geometry alone is not enough for it. We need to know how fast the forest approaches the conductors, what storms have already done to this forest, and where they are most likely to do it again. The project grew out of these three questions, one part for each.

The first part is the growth rate of the forest by the line. A tree that does not reach the conductor today will reach it in a few years, and it would be good to know in how many. This is `canopy-growth`, and this book is devoted to it.

The second is what storms have already done to this forest: where and when it fell, and where the electricity went off on the same days. This is the open event catalogue `storm-forest-damage`.

The third joins the first two: on which sections the forest is most likely to fall on the line in the next storm. This is `powerline-treefall-risk`.

The trouble is not only Spanish. After Storm Arwen the British regulator counted almost a million homes without electricity; almost four thousand of them waited more than a week for supply, and most of the damage to the network came from wind and from trees and branches that fell on the lines [7].

The limits of the project should be understood from the start. It will not point a finger at a particular tree, and it will not replace the flights that network companies order for their own lines: their data are tens of times denser. Our result is the sections where it is worth starting, and an honest answer on how far this can be trusted. We are, of course, not the only ones who calculate forest growth and tree risk: both companies and scientists do. But they do it on closed data, and it cannot be checked from outside. With us it is the other way round: the data are free and national, the code is open, and every number can be recalculated.

## `canopy-growth`: where we start and why it is hard

The idea of the tool fits in one line. We have the forest height in 2012 and the height of the same forest in 2024; we subtract one from the other, divide by the number of years and get the growth rate. The difficulty shows as soon as we estimate two numbers: how much we are looking for and how accurately we measure.

**Data for the calculation**

| Symbol | What it is | Value | Source |
|---|---|---|---|
| `rate_mean` | mean height growth of beech in Asturias | 0.117 m/year, 3,285 trees | [8] |
| `rate_pass` | the same at the elevation of the pass, 1,201–1,400 m | 0.104 m/year, 777 trees | [8] |
| `years` | growing seasons between the 2012 and 2024 surveys | 12 | [4] |
| `rmse_z` | permitted height error in the 2012 survey | 0.20 m | [5] |

First, how much we are looking for:

```
growth = rate * years
growth_pass = 0.104 * 12 = 1.25 m
growth_mean = 0.117 * 12 = 1.40 m
```

In twelve years beech gains between 1.2 and 1.4 metres. This is what we need to make out.

Now, how accurately we measure. Under the technical specifications, the 2012 survey is allowed a height error of 0.20 metres. At first the margin seems large: a metre twenty against twenty centimetres. But the same document has a caveat that might have been written about our pass: in closed forest and on steep slopes an error of up to three times that value is allowed [5].

```
error_forest = 3 * rmse_z = 3 * 0.20 = 0.60 m
```

Sixty centimetres next to a growth of a metre twenty is no longer a margin but half of what we are looking for. On the León side the requirements for the old survey are twice as loose [5], and there the permitted error in forest on a slope becomes equal to the growth itself. And that is only what is written in the documents. The old survey is ten times sparser than the new one, and a sparse set of points more often misses the very top, so the tree appears lower in it than it is.

Hence the question of the whole book: **can three PNOA coverages of different quality be used to measure how much the forest has grown, and to tell real growth from survey error?**

We do not know the answer yet; that is the point of the work. But there is something to lean on, and the main support is that we have three surveys, not two. The third is not there for quantity. A surveyor knows this from the triangle. From two measured angles the third is obtained by calculation, whereas three measured angles give a misclosure, and it shows how far all three can be trusted. It is the same with forest height. If the forest grew steadily, the middle survey should lie on the straight line between the first and the last. If it does not, then either the surveys do not agree with one another, or the forest was felled in that place. From two dates this can never be found out.

As output the tool must give three things. A map of growth rate in metres per year, always with its uncertainty. A passport for each flight strip of each survey: whether it is fit for use or not, and why. And a report on where the number can be trusted. And so that not only a programmer can use the tool, at the end we will build a QGIS plugin from it. It will be useful to those who clear the corridors under the lines, to forest services and to everyone who wants to compare national surveys of different years and does not know whether they can.

The tool will not show the growth of an individual tree: at the old point density that cannot be done honestly, and only patches of 20–30 metres will come out. Nor will it name the cause of the growth.

And there is one thing worth being ready for in advance. For old, slow beech the answer may turn out to be: 'growth is less than so many centimetres per year; these surveys do not allow anything more precise'. That is a result too, and we will write it down as a number. But then we need to check that the tool can not only set bounds but also measure. For that we have a second area – the north of Galicia, where eucalyptus grows, and grows several times faster than beech. We will go there at the end and run everything blind: with the same code, the same settings, adjusting nothing.

We start from the very beginning: what LiDAR is and how it measures, what is in the file of points, how to work with them. No prior knowledge of LiDAR is needed. We have one rule, and we will keep to it through the whole book: first we write down what we expect to get, and only then do we calculate. Otherwise it is too easy to convince ourselves that what came out is exactly what should have.

## Notes and sources

1. CNIG, Instituto Geográfico Nacional. MDT02, 2nd coverage, sheets MTN25 0078-3 and 0103-1. Elevations and slope on a 2 m grid within the frame X 270,000–278,000, Y 4,759,000–4,767,000 (EPSG:25830); our calculation, 1 December 2026. https://centrodedescargas.cnig.es – «Obra derivada de MDT02-cob2 2015-2021 CC-BY 4.0 scne.es».
2. Fuente: Servicio de Emergencias del Principado de Asturias (SEPA) – 112 Asturias. Extracción de 19/11/2026. Table of incidents, 15 June 2012 – 19 November 2026; our calculation, 1 December 2026.
3. 112 Asturias. «112 Asturias coordinará las actuaciones para el restablecimiento del suministro eléctrico y telefónico», February 2018. https://www.112asturias.es/112-asturias-coordinara-actuaciones-para-restablecimiento-suministro-electrico-telefonico – accessed 1 December 2026.
4. Instituto Geográfico Nacional. PNOA-LiDAR, Información auxiliar: strip tables of the three coverages, Asturias and Castilla y León. https://centrodedescargas.cnig.es – read 1 December 2026. Attribution: the CNIG wording for each coverage, for example `LiDAR-PNOA-cob1 2012 CC-BY 4.0 scne.es`.
5. Instituto Geográfico Nacional. Especificaciones técnicas PNOA: 2010, version 100113; 2012, version 120117; rows «Precisión general altimétrica» and «Precisión global horizontal nadiral». PDF read 1 December 2026. https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas
6. Real Decreto 223/2008 (Royal Decree), ITC-LAT 07, sections 5.2 (table 15) and 5.12.1; official consolidated text BOE-A-2008-5269: https://www.boe.es/eli/es/rd/2008/02/15/223/con – 2 December 2026. Explanations: Guía técnica de aplicación ITC-LAT 07, Ministry of Industry, April 2019, revision 2: https://industria.gob.es/Calidad-Industrial/seguridadindustrial/instalacionesindustriales/lineas-alta-tension/Paginas/lineas-alta-tension.aspx
7. Ofgem. Report on the networks' response to Storm Arwen, 9 June 2022. https://ofgem.gov.uk/publications/ofgem-publishes-full-report-following-six-month-review-networks-response-storm-arwen – 1 December 2026.
8. MITECO. Cuarto Inventario Forestal Nacional, Asturias, table 926 (file `33-926.xls`), beech – code 071; means weighted by number of trees, our calculation, 1 December 2026. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html
9. © OpenStreetMap contributors (ODbL): 400 kV lines within the frame; towers checked against the PNOA orthophoto. Project tables read 1 December 2026. https://www.openstreetmap.org
