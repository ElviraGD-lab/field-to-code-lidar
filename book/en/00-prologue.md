---
title: "Prologue: Forest, snow and wires at Puerto de Pajares"
---

## Why Puerto de Pajares

**Puerto de Pajares is the main pass through the Cantabrian Mountains between Asturias and León. Everything this book is about comes together here, within a few kilometres.**

- **The road.** When a landslide closes the AP-66 motorway, the N-630 over the pass is the only road left between Asturias and León. That's what happened in November 2024.[^1]
- **Winter.** On 31 January 2023 the Pajares-Valgrande weather station recorded −9.3 °C, the lowest temperature anywhere in Asturias that month.[^2]
- **Electricity.** Asturias has 540 km of 400 kV circuits.[^3] Two of these lines cross the pass. The villages around it are supplied by the distribution company Viesgo.[^4]
- **Forest.** Beech grows on the shady slopes, oak on the sunny ones.[^5] The forest comes right up to the lines.

**Slopes, forest, wires, a road and snow – here they're all in one place.**

## What happens here in winter

Let's look at two cases from 2018.

**February 2018.** A storm with snow. Around 10 000 customers are left without power. Asturias's 112 emergency service names the cause: trees are falling and slopes are slipping.[^6] Repairs are slow because the crews can't get through: the same fallen trees are lying across the roads, and the passes are closed by snow. Once the power goes, the phone network goes too – the telecoms stations have lost their supply.[^6]

**October 2018.** Heavy snow falls while the trees are still in leaf. The snow settles on the leaves and the trees come down. Once again, fallen trees block the roads, and the crews can't reach the lines.[^7]

**The same trees both break the wires and stop the crews from reaching them.**

## It's not just Pajares

- **USA.** Vegetation is the most common cause of outages. In extreme events, most of the damage often comes from trees standing outside the right-of-way corridor.[^8] In Virginia, a review of more than 1100 cases found that almost half of the fallen trees had no visible defects before they fell.[^9] So we can't find such a tree by eye.
- **United Kingdom.** Storm Arwen in 2021 left nearly a million homes without power. Most of the damage was caused by wind and by trees on the lines.[^10]
- **Finland.** Trees fall onto lines in the wind or under the weight of wet snow on the trees. In the worst cases, between 100 and 400 thousand customers were left without power for a long time.[^11]

In Spain, the mechanism depends on the place. In Andalucía in winter 2026, the wind brought down 252 conductors, while there were 53 trees on lines.[^12] There, it's the wind itself that breaks the network. In Asturias in 2018, it was wet snow on trees.

**So in northern Spain, the question about power lines is a question about the forest next to them.**

## What the regulations ask, and what they don't

The Spanish regulations for overhead lines, ITC-LAT 07, require trees that are dangerous to the line to be felled. A tree counts as dangerous if it could reach the conductors when it leans or falls.[^13]

The regulations ask: **will the tree reach the wire if it falls?** They don't ask: **will it fall in a storm?** Nor do they ask what the tree will be like in five years' time.

There are a great many such trees along the lines. The company needs an order of priority: which ones to start with. For that, we need to know three things: how fast the forest is growing, where and when storms bring it down, and which trees could reach a wire.

## What already exists

People are working on this. Viesgo is building a vegetation growth model from two LiDAR flights.[^14] Iberdrola is going to test a forecast of damage from falling trees that takes wind into account.[^15] Researchers have calculated forest growth from the national LiDAR surveys for the whole of peninsular Spain.[^16] In Norway, the fall of individual trees along lines is predicted from drone surveys.[^17]

But the companies' data are closed, and their results haven't been published. We haven't found an open tool that anyone can check and repeat on their own site.

**We do the same thing openly, on free national data, with an honest estimate of the error.**

## The Pajares project: three tools

1. **`canopy-growth`** – how fast the forest grows. It calculates the growth rate from repeat national PNOA LiDAR surveys, and says where the older surveys don't allow this.
2. **`storm-forest-damage`** – an open catalogue of storms, forest damage and outages: where the forest fell, and where the power went off on the same days.
3. **`powerline-treefall-risk`** – where the forest is most likely to fall onto the lines, in the wind or under wet snow.

