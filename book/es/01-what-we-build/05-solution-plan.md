---
title: "¿Cómo vamos a resolver el problema?"
---

## Dónde lo dejamos

El problema está escrito en el pliego de condiciones. A la entrada, dos o tres vuelos del PNOA de una misma zona y los metadatos del vuelo. A la salida, un mapa de la velocidad de crecimiento en altura del bosque, en m/año, con su intervalo de incertidumbre, por parcelas de 20–30 m. Lo acompañan la ficha de cada pasada y un informe de dónde se puede confiar en el número. Allí donde el crecimiento no se ve por debajo del error, la herramienta da un límite superior.

Tenemos números para comparar. El haya en Asturias crece en altura una media de 0,117 m/año, y en el piso más alto del haya, 0,050 m/año. El error de altitud admitido en el vuelo de 2012 es de 0,20 m, y en bosque cerrado y en pendientes fuertes, de hasta tres veces ese error.

Sabemos cómo se obtiene el crecimiento: la altura del dosel es la diferencia entre la parte alta del bosque y el suelo, y el crecimiento es la diferencia de las alturas del dosel de dos vuelos dividida entre el número de años. Sabemos también en qué se equivocaron otros: los vuelos están desplazados en altitud, el vuelo antiguo poco denso rebaja los árboles, influyen la estación y el sensor, y un intervalo corto multiplica el error. Queda abierta la pregunta de por qué el LiDAR da 0,33 m/año para los bosques atlánticos y el inventario da 0,117 para el haya.

## Qué queremos saber

Queda un último paso antes de ponernos a trabajar: el plan de solución. Es el camino de las nubes de puntos al mapa, en el que cada paso tiene su razón.

El plan hace falta ahora por dos razones. Sin él, aprenderíamos las herramientas por las herramientas mismas. Con él, cada capítulo siguiente tiene su sitio: da un paso del plan. La segunda razón es que el plan se escribe antes del cálculo. Mientras no hay resultado, no se puede ajustar el plan a él.

Al final de la lección tendremos una tabla «paso, qué error elimina, qué obtenemos, capítulo del libro», y en el pliego de condiciones aparecerá la fila «método».

## El crecimiento es lo que queda

Empezamos con una idea. Cuando restamos la altura del dosel del vuelo antiguo de la del nuevo, la diferencia se compone de muchas partes, y el crecimiento es solo una de ellas:

- el crecimiento real del bosque;
- el desplazamiento de uno de los vuelos en altitud o en planimetría;
- la rebaja de la altura en el vuelo antiguo poco denso;
- la diferencia de estación y de sensor;
- el error del modelo del terreno, si los vuelos tienen suelos distintos;
- las talas y los desbroces entre vuelos;
- el ruido aleatorio, que está en cualquier medición.

El plan de solución es sencillo: cada parte, salvo el crecimiento, o la eliminamos o la medimos. El desplazamiento se elimina con la alineación. La rebaja de la altura se elimina llevando los vuelos a una misma densidad. Las talas se separan del crecimiento. El ruido aleatorio no se puede eliminar: se mide y se muestra como intervalo de incertidumbre. Lo que quede después de esto es el crecimiento.

```{figure} ../../images/ch01-05-difference-parts.svg
:alt: De qué se compone la diferencia de alturas del dosel entre dos vuelos; el crecimiento es solo una de las partes; esquema, los tamaños no son reales

De qué se compone la diferencia de alturas del dosel entre dos vuelos; el crecimiento es solo una de las partes; esquema, los tamaños no son reales
```

Un topógrafo reconocerá aquí un trabajo conocido. Antes de calcular las cotas de un itinerario de nivelación, se comprueba el aparato, se enlaza con las señales de nivelación y se mira el error de cierre. Para nosotros es lo mismo. Las superficies estables, es decir, las carreteras, los tejados y las rocas, que no crecen, hacen de señales de nivelación. Los tres vuelos dan un error de cierre: el vuelo intermedio debe caer sobre la recta entre el primero y el último.

## La hipótesis: crecimiento frente a ruido

El plan tiene que responder a la pregunta que hicimos al principio: si se puede distinguir siquiera el crecimiento del error del vuelo. La respuesta la escribimos de antemano, como hipótesis.

