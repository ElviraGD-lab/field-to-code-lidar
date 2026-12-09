---
title: "How will we solve the problem?"
---

## Where we left off

The task is written down in the specification. The input is two or three PNOA surveys of one area and the flight metadata. The output is a map of the forest height growth rate in m/year, with an uncertainty interval, by patches of 20–30 m. It comes with a passport for each strip and a report on where the number can be trusted. Where growth cannot be seen behind the error, the tool gives an upper bound.

We have numbers to compare against. Beech in Asturias grows in height by 0.117 m/year on average, and by 0.050 m/year in the upper beech belt. The permitted height error of the 2012 survey is 0.20 m, and in closed forest and on steep slopes up to three times that.

We know how growth comes about: canopy height is the difference between the top of the forest and the ground, and growth is the difference between the canopy heights of two surveys, divided by the number of years. We also know where others went wrong: the surveys are offset in height, the old sparse survey makes trees too low, season and instrument play a part, and a short interval multiplies the error. One question is open: why LiDAR gives 0.33 m/year for Atlantic forests, while the inventory gives 0.117 for beech.

## What we want to know

One last step remains before the work: the solution plan. It is the path from point clouds to the map, in which each step has a reason.

We need the plan now for two reasons. Without it we would be learning tools for the sake of the tools. With it, every following chapter has its place: it carries out one step of the plan. The second reason is that the plan is written before the calculation. While there is no result, it cannot be adjusted to fit.

By the end of the lesson we will have a table of 'step – which error it removes – what we get – chapter of the book', and the specification will gain a 'method' row.

## Growth is what remains

We start with one idea. When we subtract the canopy height of the old survey from that of the new one, the difference is made up of many parts, and growth is only one of them:

- the real growth of the forest;
- an offset of one survey in height or in plan;
- the underestimated height in the old sparse survey;
- the difference in season and instrument;
- the error of the ground model, if the surveys have different ground;
- fellings and clearings between the surveys;
- random noise, which is present in any measurement.

The solution plan is built simply: every part except growth we either remove or measure. The offset is removed by alignment. The underestimated height is removed by bringing the surveys to one density. Fellings are separated from growth. Random noise cannot be removed; it is measured and shown as an uncertainty interval. What remains after this is the growth.

```{figure} ../../images/ch01-05-difference-parts.svg
:alt: What the difference in canopy height between two surveys is made of; growth is only one of the parts; schematic, the sizes are not real

What the difference in canopy height between two surveys is made of; growth is only one of the parts; schematic, the sizes are not real
```

A surveyor will recognise familiar work here. Before computing the heights of a levelling run, we check the instrument, tie in to benchmarks and look at the misclosure. It is the same for us. Stable surfaces, that is, roads, roofs and rocks that do not grow, serve as benchmarks. Three surveys give a misclosure: the middle survey should lie on the straight line between the first and the last.

## Hypothesis: growth against noise

The plan has to answer the question we asked at the very beginning: can growth be told from survey error at all? We write the answer down in advance, as a hypothesis.

We calculate from the numbers we already have. Beech at the average rate will grow by 0.117 × 12 = 1.40 m in 12 years. The permitted error in closed forest is 3 × 0.20 = 0.60 m. The growth is more than twice the error, so it should be visible. In the upper beech belt the growth over 12 years is 0.050 × 12 = 0.60 m, exactly the same as the error. There we expect not a rate but an upper bound.

```{figure} ../../images/ch01-05-growth-vs-error.svg
:alt: Beech growth over 12 years against the allowed error in closed forest: on average 1.40 m against 0.60 m, in the upper belt 0.60 m against 0.60 m

Beech growth over 12 years against the allowed error in closed forest: on average 1.40 m against 0.60 m, in the upper belt 0.60 m against 0.60 m
```

For now this is a hypothesis. We will write down its numbers and thresholds in chapter 7, before any calculation, and test it in chapter 14.

## The chain of steps

Before the first step, we learn. Chapter 3 works through how LiDAR measures a point and with what accuracy. Chapter 4 – the point cloud file. Chapter 5 – PDAL, the program for processing clouds. Chapter 6 – survey strips. Chapter 7 – the forecast before the calculation. Chapter 8 – the project data in code. After that come the steps of the project:

| No. | Step | What we do | Which error it removes | Chapter |
|---|---|---|---|---|
| 1 | Strip passport | for each strip, the date, season and instrument | season and instrument: the example of Galicia, where the first survey is leafless [4]; canopy density depends on the instrument [3] | 9 |
| 2 | Survey alignment | we compare the surveys on stable surfaces and correct the offset in height and in plan | the height offset of a survey, up to 0.79 m in Riofrío and colleagues [1] | 10 |
| 3 | Common ground model | one terrain model for all the surveys | the ground error, which would otherwise go into 'growth' | 11 |
| 4 | Strip review | for each strip we decide, by a written rule, to keep, correct or exclude it | one bad strip spoils the whole patch | 12 |
| 5 | Canopy height | height above the common ground; we bring all the surveys to one density; we choose which height to measure a patch by | the underestimated height in a sparse survey, −1.5 m in Zhao and colleagues [2] | 13 |
| 6 | Noise and rate | we measure how much 'growth' the errors alone give; we fit a straight line through the three dates; we calculate the misclosure and the interval | random noise; a short interval | 14 |
| 7 | Forest, edge, corridor | we separate pure growth from fellings and clearings | fellings and clearings that get mixed with growth | 15 |
| 8 | Field check | we compare our rates with the inventory | the question of '0.33 against 0.117' | 16 |
| 9 | Blind run | the same code and the same settings on the area in Galicia; we fix the code before we open its data | tuning the method to Pajares | 17 |
| 10 | Tool | a QGIS plugin: draw an area, get the map, the passport and the report | — | 18 |

The order here matters; the steps cannot be rearranged. The passport comes first, because a winter strip may not be fit for comparison at all, and it is better to know that before any work. Alignment comes before the common ground: if the ground is built from offset surveys, the offset goes into it. The ground comes before canopy height, because height is measured from the ground. The rate is calculated last: it comes after all the corrections, not before them.

Why alignment is done in plan as well, not only in height: on a slope a sideways shift becomes a height error. On a 30° slope a shift of 0.3 m gives 0.3 × tan 30° ≈ 0.17 m in height. This is our own calculation, and for the mountains at the pass it matters.

## What we count as success

For now we describe success in words; the numbers will appear in chapter 7. The project has succeeded if:

1. Every patch has received either a rate with an interval or an honest upper bound. There are no empty places without an explanation.
2. The middle survey lies on the straight line between the outer two, within the noise.
3. Our rates agree with the inventory, and where they do not, it is clear why.
4. On the area in Galicia the same code, without tuning, gives a reasonable result.
5. Every strip has a decision and a written reason.

If any of this does not work out, that is a result too. Then we will write down where the method stops working, and revise the plan.

## The specification gains a method

One row is added to the specification table:

| | |
|---|---|
| **Method** | strip passport → survey alignment on stable surfaces → common ground model → strip review → canopy height at one density → noise and rate from three dates → forest, edge, corridor → check against the inventory → blind run on the second area |

## Did you know

By design, PNOA should survey the country every five years. In practice the gaps between coverages are often longer [4]. According to the tables of lots, the first coverage was flown from April 2008 to May 2016, the second from July 2015 to October 2021 [7], [8]. For our task this is rather a stroke of luck: the main 2012–2024 series has twelve growing seasons, and a long interval, as we have seen, divides the error over more years.

## Programmer's secrets

Write the plan before the code, and write it so that each step has a clear input and output. For example, the input of step 2 is the point clouds and the stable surfaces, and the output is a correction for each survey. Later each step will become a separate function, and the plan already suggests what it will look like.

Keep the plan in a file next to the code. When something is wrong in the result, the plan shows which step to look in: if the middle survey did not lie on the straight line, the error is somewhere in steps 1–5, not in the rate calculation.

## New terms

| Term | In plain words |
|---|---|
| solution plan | the path from data to result, in which each step removes or measures one known error |
| stable surface | a place that does not change between surveys: a road, a roof, a rock; it serves as a benchmark for comparing surveys |
| survey alignment | a correction of a survey in height and in plan so that the stable surfaces match |
| common ground model | one terrain model from which canopy height is measured in all the surveys |
| misclosure | how far the middle survey departs from the straight line between the first and the last |
| blind run | the same code with the same settings on a new area whose data were not seen during tuning |

## If something goes wrong

**The plan is taken for a promise.** The plan is a hypothesis about how to solve the problem. If a step does not work, we change it and write down why. That is how scientific work is done.

**A step is skipped because the data are 'good anyway'.** Without alignment and checking, there is no way to know whether they are good. In Riofrío and colleagues the surveys matched in plan but were up to 0.79 m apart in height [1].

**The method is tuned to its own area.** If thresholds are adjusted until the result looks right, they will only work here. That is why the thresholds are written before the calculation, and the second area is opened after the code has been fixed.

