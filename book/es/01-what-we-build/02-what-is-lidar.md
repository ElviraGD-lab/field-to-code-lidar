---
title: "¿Qué es el LiDAR y por qué ve el bosque?"
---

## Dónde lo dejamos

Tenemos una pregunta y una página de pliego de condiciones. Queremos saber con qué rapidez crece el bosque junto a las líneas, y no con un solo número para toda la provincia, sino con un mapa: según la tabla de los forestales, el haya crece de formas muy distintas en laderas vecinas. Con las parcelas de inventario no se puede hacer un mapa, porque son demasiado pocas. Hace falta una forma de medir la altura del bosque en todas partes a la vez, y en el prólogo ya le pusimos nombre: el vuelo con láser desde un avión, el LiDAR. Es hora de entender qué es.

## Qué queremos saber

Cómo mide el LiDAR, qué obtiene en el bosque y por qué ve lo que no ve una fotografía. Al final de la lección estará claro cómo de un vuelo láser sale la altura del bosque y de dos vuelos, su crecimiento.

## Un distanciómetro en un avión

La palabra «LiDAR» es la sigla del inglés *Light Detection and Ranging*, es decir, detección y medición de distancias mediante la luz [1]. A un topógrafo el principio le resulta conocido: el distanciómetro sin prisma de la estación total hace lo mismo. El aparato envía luz, recoge el reflejo y con él determina a qué distancia está el objeto. El LiDAR envía destellos cortos, pulsos, y mide el tiempo que tarda el pulso en llegar al suelo y volver. La luz viaja a una velocidad conocida y recorre el camino dos veces, de ida y de vuelta, así que:

```
range = c * t / 2
```

- `range`: distancia hasta aquello en lo que se reflejó el pulso, en metros;
- `c`: velocidad de la luz, 299 792 458 m/s; es un número exacto, porque a partir de él se define el propio metro [4];
- `t`: tiempo desde que sale el pulso hasta que vuelve, en segundos.

La división entre dos es precisamente esa «ida y vuelta». Si se olvida, todo sale el doble de lejos, y es el error más frecuente en estos cálculos.

Con una distancia sola no basta, hace falta un punto con coordenadas. Aquí el LiDAR ya no se parece a un distanciómetro, sino a una estación total estacionada: desde una estación de coordenadas conocidas, sabiendo la dirección y la distancia, obtenemos las coordenadas del punto. Es el problema geodésico directo. En el LiDAR la estación vuela, y por eso en el avión van tres aparatos: el láser, el escáner que mueve el haz y un receptor especial de señales de satélite [1]. El receptor GNSS dice dónde está el avión. La unidad inercial IMU dice cómo está inclinado el avión. El escáner sabe con qué ángulo salió cada pulso. Juntando todo esto con la distancia y los datos de calibración se obtiene la nube de puntos: cada punto tiene sus coordenadas sobre el terreno y su altitud [1].

El escáner mueve el haz en sentido transversal a la dirección de vuelo, a derecha e izquierda, mientras el avión avanza. Por eso en cada pasada queda bajo el avión una franja de puntos, la pasada. Para cubrir una zona grande, el avión hace muchas pasadas paralelas.

## Qué le pasa al pulso en el bosque

El pulso no es una línea fina, sino una mancha de luz. En su camino hacia el suelo puede encontrarse primero con la parte alta de la copa, después con una rama más baja y luego con el suelo en un claro entre las hojas. De cada una de esas superficies vuelve una parte de la luz. Por eso un solo pulso puede dar no un punto, sino varios: tantos retornos como superficies reflectantes haya en su camino [2]. Los sensores actuales registran hasta cinco retornos por pulso [3].

El primer retorno suele venir del objeto más alto que hay en el camino, que en el bosque es la parte alta de la copa [3]. El último viene a menudo del suelo, pero no siempre. Si el pulso choca con una rama gruesa y no pasa de ahí, su último retorno es de la rama y no del suelo [2]. Y en un bosque muy denso el pulso puede no llegar al suelo en absoluto. Una comprobación sencilla de un curso de formación: si a través de la copa no se ve el cielo, lo más probable es que el láser tampoco llegue al suelo [3].