Each tool gives the next one what it needs. Forest growth tells us how tall the trees near the lines are. The catalogue lets us test the risk model on real storms.

## Why we start with forest growth

This book is about the first tool. Spain has surveyed the whole country from the air with LiDAR three times, and these surveys are free. If we compare the height of the forest in two surveys, we get growth.

The difficulty is that the surveys were made for a terrain map, not for forest. Different years, different instruments, different seasons. Beech grows slowly, and an old survey has errors of its own. **Telling growth apart from error is the main task of the whole book.**

We work on two sites. Puerto de Pajares is the hardest place: slow-growing forest and steep slopes. Northern Galicia is a place where the forest grows fast. We build the tool on the first and test it on the second, without tuning anything to fit.

## What we don't promise

- The growth of an individual tree: the old surveys are too sparse for that.
- A replacement for the companies' own flights.
- A decision on which tree to fell. The tool shows where to look first.

**We start with a question: who needs forest growth rates, and why.**

## Notes and sources

[^1]: Diario de León, 11.11.2024 – AP-66 closed by a landslide, N-630 over Pajares the only road. https://www.diariodeleon.es/leon/241111/1678770/nieve-amenaza-bloqueo-asturias-carretera-pajares-alerta-ap-66-cerrada-desprendimiento.html
[^2]: AEMET, Avance climatológico de Asturias, January 2023. https://www.aemet.es/documentos/es/serviciosclimaticos/vigilancia_clima/resumenes_climat/ccaa/asturias/avance_climat_ast_ene_2023.pdf
[^3]: Red Eléctrica, «El sistema eléctrico en Asturias», 2026. https://www.ree.es/sites/default/files/publication/2026/07/downloadable/folleto-asturias-digital.pdf
[^4]: OKDiario, 30.10.2018 (Viesgo customers in Pajares). https://okdiario.com/espana/temporal-deja-sin-luz-tres-dias-mas-4-500-personas-asturias-3291859
[^5]: Beato Bergua S., Marino Alfonso J. L., Poblete Piedrabuena M. Á. 2017, Cuadernos Geográficos 56(1), 26-52.
[^6]: 112 Asturias, February 2018. https://www.112asturias.es/112-asturias-coordinara-actuaciones-para-restablecimiento-suministro-electrico-telefonico
[^7]: La Voz del Trubia, 29.10.2018. https://lavozdeltrubia.es/2018/10/29/somiedo-teverga-y-parte-de-quiros-siguen-sin-luz-por-el-temporal/
[^8]: U.S. Department of Energy, Vegetation Management Resilience Investment Guide, 2024. https://www.energy.gov/sites/default/files/2024-11/111524_Vegetation_Management.pdf
[^9]: Arboriculture & Urban Forestry 52(4), 404-431, 2026. https://doi.org/10.48044/jauf.2026.016
[^10]: Ofgem, report on Storm Arwen. https://ofgem.gov.uk/publications/ofgem-publishes-full-report-following-six-month-review-networks-response-storm-arwen
[^11]: World Energy Council, Severe Storms Finland. https://www.worldenergy.org/assets/downloads/Severe_Storms_Finland_2001_2007_Extreme_Weather_Conditions_DEC19.pdf
[^12]: Endesa, winter 2026. https://www.endesa.com/es/prensa/sala-de-prensa/noticias/sector-energetico/resilencia-red-fenomenos-climaticos-extremos-invierno-2026
[^13]: ITC-LAT 07 (RD 223/2008), section 5.12.1.
[^14]: Viesgo, «Las redes de distribución eléctrica del futuro» (Universidad de Cantabria). https://web.unican.es/centros/minas/Documents/Cursos/Presentacion%20Jornadas%20Mineria%20y%20Energia-Viesgo%20v5.pdf
[^15]: Iberdrola, PERSEO programme. https://www.iberdrola.com/conocenos/nuestro-modelo-innovacion/programa-internacional-startups-perseo/resiliencia-redes-electricas-ante-desastres-naturales
[^16]: Tanase et al. 2026, Annals of Forest Research 69(1). https://doi.org/10.15287/afr.2026.4341
[^17]: Merlin, Gardiner, Solberg 2026, NHESS 26:2461. https://doi.org/10.5194/nhess-26-2461-2026