## Your data

Make the same table for your own task. Write down the errors you know from your own data and from other people's studies. Against each error, put the step that removes or measures it. If an error has no step, there is a hole in the plan. If a step answers no error, ask yourself whether it is needed.

## Three questions to think about

1. Why is the common ground model built after the surveys are aligned, and not before?

::::{dropdown} Answer
The common ground is assembled from the points of all the surveys. If one survey is offset, its offset goes into the ground, and it can no longer be separated later. So first the surveys are aligned, then the ground is built.
::::

2. What will the tool give where growth is smaller than the noise?

::::{dropdown} Answer
Not zero and not an empty place, but an upper bound: 'growth is less than so many centimetres per year; these surveys cannot say more precisely'. That is a result too, and it is written into the specification.
::::

3. Why is the code fixed before the Galicia data are opened?

::::{dropdown} Answer
So that the method cannot be tuned to the second area. If the code and settings work on data we did not see during tuning, then the method has not been adjusted by hand to Pajares.
::::

## Three exercises

1. Here are four findings on an area. A strip was flown in December. A road differs in height by 0.4 m between two surveys. Forest was felled on the area between the surveys. The old survey has 0.5 points/m². At which step of the plan is each one caught?

::::{dropdown} Answer
The December strip – step 1, the strip passport (season). The difference on the road – step 2, survey alignment. The felling – step 7, separating pure growth from intervention. The sparse old survey – step 5, canopy height at one density.
::::

2. Beech grows by 0.117 m/year on average. How much will it grow in 12 years, and how many times is that larger than the permitted error in closed forest, 3 × 0.20 m?

::::{dropdown} Answer
0.117 × 12 = 1.40 m. The error is 3 × 0.20 = 0.60 m. The growth is 1.40 / 0.60 ≈ 2.3 times larger, so at the average rate beech growth should be visible.
::::

3. Canopy height is the top of the forest minus the ground. The top of the forest has not changed in 12 years, but the ground in the new survey sits 0.3 m lower than in the old one. What 'growth' will the subtraction show? What rate per year is that, and what fraction of beech growth?

::::{dropdown} Answer
In the new survey the canopy height comes out 0.3 m larger, and the subtraction shows a false growth of +0.3 m. Over 12 years that is 0.3 / 12 = 0.025 m/year, about a fifth of beech growth (0.025 / 0.117 ≈ 0.21). That is why all the surveys share one common ground.
::::

## Notes and sources

1. Riofrío J. et al. 2022. *Canadian Journal of Forest Research* 52: 1334–1352. https://doi.org/10.1139/cjfr-2022-0055; open PDF: https://www.cclmportal.ca/sites/default/files/2023-08/cjfr-2022-0055.pdf – 7 December 2026.
2. Zhao K., Suarez J. C., Garcia M., Hu T., Wang C., Londo A. 2018. Utility of multitemporal lidar for forest and carbon monitoring: tree growth, biomass dynamics, and carbon flux. *Remote Sensing of Environment* 204: 883–897. https://doi.org/10.1016/j.rse.2017.09.007 – abstract, 7 December 2026.
3. Gretler et al. 2026. EGUsphere preprint egusphere-2026-1689. https://doi.org/10.5194/egusphere-2026-1689 – 7 December 2026.
4. Tanase M. A., Martini J. P., Garcia Garcia D., Zavala M. Á., Ruiz-Benito P. 2026. Forest structure and its changes from multi-temporal lidar data: a homogeneously derived database for peninsular Spain. *Annals of Forest Research* 69(1): 3–20, section Lidar data and table 1. https://doi.org/10.15287/afr.2026.4341; article page: https://afrjournal.org/index.php/afr/article/view/4341 – 8 December 2026.
5. MITECO. Cuarto Inventario Forestal Nacional, Principado de Asturias, table 926, file `33-926.xls`. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html – our calculation, 1 December 2026.
6. Instituto Geográfico Nacional. Especificaciones técnicas PNOA 2012, version 120117, «Precisión general altimétrica». https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas – 1 December 2026.
7. PNOA, IGN. PNOA-LiDAR: Primera cobertura, table of lots (first flight – CAT, last – AND SW). https://pnoa.ign.es/web/portal/pnoa-lidar/primera-cobertura – 8 December 2026.
8. PNOA, IGN. PNOA-LiDAR: Segunda cobertura, table of lots. https://pnoa.ign.es/web/portal/pnoa-lidar/segunda-cobertura – 8 December 2026.
