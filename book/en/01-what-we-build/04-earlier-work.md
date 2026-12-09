---
title: "How has forest growth already been measured with repeat LiDAR surveys, and where did people go wrong?"
---

## Where we left off

The task is set: we need a map of the forest height growth rate in metres per year, with an uncertainty interval, by patches of 20–30 m. We have a number to compare against from the inventory: beech in Asturias grows in height by 0.117 m/year, from 3,285 trees. We also know how growth comes out of LiDAR: we build the canopy height from each survey and subtract one from the other. We have three surveys, from the three PNOA coverages. From the first coverage to the third, the density rose from 0.5 to 5 points/m². The main series is the Asturian one, of 2012 and 2024; both surveys were flown in summer, with the forest in leaf.

One question is open: has anyone done this before us, and where did they go wrong?

## What we want to know

Before calculating anything, a scientific project looks at what has already been done. There are two reasons. The first: not to reinvent what already exists. The second matters more: other people's mistakes cost us nothing. If someone subtracted two surveys and got growth twice the real one, we had better know about it in advance.

We will read five studies. We are not interested in everything in them, only in three things: what they measured, how, and where they went wrong. By the end of the lesson we will have a table of 'who – what they measured – with what error' and a short list of what we take from it into our own project.

## Two paths: measure the past or predict the future

We start with a review. A review is a study that gathers and compares other studies on a topic. It is a convenient place to start: it shows the map of the topic straight away.

In 2021 Tompalski and colleagues gathered the studies in which forest growth is estimated from point clouds [1]. They divide all the approaches into two groups:

1. **Measure growth that has already happened**, from two or more surveys. The point clouds themselves, grid cells or individual trees can be compared.
2. **Forecast.** The measured growth is fed into forest growth models, and they calculate what the forest will be like in the future.

The level of detail is also of two kinds: the individual tree or the patch (cell) [1].

Our project belongs to the first group, and our level is the patch. We measure past growth by cells of 20–30 m. We do not need a forecast: the specification asks how fast the forest grows, not what it will become.

## Mistake one: the surveys sit at different heights

Riofrío and colleagues worked in Canada, in the Petawawa research forest in Ontario, a mixed temperate forest [2]. There are four LiDAR surveys there, all in leaf: 2005, 2012, 2016 and 2018. The authors took the 2012 survey as the reference.

First they checked whether the surveys agree where nothing grows. For this they took 4,183 points on roads. The surveys did not agree. The ground of the 2005 survey lay on average 0.36 m higher than that of the 2012 reference survey, the ground of 2016 lay 0.79 m lower and that of 2018 0.08 m higher [2].

After the correction the growth changed a great deal [2]:

| Period | Growth without correction | Growth with correction |
|---|---|---|
| 2005–2018, total | 1.92 m | 2.63 m |
| 2016–2018, per year | 0.63 m/year | 0.33 m/year |

The correction works both ways. Over the thirteen years it added 0.71 m to the growth. But over the short interval 2016–2018 it cut the growth almost by half: the 2016 survey lay lower, and without the correction the forest seemed to grow more than it did. The reason is clear: the survey offset is divided by the number of years. We calculate it ourselves. An offset of 0.79 m divided by 2 years gives 0.40 m/year of false growth or false loss. That is more than three times as much as our beech grows at all. The same offset over 12 years gives 0.066 m/year, and that is still more than half the growth of beech.

```{figure} ../../images/ch01-04-offset-short-long.svg
:alt: The same survey offset of 0.79 m: over 2 years it gives 0.40 m/year of false growth, over 12 years 0.066 m/year

The same survey offset of 0.79 m: over 2 years it gives 0.40 m/year of false growth, over 12 years 0.066 m/year
```

One more honest result from the same study: the plot growth from LiDAR agreed poorly with the growth measured in the field, R² = 0.12 [2]. That is, even after the correction, a plot measured by LiDAR and a plot measured in the field are not the same measurement.

**What we take:** before subtracting surveys, check their heights at places where nothing grows. The shorter the interval, the stricter the check.

## Mistake two: trees lower than they really are

