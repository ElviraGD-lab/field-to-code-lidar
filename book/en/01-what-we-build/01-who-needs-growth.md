---
title: "1.1. Who needs forest growth rates, and why?"
---

## Where we left off

We know the place – Puerto de Pajares – and we know we're building three tools. The first, `canopy-growth`, calculates how fast forest grows. There's no code yet.

## What we want to know

**The question.** Who will use the growth rate, and what decision will they make with it?

**Our hypothesis.** The regulations for power lines need the height of a tree today. The growth rate is needed to find out *when* a safe tree will become dangerous.

**How we'll check it.** We'll open the regulations and see which quantities they require. Then we'll open the forest inventory and take a real growth rate from it.

## Input data

| Quantity | Value | Source |
|---|---|---|
| Clearance margin of the conductor above the ground, D_add | 5.3 m | ITC-LAT 07, section 5.5 |
| Clearance margin to trees, D_add | 1.5 m | ITC-LAT 07, section 5.12.1 |
| D_el for a 420 kV network | 2.80 m | ITC-LAT 07, table 15 |
| D_el for a 245 kV network | 1.70 m | ITC-LAT 07, table 15 |
| Height growth of beech, Asturias | 0.117 m/year, 3 285 trees | IFN4, table 926 – our recalculation |
| Height growth of eucalyptus, Asturias | 0.44 m/year, 772 trees | IFN4, table 926 – our recalculation |

### Step 1. What the regulations say

The rules for overhead lines in Spain are set out in the instruction ITC-LAT 07. It contains three things we need.

**The first is the distance D_el.** This is the smallest air gap at which no flashover occurs between a live conductor and an earthed object. A tree is an earthed object. **A tree doesn't need to touch the conductor: it only has to come closer than D_el.** For a 420 kV network, table 15 gives 2.80 m; for 245 kV, 1.70 m.

**The second is the height of the conductor above the ground.** At maximum sag, it must be no less than 5.3 + D_el and no less than 6 m.

**The third is trees, section 5.12.1.** It contains two different requirements:

1. *The protection zone.* The strip beneath the outer conductors is widened on each side by 1.5 + D_el, but by no less than 2 m.
2. *Dangerous trees.* Every tree that could reach the conductors in their normal position when it leans or falls must be felled. For this rule, the position of the conductors is set by the temperature load case (section 3.2.3, b).

The second requirement also covers trees **outside the strip**: a tall tree on a slope above the line can reach the conductor from a distance.

The regulations don't set a period for how often trees must be checked. So the line owner decides when to return to a site. That's the decision the growth rate is needed for.

### Step 2. The sketch and the condition

```{figure} ../../images/ch01-01-tree-and-conductor.svg
:alt: A tree of height H at a horizontal distance d from a conductor at height h. L is the distance from the base of the tree to the conductor. Flat ground.
:width: 90%

A tree of height *H* at a horizontal distance *d* from a conductor at height *h*. *L* is the distance from the base of the tree to the conductor. Flat ground.
```

The tree falls like a clock hand around its base. The distance from the base of the tree to the conductor is:

**L = √(d² + h²)**

The tree is dangerous if **H ≥ L − D_el**.

While the tree is shorter than that, it has a margin **m = L − D_el − H**. The tree grows at a rate *v*, and the margin runs out after

**t = m / v**

The regulations ask about *H* today. The formula *t = m / v* answers the line owner's question: in how many years to come back.

### Step 3. Calculating with numbers from the documents

We don't have a made-up tree, so we calculate what we can calculate honestly.

**The conductor height of a 400 kV line** (the highest voltage of a 420 kV network): 5.3 + 2.80 = **8.1 m**. That's more than 6 m, so the condition is met.

**The widening of the protection zone for the same line:** 1.5 + 2.80 = **4.3 m** on each side.

**The growth rate.** Table 926 of IFN4 for Asturias gives the mean annual height growth of trees measured twice: in 1998 and in 2009–2010. Each row of the table is a group of trees: forest type, species, diameter class, altitude above sea level, aspect. For beech there are 341 groups and 3 285 trees. The mean weighted by the number of trees is:

*v* (beech) = **0.117 m/year**

**How many years it takes a tree to grow through the gap D_el = 2.80 m:**

- beech: 2.80 / 0.117 = **24 years**;
- eucalyptus: 2.80 / 0.44 = **6 years**.

### Step 4. A check by a second method

We calculate the mean for beech another way: first by altitude band, then we combine the bands.

