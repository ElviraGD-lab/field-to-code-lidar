---
title: "¿Qué datos necesita el proyecto y para qué sirve cada uno?"
---

## Dónde lo dejamos

Tenemos el pliego de condiciones, la revisión de trabajos ajenos y el plan de solución de diez pasos: de la ficha de pasadas al complemento. Algunas fuentes ya las hemos abierto. La tabla del inventario la abrimos por el haya. El modelo del terreno, cuando calculamos el desnivel del cuadrado. Las especificaciones técnicas del PNOA, por el error admitido de 0,20 m. Las tablas de pasadas, por las fechas de los seis vuelos. Las propias nubes de puntos con las que vamos a trabajar todavía no están en el disco.

## Qué queremos saber

Qué datos necesita el proyecto. Hay que tomar todo lo que exige el plan, y nada «por si acaso». Y qué hay que anotar de cada conjunto para que dentro de medio año tanto nosotros como cualquier otra persona podamos encontrarlo, obtenerlo, leerlo y usarlo legalmente. El resultado de la lección es la tabla de datos del proyecto.

## De los pasos del plan a los datos

Lo más sencillo es no partir de lo que hay en los centros de descargas, sino del plan. A cada paso le preguntamos: ¿qué necesita a la entrada?

| Paso del plan | Qué necesita | Qué datos lo dan |
|---|---|---|
| 1. Ficha de pasadas | fecha, estación y sensor de cada pasada | tablas de pasadas y documentos sobre los escáneres |
| 2. Alineación | sitios que no crecen; pendientes, porque en una ladera un desplazamiento en planimetría da un error de altitud | las superficies estables las buscamos en las propias nubes; las pendientes las da el modelo del terreno |
| 3. Suelo común | los puntos de suelo de todos los vuelos y una superficie independiente para comprobarlo | nubes de puntos; modelo del terreno MDT02 |
| 4. Revisión de pasadas | lo mismo que los pasos 1–3 | no hacen falta datos nuevos |
| 5. Altura del dosel | las nubes de los seis vuelos sobre el recuadro | nubes PNOA-LiDAR de las tres coberturas, Asturias y Castilla y León |
| 6. Ruido y velocidad | cuánto puede equivocarse cada vuelo | especificaciones técnicas del PNOA |
| 7. Bosque, borde, calle | dónde hay bosque y de qué tipo; dónde están las líneas; dónde desapareció el bosque entre vuelos | mapa forestal; líneas de 400 kV; atlas de perturbaciones del bosque |
| 8. Comprobación en campo | el crecimiento medido sin LiDAR | tabla de crecimiento del inventario IFN4 |
| 9. Ejecución a ciegas | los datos de la segunda zona | ahora no; más abajo explicamos por qué |
| 10. Herramienta | — | no hacen falta datos nuevos |

Salen ocho conjuntos. De seis de ellos ya sabemos de dónde salen. Hay dos nuevos.

**El mapa forestal.** El paso 7 necesita saber dónde hay bosque y cuál es su especie principal. En España es el Mapa Forestal de España a escala 1:25 000, el MFE25. Además, el MITECO indica que este mapa es la base cartográfica del Cuarto Inventario Forestal Nacional, el IFN4 [3]. Así que el mapa y la tabla de crecimiento con la que calculamos el haya hablan el mismo idioma.

**El atlas de perturbaciones del bosque.** Si entre dos vuelos el bosque se taló o se cayó, la diferencia de alturas mezclará el crecimiento con la intervención. Hace falta una capa donde esté marcado cuándo y dónde desapareció el bosque. Para toda Europa esa capa existe: el European Forest Disturbance Atlas. Sus autores son Alba Viana-Soto y Cornelius Senf, de la Universidad Técnica de Múnich, y abarca los años de 1985 a 2023 [5].

## Qué no está en la lista y por qué

**Los datos de la segunda zona, Galicia.** Según el plan, es la ejecución a ciegas: el código y los ajustes se fijan antes de abrir esos datos. Si los tomamos ahora y los miramos, la ejecución ya no será a ciegas. Galicia entrará en la tabla en el capítulo 17.

**Los mapas de altura del bosque por satélite.** En la revisión vimos lo mucho más gruesos que son que el LiDAR: los mapas globales se separan del LiDAR del PNOA 2,9–7,8 m, y GEDI daba el bosque más alto en todas las comunidades comparadas, en Asturias 6,7 m de media. Para un crecimiento de decenas de centímetros al año no sirven.