Zhao and colleagues flew four LiDAR surveys over one area in Scotland between 2002 and 2012 [3]. The heights of individual trees from LiDAR agreed well with the field heights (r = 0.94), but were on average 1.5 m lower. They checked 598 trees [3].

We read only the abstract, so we have not checked for ourselves the mechanism the authors name. The explanation we know is set out in the lesson on LiDAR: at low density a pulse often hits the crown from the side rather than at the top, and the tree in the cloud comes out lower than it really is.

From this comes our conclusion, which still has to be tested on our data. The first coverage has 0.5 points/m², the third 5. If the old survey underestimates height more than the new one, the subtraction will show more growth than there really is. The error is then not random but one-sided.

**What we take:** different survey densities bias growth in one direction. This bias has to be estimated, not left in the hope that it will average out.

## Mistake three: instrument and season

Gretler and colleagues compared three surveys in Switzerland, from 2014, 2019 and 2020, made with different instruments at different settings [4]. Canopy height hardly depended on the settings. Measures of crown density, on the other hand, turned out to be very sensitive, most of all to the instrument's pulse repetition frequency (PRF) [4]. This is a preprint: it has not yet been through peer review. So we lean on it with care.

For the season we have an example of our own, a Spanish one. The next section is about it.

**What we take:** our project measures height, not density. According to this study, height is exactly what suffers less from a change of instrument.

## What has already been done with PNOA

In 2026 Tanase and colleagues did what comes closest to our task [5]. Across the whole of mainland Spain they compared the first PNOA coverage (0.5 points/m²) with the second (0.5 to 4 points/m²) [5]. They took forest height as P98: the height below which 98% of the points of a plot lie. The very highest point is not used, because one random point (a bird, a wire) can spoil it.

The results [5]:

- on average across the country, P98 grows by 0.2 m/year;
- in Atlantic forests (Asturias, Cantabria, País Vasco, Navarra) by 0.33 m/year, in Mediterranean ones by 0.12 m/year;
- against inventory field plots surveyed no more than a year after the LiDAR, height is off on average by no more than 0.2 m.

And a mistake that the authors honestly showed. Galicia was excluded from the averages: about half of the region was flown leafless in the first coverage. The growth there came out at 0.8 m/year [5], and that is mostly not growth but leaves that were not there in the first survey.

So here is the season. LiDAR sees a broadleaved forest without its leaves as lower and sparser. If the first survey is a winter one and the second a summer one, the subtraction will show 'growth' that never happened. Beech is broadleaved, so for us this is a direct danger. Our Asturian series of 2012–2024 was flown in summer, in leaf, and avoids this trap.

Now we compare the numbers. According to LiDAR the Atlantic forest grows by 0.33 m/year, according to the inventory beech grows by 0.117 m/year. The difference is almost threefold. It does not have to be an error: they measure different things. The inventory measures one and the same tree. P98 measures a plot, and in a plot crowns close up, young forest grows taller and eucalyptus plantations stand (0.439 m/year, also from our inventory table). But for now this is our explanation, not a checked fact. The question stays open, and we will test it on our area.

## Table of studies and mistakes

| Who | Where, surveys | What they measured | The error and its size | What we take for ourselves |
|---|---|---|---|---|
| Tompalski et al. 2021 [1] | review | ways of estimating growth from point clouds | — | our path: past growth, patch level |
| Riofrío et al. 2022 [2] | Canada, 4 surveys 2005–2018 | height growth of plots | surveys offset in height by up to 0.79 m; without correction, growth for 2016–2018 almost doubled | check surveys at fixed places before subtracting |
| Zhao et al. 2018 [3] | Scotland, 4 surveys 2002–2012 | tree height and growth | tree height 1.5 m below field height (598 trees) | estimate how far the old sparse survey underestimates height |
| Gretler et al. 2026, preprint [4] | Switzerland, 3 surveys 2014–2020 | canopy height and density | density depends strongly on the instrument, height hardly at all | we measure height, not density |
| Tanase et al. 2026 [5] | Spain, PNOA 1 and 2 | P98 growth across the country | half of Galicia leafless → 'growth' of 0.8 m/year | only surveys in leaf; our 2012–2024 series is a summer one |

## What we take and what stays open

