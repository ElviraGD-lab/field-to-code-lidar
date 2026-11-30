---
title: "Prólogo. Bosque, nieve y cables en el Puerto de Pajares"
---

## Por qué el Puerto de Pajares

**El Puerto de Pajares es el gran paso de la cordillera Cantábrica entre Asturias y León. Aquí, en unos pocos kilómetros, se junta todo aquello de lo que trata este libro.**

- **La carretera.** Cuando un argayo corta la autopista AP-66, la N-630 por el puerto queda como la única carretera entre Asturias y León. Así pasó en noviembre de 2024.[^1]
- **El invierno.** El 31 de enero de 2023, la estación meteorológica de Pajares-Valgrande marcó −9,3 °C, la temperatura más baja del mes en toda Asturias.[^2]
- **La electricidad.** Asturias tiene 540 km de circuitos de 400 kV.[^3] Dos de esas líneas cruzan el puerto. A los pueblos de alrededor los abastece la distribuidora Viesgo.[^4]
- **El bosque.** En las laderas de umbría crece el haya, y en las de solana, el roble.[^5] El bosque llega hasta pegarse a las líneas.

**Laderas, bosque, cables, carretera y nieve: aquí está todo en el mismo sitio.**

## Qué pasa aquí en invierno

Veamos dos episodios de 2018.

**Febrero de 2018.** Temporal de nieve. Se quedan sin luz unos 10 000 abonados. El 112 Asturias señala la causa: caen árboles y se desprenden laderas.[^6] La reparación va lenta porque las brigadas no pueden llegar: esos mismos árboles caídos están en las carreteras, y los puertos están cerrados por la nieve. Tras la luz se va también el teléfono, porque las estaciones de telefonía se han quedado sin electricidad.[^6]

**Octubre de 2018.** Cae una nevada fuerte cuando los árboles todavía están en hoja. La nieve se posa sobre las hojas y los árboles caen. Las carreteras vuelven a quedar cortadas por árboles caídos, y las brigadas no pueden llegar hasta las líneas.[^7]

**Los mismos árboles que rompen los cables impiden que las brigadas lleguen hasta ellos.**

## No es solo Pajares

- **Estados Unidos.** La vegetación es la causa más frecuente de los cortes. En los fenómenos extremos, el mayor daño lo hacen a menudo los árboles que están fuera de la calle de seguridad.[^8] En el estado de Virginia se analizaron más de 1100 casos: casi la mitad de los árboles caídos no tenía ningún defecto visible antes de caer.[^9] Así que un árbol así no se encuentra a simple vista.
- **Reino Unido.** La borrasca Arwen dejó sin luz en 2021 a casi un millón de hogares. La mayoría de las averías las causaron el viento y los árboles sobre las líneas.[^10]
- **Finlandia.** Los árboles caen sobre las líneas por el viento o por el peso de la nieve húmeda sobre los árboles. En los peores casos, entre 100 000 y 400 000 clientes se quedaron sin luz durante mucho tiempo.[^11]

En España, el mecanismo depende del lugar. En Andalucía, en el invierno de 2026, el viento rompió 252 conductores, y los árboles sobre las líneas fueron 53.[^12] Allí la red la rompe el propio viento. En Asturias, en 2018, la rompía la nieve húmeda sobre los árboles.

**Por eso, en el norte de España, la pregunta por las líneas es la pregunta por el bosque que tienen al lado.**

## Qué pregunta la norma y qué no pregunta

La norma española para las líneas aéreas, la ITC-LAT 07, exige talar los árboles peligrosos para la línea. Se considera peligroso el árbol que, al inclinarse o caer, puede alcanzar los conductores.[^13]

La norma pregunta: **¿alcanzará el árbol el conductor si cae?** No pregunta: **¿caerá en un temporal?** Y tampoco pregunta cómo será ese árbol dentro de cinco años.

A lo largo de las líneas hay muchísimos árboles así. La distribuidora necesita un orden: por cuáles empezar. Para eso hay que saber tres cosas: a qué velocidad crece el bosque, dónde y cuándo lo tumban los temporales, y qué árboles pueden alcanzar el conductor.

## Qué existe ya

Hay quien trabaja en ello. Viesgo está construyendo un modelo de crecimiento de la vegetación a partir de dos vuelos LiDAR.[^14] Iberdrola va a probar una predicción de los daños por caída de árboles que tiene en cuenta el viento.[^15] Unos investigadores han calculado el crecimiento del bosque con las coberturas LiDAR nacionales para toda la España peninsular.[^16] En Noruega predicen la caída de árboles concretos a lo largo de las líneas con vuelos de dron.[^17]

Pero los datos de las compañías son cerrados, y los resultados no se han publicado. No hemos encontrado una herramienta abierta que cualquiera pueda comprobar y repetir en su propia zona.

**Nosotros hacemos lo mismo en abierto, con datos nacionales gratuitos y con una estimación honesta del error.**

## El proyecto Pajares: tres herramientas

