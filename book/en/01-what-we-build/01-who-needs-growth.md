---
title: "Who needs the forest growth rate, and what for?"
---

## Where we left off

So far we have only a question: can three PNOA coverages be used to measure how much the forest at Puerto de Pajares has grown, and to tell that growth from survey error? The `canopy-growth` repository has been created, but it holds only a skeleton: five tests and not a line of calculation.

It is too early to sit down to code with this. A tool that calculates 'growth rate in general' is easy to write and hard to hand to anyone: it is unclear what accuracy is needed, over which patches and in what form. So first we work out who will use this number and what they will decide from it.

## What we want to know

Who needs the growth rate of the forest by a power line, and what decision is taken from it. By the end of the lesson we will have one page – the specification of the tool: what it receives, what it produces and what it does not promise. From then on we will check every step against this page.

## A regulation with no time in it

The easiest place to start is with whoever is responsible for the line: they have a regulation, and it states what they are obliged to do. This is ITC-LAT 07, section 5.12.1 [1]. The document is long, leafing through it is pointless, and the section is quicker to find by its number: `Cmd + F` on macOS, `Ctrl + F` on Windows and Linux, and `5.12.1` in the search box.

```{figure} ../../images/ch01-01-itc-lat-07-5-12-1.png
:alt: Section 5.12.1 of ITC-LAT 07, with the distance formula

Section 5.12.1 of ITC-LAT 07, with the distance formula
```

The section holds two requirements, and it is useful to separate them straight away, because from here on they go different ways.

The first is the distance from the conductor to the trees. The regulation builds it from two parts, `Dadd + Del`. `Del` is the electrical distance: any closer and the air no longer holds the voltage, and a discharge jumps across. The higher the voltage, the larger it is; for 400 kV the table in section 5.2 gives 2.80 metres. `Dadd` is the margin on top, 1.5 metres, and the whole sum cannot be less than two metres. For our lines this gives 4.30.

```{figure} ../../images/ch01-01-clearance-to-trees.svg
:alt: Conductor-to-tree distance under the regulation for 400 kV: Del 2.80 m plus margin Dadd 1.5 m, 4.30 m in total; distances not to scale

Conductor-to-tree distance under the regulation for 400 kV: Del 2.80 m plus margin Dadd 1.5 m, 4.30 m in total; distances not to scale
```

The second requirement concerns trees that stand not under the conductor but to the side, yet would reach it if they leaned or fell. These must be felled.

The most interesting thing in this section is not what is written in it but what is missing. Both requirements describe a single moment: is the distance kept today, does the tree reach today. But the forest grows, and a span that is clear today will stop being clear in a few years. Exactly when, the regulation does not say and cannot say, because that needs the rate at which the forest approaches the conductor. This is the number we have to obtain. And now it is clear who needs it and what for: whoever is responsible for the line, to decide when to come back to each span.

## How many years in a metre and a half

Before measuring growth ourselves, it would be good to know what it is like in general. This will be useful twice. Now – to understand whether a metre and a half of margin is a lot or a little. And later – to check ourselves: if the LiDAR shows beech on the pass gaining half a metre a year, we will have to look for the mistake in our work, not in the beech.

Foresters have an independent number. The National Forest Inventory (IFN) sets out permanent sample plots across the whole country and, several years later, measures the very same trees on them again. The difference between the two measurements is the growth. For Asturias it is summarised in table 926 of the fourth inventory; this is the file `33-926.xls`, where 33 is the province code [2], [3].

```{figure} ../../images/ch01-01-ifn4-table-926-beech.png
:alt: Table 926 of IFN4 Asturias, beech rows (code 071)

Table 926 of IFN4 Asturias, beech rows (code 071)
```

The table is large: 3,678 rows, 55 species, 16,361 trees. A row in it is not a tree but a group of trees: one species, one stem diameter class, one elevation belt, one slope. The number of trees in the group is given in the column `NÚM PIES`, and their mean annual height growth in metres in `IAHT (m)`.