We take four rules:

1. Before subtracting, check the surveys for height where nothing grows.
2. Take the difference in density into account: expect underestimated heights from the old sparse survey.
3. Compare only surveys in leaf.
4. Take a long interval. A short one multiplies the error.

The third survey is our defence against the first mistake. If one survey sits higher, the middle point will move off the straight line between the outer two. Riofrío and colleagues found their offsets from roads. We will have both fixed places and a third survey.

Three questions remain open. How far apart in height are our three surveys? How much does the old 0.5 points/m² coverage underestimate the height of beech? What exactly does the P98 of a plot measure, compared with the growth of a tree in the inventory? The answers will come from checks on our data, in due course.

In the studies we read, the first and second PNOA coverages have already been compared across the whole country. The third coverage, a map by patch with an uncertainty interval, and a check with three surveys did not appear in them. We cannot say 'nobody has done it': we read five studies, not all of them.

## Did you know

Tanase and colleagues compared PNOA LiDAR with the GEDI spaceborne laser. In all eight regions where the comparison was made, GEDI showed the forest taller than LiDAR did: on average by 1.9 m in Madrid up to 6.7 m in Asturias [5]. The text of the paper says '+5.9 m', but that average does not follow from its own table 6: the mean of the eight regions is about 3.5 m (our calculation). Global satellite height maps differ from PNOA LiDAR by 2.9–7.8 m on average [5]. For growth of tens of centimetres a year, the satellite is still too coarse, while airborne LiDAR is not.

## Programmer's secrets

Do not read a scientific paper from start to finish. Read the abstract first. Then the table with the data: where, when, what density. Then the results with numbers. And always the section on limitations, usually near the end: there the authors themselves write where their work is weak.

In a PDF, search helps: Cmd+F on macOS and Ctrl+F on Windows. Search for the English words that give an error away: `offset`, `bias`, `leaf-off`, `density`, `excluded`. In the study by Tanase, the word `excluded` leads straight to Galicia.

Newer studies on the topic are found by going forward from an older one. In Google Scholar, under a paper, there is a 'Cited by' link: these are all the papers that cited it later.

## New terms

| Term | In plain words |
|---|---|
| review | a study that gathers and compares other studies on a topic |
| preprint | a paper posted before peer review; it can be read, but should be leaned on with care |
| vertical harmonisation | shifting one survey in height so that fixed places match the reference survey |
| P98 | the height below which 98% of the points of a plot lie |
| leaf-on / leaf-off | a survey in leaf / without leaves |
| PRF (pulse repetition frequency) | how many pulses per second the LiDAR sends out |

## If something goes wrong

**The paper is paywalled, and only the abstract page opens.** Look for the author's version: on the institute's website, in a university repository or as a preprint. The study by Riofrío and colleagues, for example, is available as an open PDF [2].

**A number is taken from the abstract without its conditions.** '0.33 m/year' holds for Atlantic forests, without Galicia, measured as P98, between the first and second coverages. Without these conditions the number is misleading.

**A preprint is taken for a checked result.** A preprint has not been through peer review, and its conclusions may still change. In the table we marked it as such.

**A number from the abstract is not checked against the table.** In the abstract by Tanase and colleagues, the error of 1.6–3.7 m is attributed to PNOA LiDAR heights. But in the results section it is the difference between the satellite map by Su and colleagues and PNOA LiDAR [5]. The '+5.9 m' for GEDI in the abstract does not match table 6 either. So we take numbers from the tables and results and check the abstract against them.

**Different quantities are compared.** The growth of a tree in the inventory and the P98 growth of a plot are different measurements. Before being surprised at the difference, check whether the same thing was measured.

## Your data

If your area is in Spain, find your region in the study by Tanase and colleagues [5]. Figure 1 shows the years and months of the surveys for both coverages, and the results section gives growth by biome. Check two things: whether your forest was flown in leaf in both surveys, and how many years lie between them. If one survey is a winter one and the forest is broadleaved, such surveys must not be subtracted.

Outside Spain, ask your national programme the same two questions: the season of each survey and the interval between them.

## Three questions to think about

1. Why is a height offset of a survey more dangerous over a short interval than over a long one?