| Altitude above sea level, m | Trees | Growth, m/year |
|---|---|---|
| 0–200 | 1 | −0.27 |
| 201–400 | 34 | 0.19 |
| 401–600 | 115 | 0.10 |
| 601–800 | 319 | 0.18 |
| 801–1000 | 647 | 0.11 |
| 1001–1200 | 979 | 0.14 |
| 1201–1400 | 777 | 0.10 |
| 1401–1600 | 413 | 0.05 |

Total trees: 3 285 – not a single row is missing. The weighted mean over the bands: 0.117 m/year. It matches.

## What we found

The hypothesis is half confirmed.

- The regulations do need the height of the tree and the position of the conductor. The growth rate isn't in the regulations.
- But the regulations don't say how often to check. **The growth rate turns a one-off check into a plan: where a tree will become dangerous sooner.**

And one observation we didn't expect. **The mean of 0.117 m/year hides a big difference.** At the altitude of the pass (1 201–1 400 m), beech grows 0.10 m/year, and higher up 0.05. One number for the whole province isn't good enough for our site. The tool has to measure growth on the spot.

### The `canopy-growth` specification on one page

**Input:** PNOA LiDAR point clouds for one site from two or three surveys; the site boundary.

**Output:** a map of canopy growth rate in m/year; an uncertainty interval for each cell; where growth is smaller than the noise, an upper limit 'less than X m/year'; a report on the checks.

**Who needs it:**

| User | Their question |
|---|---|
| line owner | where the margin to the conductor will run out soonest |
| forestry service | how the forest grows by species and altitude, without new fieldwork |
| researcher | whether the old PNOA surveys can be trusted for measuring growth |

**What we provide:** the growth rate with an interval; one and the same method for any site in Spain; open code and all the checks.

**What we don't promise:** the height of an individual tree; the position of the conductor (that's part 3 of the project); a forecast of tree falls; a result where the surveys don't let us tell growth apart from error.

## If something goes wrong

- **Table 926 won't open.** The file is in the old `.xls` format. In Python, the `xlrd` package reads it; in LibreOffice it opens straight away.
- **The mean came out different.** A simple mean over the 341 rows gives the wrong number: one group has 1 tree, another has 60. We need a weight – the number of trees (the NÚM PIES column).
- **The table has negative growth.** That isn't a fault in the file. Height in the field is measured with an error of metres, while growth over 11 years is about a metre. For individual groups, values range from −0.64 to +0.77 m/year. We can only trust the mean over hundreds of trees.

## Your data

- IFN4 tables exist for every province: the first two digits of the file name are the province code (33 – Asturias).
- We find the main species of our own site and our own altitude band in table 926.
- The voltage of our own line → D_el from table 15.

## Summary

New terms: D_el; protection zone; dangerous tree; margin *m*; time *t = m / v*; weighted mean.

New code: none yet. We do have the project's first page – the specification.

## Questions for an engineer

**1. A tree stands outside the protection zone. Can it be dangerous under the regulations?**
Yes. The rule on dangerous trees looks at the height of the tree and its distance from the conductor, not at the edge of the strip.

**2. Why does the condition use L − D_el, not L?**
The flashover happens through the air. The tree is already dangerous at a distance D_el from the conductor.

**3. Why can't we use 0.117 m/year for Puerto de Pajares?**
It's the mean for the whole province. At the altitude of the pass, growth in the same table is 0.10 m/year, and higher up 0.05.

## Exercises

1. From memory, we write down both requirements of section 5.12.1 in our own words.
2. We draw the 'tree and wire' sketch and label *h*, *d*, *H*, *L*.
3. A 220 kV line (245 kV network). We calculate the minimum height of the conductor above the ground and the widening of the protection zone.

*Answer to 3: 5.3 + 1.70 = 7.0 m; 1.5 + 1.70 = 3.2 m.*

## The open question

Beech at the pass grows about 1.2–1.4 m in 12 years. The error of an old LiDAR survey can be the same size. Can we tell growth like that apart from error at all?

## Notes and sources

1. Real Decreto 223/2008, ITC-LAT 07, sections 5.2, 5.5, 5.12.1, table 15. BOE-A-2008-5269. https://www.boe.es/buscar/pdf/2008/BOE-A-2008-5269-consolidado.pdf
2. MITECO. Cuarto Inventario Forestal Nacional, Principado de Asturias, tabla 926 «Media del incremento anual de altura por formación arbolada, especie, clase diamétrica, altitud y exposición».