From this it is clear how to calculate the mean for a species. At first we are tempted simply to take the mean of the `IAHT` column; for beech (code 071, 341 rows) that gives 0.125 m/year. But then a row with one tree weighs as much as a row with forty, and one tree with a broken top shifts the result as much as a whole group. The right way is to multiply each row by its number of trees:

```
rate = sum(n_trees * iaht) / sum(n_trees)
```

This gives 0.117 m/year over 3,285 trees. The difference is only eight millimetres a year, but over the twelve years between the surveys it adds up to ten centimetres, and centimetres are exactly what we will be hunting.

Now we calculate how many years the forest takes to pass through the margin `Dadd`. We take beech – the Asturias mean and at the elevation of the pass – sessile oak and, for comparison, eucalyptus.

**Data for the calculation**

| Symbol | What it is | Value | Source |
|---|---|---|---|
| `d_add` | margin on top of the electrical distance | 1.5 m | [1], section 5.12.1 |
| `rate` beech | *Fagus sylvatica*, code 071 | 0.117 m/year, 3,285 trees | [2] |
| `rate` beech at 1,201–1,400 m | the same in the belt of the pass | 0.104 m/year, 777 trees | [2] |
| `rate` sessile oak | *Quercus petraea*, code 042 | 0.124 m/year, 694 trees | [2] |
| `rate` eucalyptus | *Eucalyptus globulus*, code 061 | 0.439 m/year, 772 trees | [2] |

```
years = d_add / rate
```

| Species | `rate`, m/year | `years` = 1.5 / `rate` |
|---|---|---|
| beech, Asturias mean | 0.117 | 12.8 |
| beech at the elevation of the pass | 0.104 | 14.4 |
| sessile oak | 0.124 | 12.1 |
| eucalyptus | 0.439 | 3.4 |

Beech passes through a metre and a half in thirteen to fourteen years, eucalyptus in three and a half. For whoever plans the clearing, these are already different work schedules.

But one thing has to be stated honestly here. The table describes forest: trees of all ages standing in a closed canopy and sharing light with their neighbours. In the corridor after felling something else grows – young regrowth in the open, and it most likely grows differently. How differently we do not know: the table does not say. So our years are an order of magnitude, not a deadline for a particular span. And that is why the tool will have to measure regrowth in the corridor separately from the forest.

## One and the same beech grows differently

We could stop here: the number exists, take it and calculate. But the same table shows why we cannot. We break beech down by elevation above sea level [2]:

| Elevation belt | Trees | `rate`, m/year |
|---|---|---|
| 1,001–1,200 m | 979 | 0.143 |
| 1,201–1,400 m | 777 | 0.104 |
| 1,401–1,600 m | 413 | 0.050 |

Between the lower and the upper belt there are only six hundred metres of elevation, yet growth falls almost threefold. And all three belts are present in our square: the ground there rises from 704 to 2,029 metres [5].

And if we take one belt, 1,201–1,400 metres, and divide it by slope, the difference is larger still. On the shaded slope beech gains 0.122 m/year (615 trees), on the sunny one 0.029 (155 trees). Why this is so is a question for foresters, and we will not go into it. Two other things matter to us. First: on sunny slopes there are four times fewer trees in the sample, and this number can be trusted less. Second, and most important: if growth at one elevation differs fourfold from slope to slope, and the line runs right across the slopes, then the provincial mean says almost nothing about a particular span. We need a map where every patch has its own number. Sample plots will not give such a map; there are too few of them. LiDAR sees the whole forest wall to wall – and that is the point of using it.

## The tree that falls

The second requirement of the regulation, about falling trees, is the closest to a surveyor: it is pure geometry. A tree falls like a clock hand – the base stays in place, the top describes an arc with a radius equal to the height of the tree. So it reaches the conductor if its height is not less than the distance from the base to the conductor:

```
distance_to_conductor = sqrt(d_horizontal^2 + dz^2)
tree reaches the conductor if  tree_height >= distance_to_conductor
```

- `d_horizontal` – horizontal distance from the tree to the conductor;
- `dz` – height difference between the conductor and the base of the tree;
- `tree_height` – height of the tree.

We cannot put in numbers yet: tree and conductor heights will come only from the point cloud. But something can already be seen from the formula itself. We take two trees at the same horizontal distance from the line, one higher up the slope, the other lower down. For the lower one the conductor hangs high above the base: there is both the attachment height and the rise of the slope, and `dz` is large. For the upper one the slope eats up the attachment height, the conductor ends up almost level with the base, and `dz` is close to zero. So the upper tree only has to reach sideways, and it reaches much more easily. On a mountain line there are very many such trees above the conductors.

```{figure} ../../images/ch01-01-falling-tree-slope.svg
:alt: Two trees at the same horizontal distance from the conductor: the one downslope does not reach it, the one upslope does; the arc is the path of the top as the tree falls

Two trees at the same horizontal distance from the conductor: the one downslope does not reach it, the one upslope does; the arc is the path of the top as the tree falls
```

And time enters like this: the height of the tree grows, the distance to the conductor stays the same.

```
years_until_reach = (distance_to_conductor - tree_height) / rate
```

So the second requirement of the regulation comes down to the same number as the first.

## Who else will use this

For whoever is responsible for the line, the growth rate says when to come back to a span and which spans to start with. The forest service needs the same map for its own purpose: where the forest is gaining and where it stands still. The third part of our project, the risk model, needs the forest height along the line not only now but also in several years' time. And for those who survey the country from the air, it is useful to learn which old surveys are fit for comparison at all and which are not.

## What we are building

Now we put the specification together. We have already derived almost every item of it in the course of the lesson.

The growth rate is needed by patch, not as one figure for the province: beech growing differently on neighbouring slopes showed this. How small the patches can be is decided by the old survey. The first PNOA coverages were flown at an average of 0.5 first-return points per square metre [4]. On a patch of 25 by 25 metres that is about three hundred points: enough to judge the canopy height, and too few to pick out an individual tree. Hence patches of 20–30 metres and an honest 'we do not promise the individual tree'.

Forest, corridor edge and regrowth in the corridor must be calculated separately: the foresters' table describes only forest, and how regrowth grows after felling we do not know.

Every number must come with its uncertainty, and here is why. We look at the upper beech belt.

**Data for the calculation**

| Symbol | What it is | Value | Source |
|---|---|---|---|
| `rate` | beech, belt 1,401–1,600 m | 0.050 m/year | [2] |
| `years` | growing seasons between the 2012 and 2024 surveys | 12 | — |
| `rmse_z` | permitted height error in the 2012 survey | 0.20 m | [4] |
| | in closed forest and on steep slopes | up to 3 × `rmse_z` | [4] |

```
growth       = rate * years = 0.050 * 12 = 0.60 m
error_forest = 3 * rmse_z   = 3 * 0.20   = 0.60 m
```

Growth over twelve years is exactly equal to the error the survey is allowed to have in such forest. There we may simply not see the growth. Then the honest answer is not 'zero' but 'less than so many centimetres per year; these surveys cannot say more precisely'. That is why the upper bound is also a result of the tool.

And lastly: the surveys were made by different contractors, in different years, with different instruments and even in different seasons. One bad flight strip can spoil a whole patch, so we check each strip separately and record whether it is fit for use.

| | |
|---|---|
| **Input** | two or three PNOA surveys of one area; flight metadata; boundaries of the area |
| **Output** | map of forest height growth rate, m/year, with an uncertainty interval, by patches of 20–30 m |
| | a passport for each flight strip: fit, corrected or excluded – and why |
| | a report: where the number can be trusted and where it cannot |
| **We give** | rate by patch, separately for forest, corridor edge and regrowth in the corridor |
| | an upper bound 'growth is less than X m/year' where growth cannot be seen behind the error |
| **We do not promise** | growth of an individual tree |
| | the cause of growth |
| | a replacement for the flights that companies order for their own lines |
| | a forecast beyond extending the measured rate |