1. **`canopy-growth`**: a qué velocidad crece el bosque. Calcula la velocidad de crecimiento a partir de las coberturas LiDAR nacionales repetidas del PNOA y dice dónde las coberturas antiguas no permiten hacerlo.
2. **`storm-forest-damage`**: un catálogo abierto de temporales, daños en el bosque y cortes de luz: dónde cayó el bosque y dónde se fue la luz esos mismos días.
3. **`powerline-treefall-risk`**: dónde es más probable que el bosque caiga sobre las líneas por el viento o por el peso de la nieve húmeda.

Cada herramienta le da a la siguiente lo que necesita. El crecimiento del bosque hace falta para saber la altura de los árboles junto a las líneas. El catálogo hace falta para comprobar el modelo de riesgo con temporales reales.

## Por qué empezamos por el crecimiento del bosque

Este libro trata de la primera herramienta. España ha cubierto tres veces todo el país con LiDAR desde avión, y esas coberturas son gratuitas. Si comparamos la altura del bosque en dos coberturas, obtenemos el crecimiento.

La dificultad es que las coberturas se hicieron para el mapa del relieve, no para el bosque. Años distintos, aparatos distintos, épocas del año distintas. El haya crece despacio, y la cobertura antigua tiene sus propios errores. **Distinguir el crecimiento del error es la tarea principal de todo el libro.**

Trabajamos en dos zonas. El Puerto de Pajares es el lugar más difícil: bosque lento y laderas empinadas. El norte de Galicia es un lugar donde el bosque crece deprisa. La herramienta la construimos en la primera zona y la comprobamos en la segunda, sin ajustar nada para ella.

## Qué no prometemos

- El crecimiento de cada árbol por separado: para eso, las coberturas antiguas tienen muy pocos puntos.
- Sustituir los vuelos propios de las compañías.
- La decisión de qué árbol talar. La herramienta muestra dónde mirar primero.

**Empezamos por una pregunta: quién necesita la velocidad de crecimiento del bosque y para qué.**

## Notas y fuentes

[^1]: Diario de León, 11.11.2024: la AP-66, cortada por un argayo; la N-630 por Pajares, única carretera. https://www.diariodeleon.es/leon/241111/1678770/nieve-amenaza-bloqueo-asturias-carretera-pajares-alerta-ap-66-cerrada-desprendimiento.html
[^2]: AEMET, Avance climatológico de Asturias, enero de 2023. https://www.aemet.es/documentos/es/serviciosclimaticos/vigilancia_clima/resumenes_climat/ccaa/asturias/avance_climat_ast_ene_2023.pdf
[^3]: Red Eléctrica, «El sistema eléctrico en Asturias», 2026. https://www.ree.es/sites/default/files/publication/2026/07/downloadable/folleto-asturias-digital.pdf
[^4]: OKDiario, 30.10.2018 (clientes de Viesgo en Pajares). https://okdiario.com/espana/temporal-deja-sin-luz-tres-dias-mas-4-500-personas-asturias-3291859
[^5]: Beato Bergua S., Marino Alfonso J. L., Poblete Piedrabuena M. Á. 2017, Cuadernos Geográficos 56(1), 26-52.
[^6]: 112 Asturias, febrero de 2018. https://www.112asturias.es/112-asturias-coordinara-actuaciones-para-restablecimiento-suministro-electrico-telefonico
[^7]: La Voz del Trubia, 29.10.2018. https://lavozdeltrubia.es/2018/10/29/somiedo-teverga-y-parte-de-quiros-siguen-sin-luz-por-el-temporal/
[^8]: U.S. Department of Energy, Vegetation Management Resilience Investment Guide, 2024. https://www.energy.gov/sites/default/files/2024-11/111524_Vegetation_Management.pdf
[^9]: Arboriculture & Urban Forestry 52(4), 404-431, 2026. https://doi.org/10.48044/jauf.2026.016
[^10]: Ofgem, informe sobre la borrasca Arwen. https://ofgem.gov.uk/publications/ofgem-publishes-full-report-following-six-month-review-networks-response-storm-arwen
[^11]: World Energy Council, Severe Storms Finland. https://www.worldenergy.org/assets/downloads/Severe_Storms_Finland_2001_2007_Extreme_Weather_Conditions_DEC19.pdf
[^12]: Endesa, invierno de 2026. https://www.endesa.com/es/prensa/sala-de-prensa/noticias/sector-energetico/resilencia-red-fenomenos-climaticos-extremos-invierno-2026
[^13]: ITC-LAT 07 (RD 223/2008), apdo. 5.12.1.
[^14]: Viesgo, «Las redes de distribución eléctrica del futuro» (Universidad de Cantabria). https://web.unican.es/centros/minas/Documents/Cursos/Presentacion%20Jornadas%20Mineria%20y%20Energia-Viesgo%20v5.pdf
[^15]: Iberdrola, programa PERSEO. https://www.iberdrola.com/conocenos/nuestro-modelo-innovacion/programa-internacional-startups-perseo/resiliencia-redes-electricas-ante-desastres-naturales
[^16]: Tanase et al. 2026, Annals of Forest Research 69(1). https://doi.org/10.15287/afr.2026.4341
[^17]: Merlin, Gardiner, Solberg 2026, NHESS 26:2461. https://doi.org/10.5194/nhess-26-2461-2026