**Los vuelos que las compañías eléctricas encargan para sus líneas.** Son datos cerrados, y nosotros prometimos que cada número nuestro se puede volver a calcular.

## Cuatro preguntas para cada conjunto

Encontrar los datos es la mitad del trabajo. Dentro de medio año hay que recordar de dónde salen, de qué versión son y qué se puede hacer con ellos. Y quien quiera repetir nuestro trabajo tiene que obtener exactamente lo mismo. Para eso hay en la ciencia una lista corta de principios, FAIR: los datos deben poder encontrarse, obtenerse, leerse junto con otros datos y volver a usarse [9]. Para nosotros son cuatro preguntas:

1. Dónde está el conjunto y cómo se llama: enlace, versión, fecha.
2. Cómo se obtiene: si es libre, si hace falta registrarse.
3. En qué formato y en qué sistema de coordenadas está.
4. Qué se puede hacer con él: licencia y atribución obligatoria.

Las respuestas son las columnas de la tabla de datos.

## Licencias: qué permiten y qué exigen

«Abiertos» no quiere decir «sin condiciones». Nuestros conjuntos tienen condiciones de tres tipos.

**CC BY 4.0 y licencias compatibles con ella.** Es el caso del CNIG (nubes, tablas de pasadas, modelo del terreno), del mapa forestal y del atlas de perturbaciones. Los datos se pueden copiar, modificar y usar, también en trabajos remunerados, si se cita al autor y la licencia. El CNIG distribuye los datos con su propia licencia, compatible con CC BY 4.0, que exige indicar el origen y el titular. La fórmula exacta de la atribución la da el centro en la página de cada cobertura [1]. En la página del mapa forestal la licencia no aparece en absoluto [3]. La encontramos en el catálogo nacional de metadatos IDEE: allí, el MFE25 figura con «Creative Commons Attribution 4.0» [4]. En el atlas de perturbaciones, la licencia está indicada en la propia página: Creative Commons Attribution 4.0 International [5].

**ODbL, en OpenStreetMap.** Aquí las condiciones son dos. La primera es la atribución: hay que mostrar la atribución de OpenStreetMap y decir con claridad que los datos están disponibles con la Open Database License. La segunda es «compartir igual»: si se modifican sus datos o se construye sobre ellos, el resultado solo se puede distribuir con la misma licencia [6]. Para nosotros esto significa que un mapa con sus líneas se puede publicar con la atribución. Pero si precisamos la posición de los apoyos y la publicamos como conjunto de datos, ese conjunto saldrá con ODbL.

**Reutilización según la ley, en el MITECO.** Se refiere al inventario. En la página del IFN no hay una licencia aparte [7]; las reglas están en el aviso legal del ministerio. Los datos se pueden usar sin una autorización especial si se cita la fuente. Los metadatos sobre la fecha de actualización se conservan, y no se modifican ni se suprimen. La base es la Ley 37/2007, sobre reutilización de la información del sector público [8].

## La tabla de datos del proyecto

| Datos | Paso del plan | Quién los publica | Dónde [n] | Formato, sistema de coordenadas | Licencia | Atribución |
|---|---|---|---|---|---|---|
| Nubes PNOA-LiDAR, coberturas 1.ª a 3.ª, Asturias y Castilla y León | 3, 5 | IGN, CNIG | [1] | LAZ; ETRS89 / UTM según el huso; altitudes sobre el nivel del mar | compatible con CC BY 4.0 | fórmula del CNIG, por ejemplo `LiDAR-PNOA-cob1 2012 CC-BY 4.0 scne.es` |
| Tablas de pasadas y documentos sobre los escáneres | 1, 4 | IGN, CNIG | [1] | shapefile, PDF | la misma | la misma |
| Especificaciones técnicas PNOA | 6 | IGN | [2] | PDF | la misma | la misma |
| Modelo del terreno MDT02, 2.ª cobertura | 2, 3 | IGN, CNIG | [1] | ráster de 2 m | la misma | `MDT02-cob2 2015-2021 CC-BY 4.0 scne.es` |
| Mapa forestal MFE25 | 7 | MITECO | [3], [4] | capa vectorial | CC BY 4.0 | MITECO, MFE25 |
| Líneas de 400 kV | 7 | colaboradores de OpenStreetMap | [6] | capa vectorial | ODbL | © OpenStreetMap contributors |
| Atlas de perturbaciones del bosque, versión 2.1.1 | 7 | Viana-Soto, Senf | [5] | ráster; ETRS89-LAEA (EPSG:3035) | CC BY 4.0 | autores, versión, DOI |
| Crecimiento IFN4, tabla 926 | 8 | MITECO | [7] | tabla de Excel | reutilización citando la fuente | Fuente: MITECO, IFN4 |