## Did you know

In table 926, beech has 47 rows out of 341 where the growth is negative. They hold 287 trees. A row of the table is not one tree but a group of trees of the same diameter class, the same elevation belt and the same aspect, and the row gives the mean growth of the group. So in these 47 groups the trees, according to the measurements, became shorter on average: not necessarily every tree, but taken together the result is negative. Trees do not shrink, of course. In some cases the top broke off, but more often it is simply error. The height of a twenty-metre beech is measured from the ground with an accuracy worse than its growth over several years, and for a slow tree the difference between two measurements easily goes negative. So foresters with a hypsometer are solving the same problem as we are with a laser: looking for a small change under a large error. They cope because there are many trees and the error is known. We will go the same way.

## Programmer's secrets

- **Search by number, not by word.** The word 'tree' occurs dozens of times in the regulation, `5.12.1` only once.
- **The species code is more reliable than the name.** A filter on `071` will not let us down, while `Fagus sylvatica` may contain an extra space or a different spelling.
- **A code is text, not a number.** If the spreadsheet turns `071` into `71`, the filter stops finding beech. We keep the column of codes in text format.
- **We write down where a number comes from that same minute**: file, column, filter. A week later it can no longer be recalled.

## New terms

| Term | What it is |
|---|---|
| `Del` | electrical distance: nothing may come closer to the conductor, because of discharge through the air |
| `Dadd` | margin on top of `Del` in the regulation, 1.5 m |
| span | section of line between two neighbouring towers |
| growth rate, `rate` | how many metres per year the height gains |
| weighted mean | a mean in which each group counts as many times as it has trees |
| aspect | which way the slope faces: shaded or sunny |
| regrowth in the corridor | young trees that grow up in the corridor after felling |
| `rmse_z` | permitted height error of a survey under the PNOA technical specifications |
| specification | the page that states what the tool receives, what it produces and what it does not promise |

## If something goes wrong

- **Unweighted mean.** We get 0.125 instead of 0.117. Check: the sum of trees in the selected rows must be 3,285.
- **The zero in the species code is lost.** The filter on `071` finds nothing. We look at how the code is written in the cell itself.
- **The two requirements of the regulation are mixed up.** 4.30 m is the distance between conductor and tree. For a tree that may fall the requirement is different, and this number is not in it.
- **The sign of `dz` is taken to mean something.** In the formula it is squared, so the sign changes nothing. What matters is how far the conductor is above or below the base.
- **Growth from the table is taken as a deadline for a span.** The table describes forest, not regrowth under the line.

## Your data

- **Your own line.** Find `Del` for the voltage of your line in section 5.2 of the regulation and calculate `1.5 + Del`.
- **Your own province.** Table 926 exists for every province; the code is in the file name. Calculate the weighted mean for the main species of your area and compare it with Asturias.
- **Your own slope.** Break the species down by elevation belt and by aspect. If growth differs severalfold, as it does here, one figure for the province is not enough.

## Three questions to think about

1. The regulation already orders the felling of trees that would reach the conductor. Why is that not enough to decide which span to start with?

::::{dropdown} Answer
The regulation looks at a single moment and does not say when the distance will be breached. On a mountain line there are thousands of trees that 'will reach', and without a growth rate they are all equally dangerous. An order appears once we know where the forest will get to the conductor in three years and where in thirteen.
::::

2. Beech in Asturias has a mean growth of 0.117 m/year. Why can we not simply take this number and skip the map?

::::{dropdown} Answer
Because inside our square growth differs severalfold: by elevation from 0.143 to 0.050 m/year, and at one elevation by aspect from 0.122 to 0.029. The provincial mean is right for the province, but the line runs along particular slopes.
::::