Por eso el LiDAR ve el bosque de otra manera que una fotografía. En una imagen tomada desde el avión solo se ve lo que está arriba: las copas. Dónde está el suelo debajo de ellas, la imagen no lo dice. El LiDAR, en ese mismo bosque, obtiene puntos de la parte alta de las copas y puntos del suelo en los claros. Y como tenemos lo uno y lo otro, se puede calcular la altura del bosque.

En la figura está todo junto: el avión, la pasada y un pulso que da tres retornos, de la parte alta de la copa, de una rama y del suelo.

```{figure} ../../images/ch01-02-lidar-pulse-forest.svg
:alt: Un pulso láser en un bosque en ladera: la pasada, tres retornos y la altura del dosel

Un pulso láser en un bosque en ladera: la pasada, tres retornos y la altura del dosel
```

## De la nube de puntos al crecimiento del bosque

Una nube de puntos son millones de puntos con coordenadas y altitud, y por sí sola todavía no responde a nuestra pregunta. La respuesta se obtiene en tres pasos.

Primero se seleccionan en la nube los puntos que han caído en el suelo, y con ellos se construye la superficie del terreno, el modelo del terreno. Después, con los puntos más altos, se construye la superficie de la parte alta del bosque. La diferencia entre estas dos superficies en cada lugar es la altura del dosel, es decir, cuánto se eleva la parte alta del bosque sobre el suelo (en la figura es la flecha negra). La ladera no molesta, porque restamos el suelo que hay debajo de cada árbol y no una misma altitud para todos.

Ahora tomamos dos vuelos del mismo sitio hechos con años de diferencia. Calculamos la altura del dosel con cada uno y restamos una de otra. La diferencia, dividida entre el número de años, es la velocidad de crecimiento, el mismo `rate` de la lección anterior, solo que ya no es un número para toda la provincia, sino uno propio para cada parcela de bosque. En una línea, esa es toda la idea de nuestra herramienta.

```{figure} ../../images/ch01-02-growth-two-surveys.svg
:alt: La altura del dosel es la parte superior del bosque menos el suelo en cada lugar; el crecimiento es la diferencia de alturas del dosel de dos vuelos dividida por los años

La altura del dosel es la parte superior del bosque menos el suelo en cada lugar; el crecimiento es la diferencia de alturas del dosel de dos vuelos dividida por los años
```

Las dos partes de esta idea se apoyan en supuestos, y conviene nombrarlos desde ya. La altura del dosel es correcta solo si los pulsos han dado en las puntas mismas de los árboles. Si hay pocos puntos, el láser da a menudo en la copa de lado, y el árbol sale en la nube más bajo de lo que es. De esto hablamos en el prólogo, cuando dijimos que el vuelo antiguo es mucho menos denso que el nuevo. Y el modelo del terreno es correcto solo si han llegado al suelo pulsos suficientes, y en el bosque denso hay que completarlo a trozos. Las dos cuestiones nos acompañarán todo el libro.

Y sobre lo que el LiDAR no sabe hacer. No dirá si es un haya o un roble: mide distancias, no especies. No dirá por qué ha crecido el árbol. Y el propio aparato tiene su precisión: cada distancia y cada coordenada están medidas con un error. Lo grande que es en nuestros vuelos lo sabremos a su debido tiempo.

## Dato curioso

La luz recorre unos 30 centímetros en un nanosegundo. Para que el LiDAR conozca la distancia al centímetro, el tiempo de vuelta del pulso hay que medirlo con una precisión de unos 67 picosegundos: 2 × 0,01 / 299 792 458 ≈ 6,7 · 10⁻¹¹ s. En ese tiempo la luz recorre, de ida y vuelta, dos centímetros. Un aparato que hace esas mediciones decenas de miles de veces por segundo, y además en un avión en vuelo, supone un trabajo serio de relojes y de electrónica.