De dos casillas de la tabla hay que hablar aparte. El sistema de coordenadas del atlas es EPSG:3035 (ETRS89 / LAEA Europe), paneuropeo, y no el mismo que el de nuestras nubes [5]. Para hallazgos así existe la columna «formato, sistema de coordenadas»: es mejor darse cuenta antes de trabajar, no después. Y el atlas ya tiene una versión nueva: la página avisa de que hay disponible una versión más reciente del registro [5]. Qué versión hemos tomado lo anotaremos el día de la descarga.

## Dato curioso

La licencia del mapa forestal no estaba donde se busca. En la página del propio mapa no se dice ni una palabra de ella [3]. En cambio, en el catálogo nacional de metadatos IDEE, ese mismo mapa tiene un registro aparte, y en él están tanto la licencia como la indicación de que no hay restricciones de acceso público al conjunto [4]. Con los datos públicos de España pasa a menudo: la página cuenta qué datos son, y las condiciones de uso están en el catálogo de metadatos.

## Secretos del programador

- **Si no hay licencia en la página, búscala en el catálogo de metadatos.** Para los datos públicos españoles es el catálogo IDEE: el registro del conjunto, apartado de restricciones.
- **La tabla de datos vive junto al código**, en el repositorio de la herramienta. El código y la descripción de sus datos cambian juntos.
- **En el repositorio no se meten los datos, sino la manera de obtenerlos.** Las nubes pesan gigabytes; en el repositorio va de dónde y cómo sacarlas.
- **Escribe la licencia con su código estándar.** Las licencias tienen nombres cortos SPDX: `CC-BY-4.0`, `ODbL-1.0`. Los programas que comprueban licencias entienden precisamente esos.
- **Copia la atribución al pie de la letra**, tal como la pide la fuente, sin contarla con tus palabras.

## Términos nuevos

| Término | Qué es |
|---|---|
| tabla de datos | lista de los conjuntos del proyecto: qué, para qué paso, de dónde, en qué formato y con qué condiciones |
| FAIR | principios: los datos se pueden encontrar, obtener, leer junto con otros y volver a usar |
| licencia | condiciones con las que el autor permite usar los datos |
| CC BY 4.0 | licencia abierta: se puede todo si se cita al autor y la licencia |
| ODbL | licencia abierta de bases de datos: atribución siempre, y la base modificada, con la misma licencia |
| atribución | texto obligatorio que va junto a los datos o al mapa |
| MFE25 | Mapa Forestal de España 1:25 000 |
| atlas de perturbaciones del bosque | capa donde está marcado cuándo y dónde desapareció el bosque |
| catálogo de metadatos | registro donde de cada conjunto se anota qué es, quién lo publica y con qué condiciones |

## Si algo falla

- **Datos «por si acaso».** Si un conjunto no responde a ningún paso del plan, no hace falta.
- **La licencia, «luego».** Antes de publicar ya no habrá quien la recuerde. La anotamos el día en que encontramos el conjunto.
- **La atribución con nuestras palabras.** Contarla con otras palabras puede no cumplir la condición de la licencia.
- **No se ha anotado la versión.** Del atlas de perturbaciones ya hay una versión más nueva que la que hemos descrito. Sin el número de versión, dentro de un año nadie repetirá el resultado.
- **No se ha visto un sistema de coordenadas ajeno.** El atlas está en un sistema paneuropeo, y las nubes, en UTM. Si no se anota, las capas no coincidirán, y buscar la causa llevará mucho tiempo.

## Tus datos

- **Tus pasos.** Apunta los pasos de tu plan y pregúntale a cada uno qué necesita a la entrada.
- **Tus cuatro preguntas.** Para cada conjunto, responde dónde está, cómo se obtiene, en qué formato está y qué se puede hacer con él.
- **Tus atribuciones.** Busca en la página de cada fuente, y si no está ahí, en el catálogo de metadatos, qué atribución pide, y cópiala al pie de la letra.

## Tres preguntas para pensar

1. ¿Por qué construimos la lista de datos a partir de los pasos del plan y no de lo que hay en los centros de descargas?