Calculamos con los números que ya tenemos. El haya, a la velocidad media, crecerá en 12 años 0,117 × 12 = 1,40 m. El error admitido en bosque cerrado es 3 × 0,20 = 0,60 m. El crecimiento es más del doble del error, así que debería verse. En el piso más alto del haya, el crecimiento en 12 años es 0,050 × 12 = 0,60 m, exactamente lo mismo que el error. Allí no esperamos una velocidad, sino un límite superior.

```{figure} ../../images/ch01-05-growth-vs-error.svg
:alt: Crecimiento del haya en 12 años frente al error admisible en bosque cerrado: de media 1,40 m frente a 0,60 m, en el piso superior 0,60 m frente a 0,60 m

Crecimiento del haya en 12 años frente al error admisible en bosque cerrado: de media 1,40 m frente a 0,60 m, en el piso superior 0,60 m frente a 0,60 m
```

De momento es una hipótesis. Sus números y umbrales los escribiremos en el capítulo 7, antes de cualquier cálculo, y la comprobaremos en el capítulo 14.

## La cadena de pasos

Antes del primer paso, aprendemos. El capítulo 3 explica cómo mide el LiDAR un punto y con qué precisión. El capítulo 4, el archivo de la nube de puntos. El capítulo 5, PDAL, el programa de procesado de nubes. El capítulo 6, las pasadas del vuelo. El capítulo 7, la previsión antes del cálculo. El capítulo 8, los datos del proyecto en el código. Después vienen los pasos del proyecto:

| N.º | Paso | Qué hacemos | Qué error elimina | Capítulo |
|---|---|---|---|---|
| 1 | Ficha de pasadas | para cada pasada, la fecha, la estación y el sensor | la estación y el sensor: el ejemplo de Galicia, donde el primer vuelo es sin hoja [4]; la densidad del dosel depende del sensor [3] | 9 |
| 2 | Alineación | comparamos los vuelos sobre superficies estables y corregimos el desplazamiento en altitud y en planimetría | desplazamiento del vuelo en altitud, de hasta 0,79 m en el trabajo de Riofrío y sus coautores [1] | 10 |
| 3 | Suelo común | un solo modelo del terreno para todos los vuelos | el error del suelo, que si no pasa al «crecimiento» | 11 |
| 4 | Revisión de pasadas | para cada pasada decidimos si se toma, se corrige o se excluye, según una regla escrita | una sola pasada mala estropea toda la parcela | 12 |
| 5 | Altura del dosel | altura sobre el suelo común; llevamos todos los vuelos a una misma densidad; elegimos con qué altura medimos la parcela | la rebaja de la altura en el vuelo poco denso, −1,5 m en el trabajo de Zhao y sus coautores [2] | 13 |
| 6 | Ruido y velocidad | medimos cuánto «crecimiento» dan los errores solos; trazamos la recta por las tres fechas; calculamos el error de cierre y el intervalo | el ruido aleatorio; el intervalo corto | 14 |
| 7 | Bosque, borde, calle | separamos el crecimiento limpio de las talas y los desbroces | las talas y los desbroces, que se mezclan con el crecimiento | 15 |
| 8 | Comprobación en campo | comparamos nuestras velocidades con el inventario | la pregunta «0,33 frente a 0,117» | 16 |
| 9 | Ejecución a ciegas | el mismo código y los mismos ajustes en una zona de Galicia; el código se fija antes de abrir sus datos | el ajuste del método a medida de Pajares | 17 |
| 10 | Herramienta | complemento para QGIS: se dibuja la zona y se obtienen el mapa, la ficha y el informe | — | 18 |

Aquí el orden importa: los pasos no se pueden cambiar de sitio. La ficha va primero, porque una pasada de invierno puede no servir en absoluto para comparar, y eso conviene saberlo antes de cualquier trabajo. La alineación va antes que el suelo común: si el suelo se monta con vuelos desplazados, el desplazamiento entra en él. El suelo va antes que la altura del dosel, porque la altura se mide desde el suelo. La velocidad se calcula la última: sale después de todas las correcciones, no antes.

Por qué la alineación se hace también en planimetría y no solo en altitud: en una ladera, un desplazamiento lateral se convierte en un error de altitud. En una ladera de 30°, un desplazamiento de 0,3 m da 0,3 × tan 30° ≈ 0,17 m en altitud. Es un cálculo nuestro, y para las montañas del puerto es importante.

## Qué consideramos un éxito

De momento describimos el éxito con palabras; los números aparecerán en el capítulo 7. El proyecto habrá salido bien si:

1. Cada parcela ha recibido o una velocidad con intervalo o un límite superior honesto. No hay huecos sin explicación.
2. El vuelo intermedio cae sobre la recta entre los extremos dentro del ruido.
3. Nuestras velocidades coinciden con el inventario, y allí donde no coinciden, se entiende por qué.
4. En la zona de Galicia, el mismo código sin ajustes da un resultado razonable.
5. Cada pasada tiene una decisión y una razón escrita.

Si algo de esto no sale, también es un resultado. Entonces anotaremos dónde deja de funcionar el método y corregiremos el plan.

## El pliego de condiciones, completado con el método

A la tabla del pliego de condiciones se le añade una fila:

| | |
|---|---|
| **Método** | ficha de pasadas → alineación con superficies estables → modelo común del terreno → revisión de pasadas → altura del dosel con una misma densidad → ruido y velocidad con tres fechas → bosque, borde, calle → comprobación con el inventario → ejecución a ciegas en la segunda zona |

## Dato curioso

Según lo previsto, el PNOA debería volar el país cada cinco años. En la práctica, los intervalos entre coberturas suelen ser más largos [4]. Según las tablas de lotes, la primera cobertura se voló de abril de 2008 a mayo de 2016, y la segunda, de julio de 2015 a octubre de 2021 [7], [8]. Para nuestro problema es más bien una suerte: la serie principal 2012–2024 tiene doce temporadas de crecimiento, y un intervalo largo, como hemos visto, reparte el error entre más años.

## Secretos del programador

El plan se escribe antes que el código, y se escribe de modo que cada paso tenga una entrada y una salida claras. Por ejemplo, a la entrada del paso 2 están las nubes de puntos y las superficies estables, y a la salida, la corrección de cada vuelo. Después, cada paso será una función aparte, y el plan ya te sugiere cómo será.

Guarda el plan en un archivo junto al código. Cuando algo falla en el resultado, el plan te dice en qué paso buscar: si el vuelo intermedio no ha caído sobre la recta, el error está en algún punto de los pasos 1–5, no en el cálculo de la velocidad.

## Términos nuevos

| Término | En palabras sencillas |
|---|---|
| plan de solución | camino de los datos al resultado en el que cada paso elimina o mide un error conocido |
| superficie estable | sitio que no cambia entre vuelos: una carretera, un tejado, una roca; sirve de señal de nivelación para comparar vuelos |
| alineación de vuelos | corrección de un vuelo en altitud y en planimetría para que las superficies estables coincidan |
| modelo común del terreno | un solo modelo del terreno desde el que se mide la altura del dosel en todos los vuelos |
| error de cierre | cuánto se aparta el vuelo intermedio de la recta entre el primero y el último |
| ejecución a ciegas | el mismo código con los mismos ajustes en una zona nueva, cuyos datos no se han visto durante el ajuste |

## Si algo falla

**Se ha tomado el plan por una promesa.** El plan es una hipótesis sobre cómo resolver el problema. Si un paso no funciona, lo cambiamos y anotamos por qué. Así se lleva un trabajo científico.

**Se ha saltado un paso porque los datos «ya son buenos».** Sin alineación ni comprobación no se puede saber si son buenos. En el trabajo de Riofrío y sus coautores los vuelos coincidían en planimetría, pero en altitud se separaban hasta 0,79 m [1].

**Se ha ajustado el método a la propia zona.** Si los umbrales se ajustan hasta que el resultado guste, solo funcionarán aquí. Por eso los umbrales se escriben antes del cálculo, y la segunda zona se abre después de fijar el código.

## Tus datos

Haz una tabla así para tu propio problema. Apunta los errores que conoces por tus datos y por los trabajos ajenos. Frente a cada error, pon el paso que lo elimina o lo mide. Si un error no tiene paso, el plan tiene un agujero. Si un paso no responde a ningún error, pregúntate si hace falta.

## Tres preguntas para pensar

1. ¿Por qué el modelo común del terreno se construye después de alinear los vuelos y no antes?

::::{dropdown} Respuesta
El suelo común se monta con los puntos de todos los vuelos. Si un vuelo está desplazado, su desplazamiento entra en el suelo, y luego ya no se puede separar. Por eso primero se alinean los vuelos y después se construye el suelo.
::::

2. ¿Qué dará la herramienta allí donde el crecimiento sea menor que el ruido?

::::{dropdown} Respuesta
Ni un cero ni un hueco, sino un límite superior: «el crecimiento es menor de tantos centímetros al año; estos vuelos no pueden decirlo con más precisión». También es un resultado, y está escrito en el pliego de condiciones.
::::