## Secretos del programador

- **Dividir entre dos.** En la fórmula de la distancia el camino es doble. Cuando algo se calcula «por el tiempo de vuelo», lo primero que comprobamos es si se ha tenido en cuenta la «ida y vuelta».
- **Las unidades en el nombre.** El tiempo del LiDAR es cómodo medirlo en nanosegundos, pero la fórmula espera segundos. Si el nombre lleva la unidad (`t_ns`, `range_m`), la conversión no se pierde.
- **Las constantes exactas, exactas.** La velocidad de la luz la escribimos completa en el código, `299_792_458` (Python permite guiones bajos para leer mejor), y no «3e8»: la diferencia es de unas 0,7 milésimas (0,07 %), y a un kilómetro de distancia son 70 centímetros.

## Términos nuevos

| Término | Qué es |
|---|---|
| LiDAR | vuelo con láser: el aparato envía pulsos de luz y mide la distancia por el tiempo que tardan en volver |
| pulso (pulse) | destello corto del láser |
| distancia (range) | distancia del aparato a aquello en lo que se reflejó el pulso |
| tiempo de vuelo (time of flight) | tiempo desde que sale el pulso hasta que vuelve el retorno |
| GNSS | sistemas de posicionamiento por satélite (GPS y otros) |
| IMU | unidad inercial: mide las inclinaciones y los giros del avión |
| pasada (flight strip) | franja de puntos tomada en una sola pasada del avión |
| retorno (return) | parte del pulso que vuelve de una superficie; el primero suele ser la parte alta de la copa, el último, a menudo el suelo |
| huella (footprint) | mancha de luz del pulso sobre la superficie |
| nube de puntos (point cloud) | conjunto de puntos con coordenadas y altitud |
| modelo del terreno (DTM) | superficie del suelo construida con los puntos de suelo |
| altura del dosel | cuánto se eleva la parte alta del bosque sobre el suelo en un lugar dado |

## Si algo falla

- **Se ha olvidado dividir entre dos.** La distancia sale el doble de la real.
- **Se han puesto nanosegundos como si fueran segundos.** Un error de mil millones de veces; se nota enseguida si se estima el orden de magnitud.
- **Se ha tomado el último retorno por el suelo.** Casi siempre lo es, pero si el pulso se ha quedado atrapado en una copa densa o ha chocado con una rama, el último retorno no es el suelo.
- **Se ha tomado la altitud del punto por la altura del árbol.** La altitud del punto se cuenta desde el nivel del mar, no desde el suelo. La altura del árbol es la diferencia entre la parte alta y el suelo que tiene debajo.

## Tus datos

- **Tu bosque.** Ponte en tu bosque y mira hacia arriba. ¿Se ve el cielo a través de las copas? Donde no se ve, al láser también le cuesta llegar al suelo, y allí el modelo del terreno estará completado.
- **Tu zona.** Piensa si tienes algún sitio donde el bosque crece en ladera. ¿En qué ladera es más importante calcular la diferencia «parte alta del bosque menos suelo» para cada árbol por separado, y no con una sola altitud del suelo para toda la zona?

## Tres preguntas para pensar

1. ¿Por qué el LiDAR ve el suelo bajo el bosque y una fotografía desde el avión no?

::::{dropdown} Respuesta
La fotografía registra solo la luz reflejada desde arriba, es decir, las copas. El LiDAR mide la distancia a cada superficie de la que ha vuelto una parte del pulso. Una parte de los pulsos pasa por los claros entre las hojas y se refleja en el suelo, y por eso en la nube hay puntos de la parte alta de la copa y puntos del suelo.
::::

2. Un pulso ha dado tres retornos. ¿Por qué el último no siempre es el suelo?

::::{dropdown} Respuesta
Porque puede que el pulso no haya llegado al suelo: que haya chocado con una rama gruesa o que haya perdido toda la luz en una copa densa. Entonces el último retorno vino de la rama o del follaje. Por eso los puntos de suelo se seleccionan con un procesado específico y no tomando sin más el último retorno de cada pulso.
::::