::::{dropdown} Respuesta
Porque cada conjunto tiene que responder a un paso concreto. Si se parte de los centros de descargas, es fácil coger de más y dejarse lo necesario. Si se parte del plan, cada conjunto tiene su razón y cada paso tiene sus datos.
::::

2. ¿Por qué en la tabla no están los datos de la segunda zona, Galicia?

::::{dropdown} Respuesta
Allí está la ejecución a ciegas: el código y los ajustes se fijan antes de abrir esos datos. Si los tomamos ahora y los miramos, la comprobación dejará de ser a ciegas.
::::

3. ¿En qué se diferencian para nosotros CC BY 4.0 y ODbL?

::::{dropdown} Respuesta
Las dos exigen atribución. CC BY 4.0 se queda ahí. ODbL añade una segunda condición: si modificamos datos de OpenStreetMap y los publicamos como base de datos, tiene que salir con la misma licencia. Un mapa con sus líneas se puede publicar como queramos, pero con la atribución.
::::

## Tres ejercicios

1. Publicamos en un artículo un mapa de la altura del dosel construido con nubes del PNOA, con las líneas de OpenStreetMap por encima. ¿Qué atribuciones hacen falta? ¿Y si publicamos como archivo aparte la posición de los apoyos que hemos precisado?

::::{dropdown} Respuesta
Bajo el mapa hacen falta la atribución del CNIG para los datos con los que está construido (para lo que hemos hecho a partir de las nubes, el CNIG pone delante de la fórmula las palabras `Obra derivada de`) y la atribución de OpenStreetMap indicando su licencia. El mapa en sí es una imagen y no una base de datos, así que no hace falta publicarlo con ODbL. El archivo con los apoyos precisados es una base construida sobre la base de OpenStreetMap, así que sale con ODbL.
::::

2. ¿Qué paso del plan se queda sin datos si no tomamos el atlas de perturbaciones, y a qué error lleva eso?

::::{dropdown} Respuesta
El paso 7, en el que se separa el bosque del borde y de la calle, y el crecimiento, de la intervención. Sin el atlas, una tala entre vuelos se mezclará con el crecimiento. Lo más peligroso es que el bosque se haya cortado y haya vuelto a crecer: la diferencia saldrá pequeña y se parecerá a un crecimiento lento.
::::

3. La densidad de la primera cobertura es de 0,5 puntos/m², y la de la tercera, de 5. ¿Cuántos puntos caen de media en una parcela de 20 × 20 m en cada cobertura?

::::{dropdown} Respuesta

```
area = 20 * 20 = 400 m2
points_cov1 = 0.5 * 400 = 200
points_cov3 = 5 * 400 = 2000
```

200 puntos frente a 2000. Incluso en nuestra parcela más pequeña, el vuelo antiguo tiene dos centenares de puntos, y eso basta para juzgar la altura del dosel.
::::

## Notas y fuentes

1. CNIG. Centro de Descargas: LiDAR — 1ª, 2ª y 3ª Cobertura; MDT02; apartado «Licencia y reconocimiento» y fórmulas de atribución en la página de cada cobertura. https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura — 07.12.2026.
2. PNOA, IGN. PNOA-LiDAR: Especificaciones técnicas. https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas — 01.12.2026.
3. MITECO. Mapa Forestal de España a escala 1:25.000 (MFE25). https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/mapa-forestal-espana/mfe_25.html — 07.12.2026.
4. IDEE, catálogo de metadatos. Mapa Forestal de España 1:25.000 (MFE25), Base Cartográfica del Cuarto Inventario Forestal Nacional (IFN4): restricciones de uso. https://www.idee.es/csw-inspire-idee/srv/spa/xml.metadata.get?uuid=ac11b891-6c6c-4458-b89c-2b73f593d019 — 07.12.2026.
5. Viana-Soto A., Senf C. European Forest Disturbance Atlas, versión 2.1.1, 20.08.2024. Zenodo. https://zenodo.org/records/13333034 — 07.12.2026.
6. OpenStreetMap. Copyright and License. https://www.openstreetmap.org/copyright — 07.12.2026.
7. MITECO. Inventario Forestal Nacional. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html — 07.12.2026.
8. MITECO. Aviso legal (reutilización de la información, Ley 37/2007). https://www.miteco.gob.es/es/atencion-al-ciudadano/aviso-legal.html — 07.12.2026.
9. Wilkinson M. D. et al. 2016. The FAIR Guiding Principles for scientific data management and stewardship. *Scientific Data* 3: 160018. https://doi.org/10.1038/sdata.2016.18 — 07.12.2026.