::::{dropdown} Answer
Growth is calculated as the height difference divided by the number of years. The survey offset does not depend on the interval, but it is divided by the number of years. Over two years it is divided by 2, over twelve by 12. So over the short interval the same error gives six times as much false growth.
::::

2. Why does our project measure canopy height and not canopy density?

::::{dropdown} Answer
According to the study by Gretler and colleagues [4], density measures depend strongly on the instrument and its settings, especially on the pulse repetition frequency, while height hardly does. Our three coverages were flown with different instruments at different densities. Height is the safer thing to compare between them. The study is still a preprint, so we will check this ourselves.
::::

3. Why did Tanase and colleagues exclude Galicia from the averages?

::::{dropdown} Answer
About half of Galicia was flown leafless in the first coverage. LiDAR sees a broadleaved forest without leaves as lower, so the difference with the second, summer survey showed 'growth' of 0.8 m/year, largely from leaves rather than from growth.
::::

## Three exercises

1. In the Canadian study, the 2016 survey was 0.79 m off the reference. How much false growth per year does such an offset give over an interval of 2 years and of 12 years? Compare with the beech growth of 0.117 m/year.

::::{dropdown} Answer
0.79 / 2 = 0.395 m/year, which is 3.4 times the growth of beech. 0.79 / 12 = 0.066 m/year, which is 56% of the growth of beech. Even over our long interval such an offset would eat up more than half of the growth. So we need the height check of the surveys too.
::::

2. The project's task starts with a margin of a metre and a half to the conductor. In how many years will the forest grow by 1.5 m if we take the beech growth from the inventory, 0.117 m/year, and if we take the growth of Atlantic forests from LiDAR, 0.33 m/year?

::::{dropdown} Answer
1.5 / 0.117 = 12.8 years. 1.5 / 0.33 = 4.5 years. The difference is almost threefold, and for the clearing schedule of a line route that is a huge difference. That is why it is so important to understand what exactly each of these numbers measures.
::::

3. We took three coverages, not two. Which of the mistakes in this lesson does the third survey help to catch, and how?

::::{dropdown} Answer
A height offset of one survey, as in the study by Riofrío and colleagues. If the forest grows steadily, the middle survey should lie on the straight line between the first and the last. If one survey is offset, the middle point will move off the line, and we will see it.
::::

## Notes and sources

1. Tompalski P., Coops N. C., White J. C., Goodbody T. R. H., Hennigar C. R., Wulder M. A., Socha J., Woods M. E. 2021. Estimating changes in forest attributes and enhancing growth projections: a review of existing approaches and future directions using airborne 3D point cloud data. *Current Forestry Reports*. https://doi.org/10.1007/s40725-021-00135-w – abstract and introduction, 7 December 2026.
2. Riofrío J. et al. 2022. *Canadian Journal of Forest Research* 52: 1334–1352. https://doi.org/10.1139/cjfr-2022-0055; open PDF: https://www.cclmportal.ca/sites/default/files/2023-08/cjfr-2022-0055.pdf – 7 December 2026.
3. Zhao K., Suarez J. C., Garcia M., Hu T., Wang C., Londo A. 2018. Utility of multitemporal lidar for forest and carbon monitoring: tree growth, biomass dynamics, and carbon flux. *Remote Sensing of Environment* 204: 883–897. https://doi.org/10.1016/j.rse.2017.09.007 – abstract, 7 December 2026.
4. Gretler et al. 2026. EGUsphere preprint egusphere-2026-1689, discussion opened 31 March 2026. https://doi.org/10.5194/egusphere-2026-1689 – 7 December 2026.
5. Tanase M. A., Martini J. P., Garcia Garcia D., Zavala M. Á., Ruiz-Benito P. 2026. Forest structure and its changes from multi-temporal lidar data: a homogeneously derived database for peninsular Spain. *Annals of Forest Research* 69(1): 3–20. https://doi.org/10.15287/afr.2026.4341; article page: https://afrjournal.org/index.php/afr/article/view/4341 (as of 8 December 2026 the DOI link leads to a journal address that does not work) – full text, tables 1 and 6, Results section, 8 December 2026.