3. ¿Cómo se obtiene de dos vuelos láser del mismo sitio la velocidad de crecimiento del bosque y qué puede distorsionarla?

::::{dropdown} Respuesta
Con cada vuelo construimos la superficie del suelo y la superficie de la parte alta del bosque; su diferencia es la altura del dosel. Restamos la altura del dosel del vuelo antiguo de la del nuevo y dividimos entre el número de años. Puede distorsionar el resultado que en un vuelo poco denso el láser no dé en las puntas y los árboles salgan más bajos de lo que son, y que en el bosque denso haya pocos puntos de suelo. A eso se suma que cada vuelo tiene su propio error de medida.
::::

## Tres ejercicios

1. Un ejemplo supuesto: el avión vuela a 1000 m sobre el suelo y el pulso sale directamente hacia abajo. ¿Al cabo de cuántos microsegundos vuelve el retorno del suelo? ¿Y cuánto se equivoca la distancia si el reloj del aparato se equivoca en un nanosegundo?

::::{dropdown} Respuesta

```
t = 2 * range / c = 2 * 1000 / 299792458 = 6.67e-6 s = 6.67 µs
range_error = c * dt / 2 = 299792458 * 1e-9 / 2 = 0.15 m
```

El retorno vuelve al cabo de 6,67 microsegundos. Un nanosegundo de error del reloj son 15 centímetros de error en la distancia.
::::

2. La norma exige mantener 4,30 m entre el conductor de una línea de 400 kV y el árbol. ¿En cuántos años recorrería esa distancia entera un haya a la altitud del puerto, que gana 0,104 m/año?

::::{dropdown} Respuesta

```
years = 4.30 / 0.104 = 41.3
```

Unos cuarenta y un años. No es un plazo para un vano, sino un orden de magnitud: la tabla describe el bosque, no el rebrote de la calle.
::::

3. Haya en el intervalo 1201–1400 m: umbría, 615 árboles, 0,122 m/año; solana, 155 árboles, 0,029 m/año. Calcula la media ponderada de estos dos grupos.

::::{dropdown} Respuesta

```
rate = (615 * 0.122 + 155 * 0.029) / (615 + 155)
     = (75.03 + 4.50) / 770 = 0.103
```

0,103 m/año: casi lo mismo que en la umbría, porque allí hay cuatro veces más árboles.
::::

## Notas y fuentes

1. NOAA, National Ocean Service. What is LIDAR? https://oceanservice.noaa.gov/facts/lidar.html — 02.12.2026.
2. Esri. What is lidar data? — ArcGIS Pro, apartado sobre conjuntos de datos LAS. https://doc.esri.com/en/arcgis-pro/latest/help/data/las-dataset/what-is-lidar-.html — 02.12.2026.
3. Cal Poly Humboldt, curso GSP 216. Lidar data. https://gsp.humboldt.edu/olm/Courses/GSP_216/lessons/lidar/data.html — 02.12.2026.
4. BIPM. The International System of Units (SI), 9.ª edición, 2019: definición del metro a partir de la velocidad de la luz, c = 299 792 458 m/s. https://www.bipm.org/en/publications/si-brochure — 02.12.2026.
5. MITECO. Cuarto Inventario Forestal Nacional, Principado de Asturias, tabla 926, archivo `33-926.xls`, haya: código 071; cálculo propio, 01.12.2026. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html
6. Real Decreto 223/2008, ITC-LAT 07, apartados 5.2 (tabla 15) y 5.12.1; texto consolidado oficial BOE-A-2008-5269: https://www.boe.es/eli/es/rd/2008/02/15/223/con — 02.12.2026. Aclaraciones: Guía técnica de aplicación ITC-LAT 07, Ministerio de Industria, abril 2019, revisión 2: https://industria.gob.es/Calidad-Industrial/seguridadindustrial/instalacionesindustriales/lineas-alta-tension/Paginas/lineas-alta-tension.aspx