3. ¿Para qué se fija el código antes de abrir los datos de Galicia?

::::{dropdown} Respuesta
Para que el método no se pueda ajustar a la segunda zona. Si el código y los ajustes funcionan con datos que no hemos visto durante el ajuste, el método no está ajustado a mano a Pajares.
::::

## Tres ejercicios

1. Estos son cuatro hallazgos en la zona. Una pasada se voló en diciembre. Una carretera se ha separado en altitud 0,4 m entre dos vuelos. Entre los vuelos se taló el bosque de la parcela. El vuelo antiguo tiene 0,5 puntos/m². ¿En qué paso del plan se detecta cada uno?

::::{dropdown} Respuesta
La pasada de diciembre, en el paso 1, ficha de pasadas (estación). La separación en la carretera, en el paso 2, alineación. La tala, en el paso 7, separación del crecimiento limpio y de las intervenciones. El vuelo antiguo poco denso, en el paso 5, altura del dosel con una misma densidad.
::::

2. El haya crece una media de 0,117 m/año. ¿Cuánto crecerá en 12 años y cuántas veces es eso el error admitido en bosque cerrado, 3 × 0,20 m?

::::{dropdown} Respuesta
0,117 × 12 = 1,40 m. El error es 3 × 0,20 = 0,60 m. El crecimiento es 1,40 / 0,60 ≈ 2,3 veces mayor, así que, a la velocidad media, el crecimiento del haya debería verse.
::::

3. La altura del dosel es la parte alta del bosque menos el suelo. La parte alta del bosque no ha cambiado en 12 años, pero el suelo del vuelo nuevo ha quedado 0,3 m más bajo que en el antiguo. ¿Qué «crecimiento» mostrará la resta? ¿Qué velocidad al año es y qué parte del crecimiento del haya?

::::{dropdown} Respuesta
En el vuelo nuevo, la altura del dosel saldrá 0,3 m mayor, y la resta mostrará un crecimiento falso de +0,3 m. En 12 años son 0,3 / 12 = 0,025 m/año, alrededor de una quinta parte del crecimiento del haya (0,025 / 0,117 ≈ 0,21). Por eso todos los vuelos tienen un suelo común.
::::

## Notas y fuentes

1. Riofrío J. et al. 2022. *Canadian Journal of Forest Research* 52: 1334–1352. https://doi.org/10.1139/cjfr-2022-0055; PDF abierto: https://www.cclmportal.ca/sites/default/files/2023-08/cjfr-2022-0055.pdf — 07.12.2026.
2. Zhao K., Suarez J. C., Garcia M., Hu T., Wang C., Londo A. 2018. Utility of multitemporal lidar for forest and carbon monitoring: tree growth, biomass dynamics, and carbon flux. *Remote Sensing of Environment* 204: 883–897. https://doi.org/10.1016/j.rse.2017.09.007 — resumen, 07.12.2026.
3. Gretler et al. 2026. Preprint EGUsphere egusphere-2026-1689. https://doi.org/10.5194/egusphere-2026-1689 — 07.12.2026.
4. Tanase M. A., Martini J. P., Garcia Garcia D., Zavala M. Á., Ruiz-Benito P. 2026. Forest structure and its changes from multi-temporal lidar data: a homogeneously derived database for peninsular Spain. *Annals of Forest Research* 69(1): 3–20, apartado Lidar data y tabla 1. https://doi.org/10.15287/afr.2026.4341; página del artículo: https://afrjournal.org/index.php/afr/article/view/4341 — 08.12.2026.
5. MITECO. Cuarto Inventario Forestal Nacional, Principado de Asturias, tabla 926, archivo `33-926.xls`. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html — cálculo propio, 01.12.2026.
6. Instituto Geográfico Nacional. Especificaciones técnicas PNOA 2012, versión 120117, «Precisión general altimétrica». https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas — 01.12.2026.
7. PNOA, IGN. PNOA-LiDAR: Primera cobertura, tabla de lotes (primer vuelo, CAT; último, AND SW). https://pnoa.ign.es/web/portal/pnoa-lidar/primera-cobertura — 08.12.2026.
8. PNOA, IGN. PNOA-LiDAR: Segunda cobertura, tabla de lotes. https://pnoa.ign.es/web/portal/pnoa-lidar/segunda-cobertura — 08.12.2026.