3. The table has 47 rows where the mean growth of beech is negative: the group of trees 'became shorter' on average. What does this say about our LiDAR problem?

::::{dropdown} Answer
That the growth of a slow tree can be smaller than the error with which its height is measured – both from the ground and from the air. A single measurement cannot be trusted. It starts to mean something when there are many measurements and the error is known. This is the question of our book.
::::

## Three exercises

There are no earlier lessons yet, so all three exercises are on this one.

1. Radiata pine (*Pinus radiata*, code 028) in Asturias gains 0.345 m/year (655 trees). In how many years does it pass through the margin `d_add`?

::::{dropdown} Answer

```
years = d_add / rate = 1.5 / 0.345 = 4.3
```

A little over four years: much closer to eucalyptus than to beech.
::::

2. Beech in the 1,201–1,400 m belt: shaded slope – 615 trees, 0.122 m/year; sunny slope – 155 trees, 0.029; 'all winds' – 7 trees, 0.139. Calculate the weighted mean and the simple mean of the three numbers. Which of them is correct, and why?

::::{dropdown} Answer

```
weighted = (615 * 0.122 + 155 * 0.029 + 7 * 0.139) / (615 + 155 + 7)
         = (75.03 + 4.50 + 0.97) / 777 = 0.104
simple   = (0.122 + 0.029 + 0.139) / 3 = 0.097
```

The correct one is 0.104. The simple mean puts seven trees on a level with six hundred.
::::

3. In how many years would eucalyptus (0.439 m/year) and beech (0.117 m/year) pass through the whole distance of 4.30 m that the regulation requires for a 400 kV line?

::::{dropdown} Answer

```
years_eucalyptus = 4.30 / 0.439 = 9.8
years_beech      = 4.30 / 0.117 = 36.8
```

Ten years against thirty-seven. The distance in the regulation is the same, but the time in hand differs almost fourfold.
::::

## Notes and sources

1. Real Decreto 223/2008 (Royal Decree), ITC-LAT 07, sections 5.2 (table 15) and 5.12.1; official consolidated text BOE-A-2008-5269: https://www.boe.es/eli/es/rd/2008/02/15/223/con – 2 December 2026. Explanations: Guía técnica de aplicación ITC-LAT 07, Ministry of Industry, April 2019, revision 2: https://industria.gob.es/Calidad-Industrial/seguridadindustrial/instalacionesindustriales/lineas-alta-tension/Paginas/lineas-alta-tension.aspx
2. MITECO. Cuarto Inventario Forestal Nacional, Principado de Asturias, table 926 «Media del incremento anual de altura por formación arbolada, especie, clase diamétrica, altitud y exposición», file `33-926.xls`. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html – our calculation, 1 December 2026.
3. Principado de Asturias. Índice de tablas y mapas del IFN4 Asturias. https://www.asturias.es/documents/4911212/4919385/20240117-IFN4-indice-tablas-mapas.pdf/ee7edde7-e40f-7331-a482-58a1b76ba5ee – 1 December 2026.
4. Instituto Geográfico Nacional. Especificaciones técnicas PNOA: 2010, version 100113; 2012, version 120117; rows «Precisión general altimétrica» and point density. PDF read 1 December 2026. https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas
5. CNIG, Instituto Geográfico Nacional. MDT02, 2nd coverage, sheets MTN25 0078-3 and 0103-1; elevations on a 2 m grid within the frame X 270,000–278,000, Y 4,759,000–4,767,000 (EPSG:25830); our calculation, 1 December 2026. https://centrodedescargas.cnig.es – «Obra derivada de MDT02-cob2 2015-2021 CC-BY 4.0 scne.es».
6. Repository of the tool: https://github.com/ElviraGD-lab/canopy-growth – `README.md`; read 1 December 2026.
