---
title: "¿Quién necesita la velocidad de crecimiento del bosque y para qué?"
---

## Dónde lo dejamos

De momento solo tenemos una pregunta: si con las tres coberturas de PNOA se puede medir cuánto ha crecido el bosque junto a Puerto de Pajares y distinguir ese crecimiento del error del vuelo. El repositorio `canopy-growth` está creado, pero dentro solo hay un esqueleto: cinco tests y ni una línea de cálculo.

Con esto es pronto para sentarse a escribir código. Una herramienta que calcula «la velocidad de crecimiento en general» es fácil de escribir y difícil de entregar a alguien: no se sabe qué precisión hace falta, en qué parcelas ni en qué forma. Por eso primero aclaramos quién va a usar ese número y qué va a decidir con él.

## Qué queremos saber

Quién necesita la velocidad de crecimiento del bosque junto a una línea eléctrica y qué decisión se toma con ella. Al final de la lección tendremos una página: el pliego de condiciones de la herramienta, es decir, qué recibe, qué entrega y qué no promete. A partir de aquí comprobaremos cada paso con esa página.

## Una norma en la que no hay tiempo

Lo más fácil es empezar por quien responde de la línea: tiene una norma, y en ella está escrito lo que está obligado a hacer. Es la ITC-LAT 07, apartado 5.12.1 [1]. El documento es largo, hojearlo no sirve de nada, y el apartado se encuentra antes por su número: `Cmd + F` en macOS, `Ctrl + F` en Windows y Linux, y en el cuadro de búsqueda, `5.12.1`.

```{figure} ../../images/ch01-01-itc-lat-07-5-12-1.png
:alt: Apartado 5.12.1 de la ITC-LAT 07, con la fórmula de la distancia

Apartado 5.12.1 de la ITC-LAT 07, con la fórmula de la distancia
```

El apartado tiene dos requisitos, y conviene separarlos desde ya, porque después seguirán caminos distintos.

El primero es la distancia del conductor a los árboles. La norma la compone de dos partes, `Dadd + Del`. `Del` es la distancia eléctrica: más cerca, el aire ya no aguanta la tensión y salta una descarga. Cuanto mayor es la tensión, mayor es; para 400 kV, la tabla del apartado 5.2 da 2,80 metros. `Dadd` es un margen añadido, 1,5 metros, y además la suma entera no puede ser menor de dos metros. Para nuestras líneas salen 4,30.

```{figure} ../../images/ch01-01-clearance-to-trees.svg
:alt: Distancia del conductor al árbol según la norma para 400 kV: Del 2,80 m y margen Dadd 1,5 m, en total 4,30 m; distancias no a escala

Distancia del conductor al árbol según la norma para 400 kV: Del 2,80 m y margen Dadd 1,5 m, en total 4,30 m; distancias no a escala
```

El segundo requisito se refiere a los árboles que no están debajo del conductor, sino a un lado, pero que lo alcanzarían si se inclinan o caen. Hay que talarlos.

Lo más interesante de este apartado no es lo que dice, sino lo que no dice. Los dos requisitos describen un solo momento: si la distancia se cumple hoy, si el árbol alcanza hoy. Pero el bosque crece, y un vano que hoy está limpio dejará de estarlo dentro de unos años. Cuándo exactamente, la norma no lo dice ni puede decirlo, porque para eso hace falta la velocidad con la que el bosque se acerca al conductor. Ese es el número que tenemos que obtener. Y ahora está claro quién lo necesita y para qué: quien responde de la línea, para decidir cuándo volver a cada vano.

## Cuántos años caben en un metro y medio

Antes de medir nosotros el crecimiento, conviene saber cómo suele ser. Nos servirá dos veces. Ahora, para entender si un metro y medio de margen es mucho o poco. Y después, para comprobarnos: si el LiDAR muestra que el haya del puerto gana medio metro al año, el error habrá que buscarlo en nosotros y no en el haya.

Los forestales tienen un número independiente. El Inventario Forestal Nacional (IFN) establece por todo el país parcelas permanentes y al cabo de unos años vuelve a medir en ellas los mismos árboles. La diferencia entre las dos mediciones es el crecimiento. Para Asturias está resumido en la tabla 926 del cuarto inventario; es el archivo `33-926.xls`, donde 33 es el código de la provincia [2], [3].

```{figure} ../../images/ch01-01-ifn4-table-926-beech.png
:alt: Tabla 926 del IFN4 de Asturias, filas del haya (código 071)

Tabla 926 del IFN4 de Asturias, filas del haya (código 071)
```

La tabla es grande: 3678 filas, 55 especies, 16 361 árboles. Una fila no es un árbol, sino un grupo de árboles: una especie, una clase diamétrica, un intervalo de altitud, una ladera. Cuántos árboles hay en el grupo está en la columna `NÚM PIES`, y su crecimiento medio anual en altura, en metros, en `IAHT (m)`.

Con esto se entiende cómo calcular la media de una especie. Lo primero que apetece es tomar la media de la columna `IAHT`; para el haya (código 071, 341 filas) salen 0,125 m/año. Pero entonces una fila con un árbol pesa lo mismo que una fila con cuarenta, y un solo árbol con la punta rota mueve el resultado igual que un grupo entero. Lo correcto es multiplicar cada fila por su número de árboles:

```
rate = sum(n_trees * iaht) / sum(n_trees)
```

Así salen 0,117 m/año con 3285 árboles. La diferencia es de solo ocho milímetros al año, pero en los doce años entre vuelos se acumulan diez centímetros, y nosotros vamos a ir justamente a la caza de centímetros.

Ahora calculamos en cuántos años recorre el bosque el margen `Dadd`. Tomamos el haya, en la media de Asturias y a la altitud del puerto, el roble albar y, para comparar, el eucalipto.

**Datos del cálculo**

| Símbolo | Qué es | Valor | De dónde |
|---|---|---|---|
| `d_add` | margen por encima de la distancia eléctrica | 1,5 m | [1], ap. 5.12.1 |
| `rate` haya | *Fagus sylvatica*, código 071 | 0,117 m/año, 3285 árboles | [2] |
| `rate` haya a 1201–1400 m | lo mismo en el intervalo del puerto | 0,104 m/año, 777 árboles | [2] |
| `rate` roble albar | *Quercus petraea*, código 042 | 0,124 m/año, 694 árboles | [2] |
| `rate` eucalipto | *Eucalyptus globulus*, código 061 | 0,439 m/año, 772 árboles | [2] |

```
years = d_add / rate
```

| Especie | `rate`, m/año | `years` = 1.5 / `rate` |
|---|---|---|
| haya, media de Asturias | 0,117 | 12,8 |
| haya a la altitud del puerto | 0,104 | 14,4 |
| roble albar | 0,124 | 12,1 |
| eucalipto | 0,439 | 3,4 |

El haya recorre el metro y medio en trece o catorce años; el eucalipto, en tres y medio. Para quien planifica la poda y tala, eso ya son calendarios de trabajo distintos.

Pero aquí hay que hacer con honestidad una salvedad. La tabla describe el bosque: árboles de todas las edades, que están en un dosel cerrado y comparten la luz con sus vecinos. Y en la calle de la línea, después de la tala, crece otra cosa: rebrote joven en terreno abierto, que lo más probable es que crezca de otra manera. Cuánto de otra manera, no lo sabemos: en la tabla no está. Por eso nuestros años son un orden de magnitud y no un plazo para un vano concreto. Y por eso en la herramienta habrá que medir el rebrote de la calle aparte del bosque.

## La misma haya crece de formas distintas

Podríamos pararnos aquí: el número está, se toma y se calcula. Pero en la misma tabla se ve por qué no se puede. Repartimos el haya por altitud sobre el nivel del mar [2]:

| Intervalo de altitud | Árboles | `rate`, m/año |
|---|---|---|
| 1001–1200 m | 979 | 0,143 |
| 1201–1400 m | 777 | 0,104 |
| 1401–1600 m | 413 | 0,050 |

Entre el intervalo de abajo y el de arriba hay solo seiscientos metros de altitud, y el crecimiento cae casi a la tercera parte. Y los tres intervalos están en nuestro cuadrado: el terreno sube allí de 704 a 2029 metros [5].

Y si tomamos un solo intervalo, 1201–1400 metros, y lo dividimos por laderas, la diferencia es aún mayor. En la umbría el haya gana 0,122 m/año (615 árboles); en la solana, 0,029 (155 árboles). Por qué es así es una pregunta para los selvicultores, y no vamos a entrar en ella. A nosotros nos importan otras dos cosas. La primera: en las solanas hay cuatro veces menos árboles en la muestra, y en ese número se puede confiar menos. La segunda, la principal: si a una misma altitud el crecimiento se multiplica por cuatro de una ladera a otra, y la línea va justamente por laderas, la media de la provincia no dice casi nada de un vano concreto. Hace falta un mapa donde cada parcela tenga su número. Las parcelas de inventario no dan ese mapa: son demasiado pocas. El LiDAR, en cambio, ve todo el bosque de forma continua, y ese es el sentido de usarlo.

## El árbol que cae

El segundo requisito de la norma, el de los árboles que caen, es el que más cerca le queda a un topógrafo: es geometría pura. El árbol cae como una aguja de reloj: la base se queda en su sitio y la punta describe un arco de radio igual a la altura del árbol. Por tanto, alcanzará el conductor si su altura no es menor que la distancia de la base al conductor:

```
distance_to_conductor = sqrt(d_horizontal^2 + dz^2)
tree reaches the conductor if  tree_height >= distance_to_conductor
```

- `d_horizontal`: distancia en horizontal del árbol al conductor;
- `dz`: diferencia de altitud entre el conductor y la base del árbol;
- `tree_height`: altura del árbol.

Todavía no podemos poner números: las alturas de los árboles y de los conductores solo saldrán de la nube de puntos. Pero algo se ve ya en la propia fórmula. Tomamos dos árboles a la misma distancia horizontal de la línea, uno ladera arriba y otro ladera abajo. En el de abajo, el conductor cuelga muy por encima de la base: se suman la altura a la que cuelga el conductor y la subida de la ladera, y `dz` es grande. En el de arriba, la ladera se come la altura a la que cuelga el conductor, que queda casi al nivel de la base, y `dz` está cerca de cero. Por eso el árbol de arriba solo tiene que llegar de lado, y alcanza con mucha más facilidad. En una línea de montaña hay muchísimos árboles así por encima de los conductores.

```{figure} ../../images/ch01-01-falling-tree-slope.svg
:alt: Dos árboles a la misma distancia horizontal del conductor: el de abajo en la ladera no lo alcanza, el de arriba sí; el arco es el recorrido de la copa al caer

Dos árboles a la misma distancia horizontal del conductor: el de abajo en la ladera no lo alcanza, el de arriba sí; el arco es el recorrido de la copa al caer
```

Y el tiempo entra así: la altura del árbol crece, la distancia al conductor sigue igual.

```
years_until_reach = (distance_to_conductor - tree_height) / rate
```

De modo que también el segundo requisito de la norma depende del mismo número que el primero.

## Quién más va a usar esto

A quien responde de la línea, la velocidad de crecimiento le dirá cuándo volver a un vano y por qué vanos empezar. El servicio forestal necesita el mismo mapa para lo suyo: dónde gana el bosque y dónde está parado. La tercera parte de nuestro proyecto, el modelo de riesgo, necesita la altura del bosque a lo largo de la línea no solo ahora, sino también dentro de unos años. Y a quienes vuelan el país desde un avión les viene bien saber qué vuelos antiguos sirven para comparar y cuáles no.

## Qué construimos

Ahora reunimos el pliego de condiciones. Casi todos sus puntos los hemos deducido ya a lo largo de la lección.

La velocidad de crecimiento hace falta por parcelas y no como una sola cifra para la provincia: lo ha mostrado el haya, que crece de formas distintas en laderas vecinas. Lo pequeñas que pueden ser las parcelas lo decide el vuelo antiguo. Las primeras coberturas de PNOA se volaron con una media de 0,5 puntos de first return (primer retorno) por metro cuadrado [4]. En una parcela de 25 por 25 metros son unos trescientos puntos: suficientes para juzgar la altura del dosel y demasiado pocos para separar un árbol individual. De ahí las parcelas de 20–30 metros y el honesto «el árbol individual no lo prometemos».

El bosque, el borde de la calle y el rebrote de la calle hay que calcularlos por separado: la tabla de los forestales describe solo el bosque, y cómo crece el rebrote después de la tala no lo sabemos.

Cada número debe ir con su incertidumbre, y esta es la razón. Miramos el intervalo más alto del haya.

**Datos del cálculo**

| Símbolo | Qué es | Valor | De dónde |
|---|---|---|---|
| `rate` | haya, intervalo 1401–1600 m | 0,050 m/año | [2] |
| `years` | temporadas de crecimiento entre los vuelos de 2012 y 2024 | 12 | — |
| `rmse_z` | error de altitud admitido en el vuelo de 2012 | 0,20 m | [4] |
| | en bosque cerrado y en pendientes fuertes | hasta 3 × `rmse_z` | [4] |

```
growth       = rate * years = 0.050 * 12 = 0.60 m
error_forest = 3 * rmse_z   = 3 * 0.20   = 0.60 m
```

El crecimiento de doce años es exactamente igual al error que se le permite al vuelo en un bosque así. Allí puede que sencillamente no veamos el crecimiento. Entonces la respuesta honesta no es «cero», sino «menos de tantos centímetros al año; estos vuelos no pueden decirlo con más precisión». Por eso el límite superior también es un resultado de la herramienta.

Y lo último: los vuelos los hicieron contratistas distintos, en años distintos, con sensores distintos e incluso en estaciones del año distintas. Una sola pasada mala puede estropear una parcela entera, así que comprobamos cada pasada por separado y anotamos si sirve.

| | |
|---|---|
| **Entrada** | dos o tres vuelos de PNOA de una misma zona; metadatos del vuelo; límites de la zona |
| **Salida** | mapa de la velocidad de crecimiento de la altura del bosque, m/año, con intervalo de incertidumbre, por parcelas de 20–30 m |
| | ficha de cada pasada del vuelo: sirve, está corregida o está excluida, y por qué |
| | informe: dónde se puede confiar en el número y dónde no |
| **Damos** | la velocidad por parcelas, por separado para el bosque, el borde de la calle y el rebrote de la calle |
| | el límite superior «el crecimiento es menor de X m/año» allí donde el crecimiento no se ve por debajo del error |
| **No prometemos** | el crecimiento de un árbol individual |
| | la causa del crecimiento |
| | sustituir los vuelos que las compañías encargan para sus líneas |
| | una previsión más allá de prolongar la velocidad medida |

## Dato curioso

De las 341 filas del haya en la tabla 926, hay 47 con crecimiento negativo. Suman 287 árboles. Una fila de la tabla no es un árbol, sino un grupo de árboles de la misma clase diamétrica, la misma franja de altitud y la misma exposición, y en la fila figura el crecimiento medio del grupo. Así que en esos 47 grupos los árboles, según las mediciones, se han hecho más bajos de media: no necesariamente cada uno, pero en conjunto sale un número negativo. Los árboles, claro, no encogen. En algún caso se rompió la punta, pero lo más frecuente es que sea simplemente un error. La altura de un haya de veinte metros se mide desde el suelo con una precisión peor que su crecimiento de varios años, y en un árbol lento la diferencia entre dos mediciones se va con facilidad a negativo. Es decir, los forestales con el hipsómetro resuelven el mismo problema que nosotros con el láser: buscan un cambio pequeño debajo de un error grande. Lo consiguen porque los árboles son muchos y el error es conocido. Nosotros iremos por el mismo camino.

## Secretos del programador

- **Busca por el número, no por la palabra.** La palabra «árbol» aparece decenas de veces en la norma; `5.12.1`, una.
- **El código de la especie es más fiable que el nombre.** El filtro por `071` no falla, mientras que en `Fagus sylvatica` puede haber un espacio de más u otra grafía.
- **El código es texto, no un número.** Si la hoja de cálculo convierte `071` en `71`, el filtro deja de encontrar el haya. La columna de códigos la mantenemos en formato de texto.
- **De dónde sale un número lo anotamos en ese mismo minuto**: archivo, columna, filtro. Una semana después ya no hay quien lo recuerde.

## Términos nuevos

| Término | Qué es |
|---|---|
| `Del` | distancia eléctrica: no se puede estar más cerca del conductor por la descarga a través del aire |
| `Dadd` | margen por encima de `Del` en la norma, 1,5 m |
| vano | tramo de línea entre dos apoyos contiguos |
| velocidad de crecimiento, `rate` | cuántos metros al año gana la altura |
| media ponderada | media en la que cada grupo cuenta tantas veces como árboles tiene |
| exposición | hacia dónde mira la ladera: umbría o solana |
| rebrote de la calle | árboles jóvenes que crecen en la calle de la línea después de la tala |
| `rmse_z` | error de altitud admitido en el vuelo según las especificaciones técnicas de PNOA |
| pliego de condiciones | página donde está escrito qué recibe la herramienta, qué entrega y qué no promete |

## Si algo falla

- **Media sin ponderar.** En lugar de 0,117 sale 0,125. Comprobación: la suma de árboles de las filas seleccionadas debe ser 3285.
- **Se ha perdido el cero del código de la especie.** El filtro por `071` no encuentra nada. Miramos cómo está escrito el código en la propia celda.
- **Se han mezclado los dos requisitos de la norma.** 4,30 m es la distancia entre el conductor y el árbol. Para el árbol que puede caer el requisito es otro, y en él no aparece ese número.
- **Se ha tomado el signo de `dz` por su significado.** En la fórmula va al cuadrado, el signo no cambia nada. Lo que importa es cuánto está el conductor por encima o por debajo de la base.
- **Se ha tomado el crecimiento de la tabla por un plazo para el vano.** La tabla describe el bosque, no el rebrote bajo la línea.

## Tus datos

- **Tu línea.** Busca en el apartado 5.2 de la norma el `Del` para la tensión de tu línea y calcula `1.5 + Del`.
- **Tu provincia.** La tabla 926 existe para cada provincia; el código está en el nombre del archivo. Calcula la media ponderada de la especie principal de tu zona y compárala con Asturias.
- **Tu ladera.** Reparte la especie por intervalos de altitud y por exposición. Si el crecimiento se multiplica por varias veces, como en nuestro caso, una sola cifra para la provincia no basta.

## Tres preguntas para pensar

1. La norma ya manda talar los árboles que alcanzarían el conductor. ¿Por qué eso no basta para decidir por qué vano empezar?

::::{dropdown} Respuesta
La norma mira un solo momento y no dice cuándo dejará de cumplirse la distancia. En una línea de montaña hay miles de árboles que «alcanzarían», y sin la velocidad de crecimiento todos son igual de peligrosos. El orden aparece cuando se sabe dónde llegará el bosque al conductor en tres años y dónde en trece.
::::

2. El haya tiene en Asturias un crecimiento medio de 0,117 m/año. ¿Por qué no se puede tomar ese número sin más y no hacer el mapa?

::::{dropdown} Respuesta
Porque dentro de nuestro cuadrado el crecimiento se multiplica por varias veces: por altitud, de 0,143 a 0,050 m/año, y a una misma altitud, por exposición, de 0,122 a 0,029. La media de la provincia es correcta para la provincia, pero la línea va por laderas concretas.
::::

3. En la tabla hay 47 filas donde el crecimiento medio del haya es negativo: el grupo de árboles se ha hecho de media «más bajo». ¿Qué dice esto de nuestro problema con el LiDAR?

::::{dropdown} Respuesta
Que el crecimiento de un árbol lento puede ser menor que el error con el que se mide su altura, tanto desde el suelo como desde el avión. En una sola medición no se puede confiar. El sentido aparece cuando las mediciones son muchas y el error es conocido. Esa es la pregunta de nuestro libro.
::::

## Tres ejercicios

Todavía no hay lecciones anteriores, así que los tres ejercicios son de esta.

1. El pino radiata (*Pinus radiata*, código 028) gana en Asturias 0,345 m/año (655 árboles). ¿En cuántos años recorre el margen `d_add`?

::::{dropdown} Respuesta

```
years = d_add / rate = 1.5 / 0.345 = 4.3
```

Algo más de cuatro años: mucho más cerca del eucalipto que del haya.
::::

2. Haya en el intervalo 1201–1400 m: umbría, 615 árboles, 0,122 m/año; solana, 155 árboles, 0,029; «todos los vientos», 7 árboles, 0,139. Calcula la media ponderada y la media simple de los tres números. ¿Cuál es la correcta y por qué?

::::{dropdown} Respuesta

```
weighted = (615 * 0.122 + 155 * 0.029 + 7 * 0.139) / (615 + 155 + 7)
         = (75.03 + 4.50 + 0.97) / 777 = 0.104
simple   = (0.122 + 0.029 + 0.139) / 3 = 0.097
```

La correcta es 0,104. La media simple pone siete árboles a la par de seiscientos.
::::

3. ¿En cuántos años recorrerían el eucalipto (0,439 m/año) y el haya (0,117 m/año) toda la distancia de 4,30 m que la norma exige para una línea de 400 kV?

::::{dropdown} Respuesta

```
years_eucalyptus = 4.30 / 0.439 = 9.8
years_beech      = 4.30 / 0.117 = 36.8
```

Diez años frente a treinta y siete. La distancia de la norma es una sola, pero el margen de tiempo casi se multiplica por cuatro.
::::

## Notas y fuentes

1. Real Decreto 223/2008, ITC-LAT 07, apartados 5.2 (tabla 15) y 5.12.1; texto consolidado oficial BOE-A-2008-5269: https://www.boe.es/eli/es/rd/2008/02/15/223/con — 02.12.2026. Aclaraciones: Guía técnica de aplicación ITC-LAT 07, Ministerio de Industria, abril de 2019, revisión 2: https://industria.gob.es/Calidad-Industrial/seguridadindustrial/instalacionesindustriales/lineas-alta-tension/Paginas/lineas-alta-tension.aspx
2. MITECO. Cuarto Inventario Forestal Nacional, Principado de Asturias, tabla 926 «Media del incremento anual de altura por formación arbolada, especie, clase diamétrica, altitud y exposición», archivo `33-926.xls`. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html — cálculo propio, 01.12.2026.
3. Principado de Asturias. Índice de tablas y mapas del IFN4 Asturias. https://www.asturias.es/documents/4911212/4919385/20240117-IFN4-indice-tablas-mapas.pdf/ee7edde7-e40f-7331-a482-58a1b76ba5ee — 01.12.2026.
4. Instituto Geográfico Nacional. Especificaciones técnicas PNOA: 2010, versión 100113; 2012, versión 120117; filas «Precisión general altimétrica» y densidad de puntos. PDF consultado el 01.12.2026. https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas
5. CNIG, Instituto Geográfico Nacional. MDT02, 2.ª cobertura, hojas MTN25 0078-3 y 0103-1; altitudes sobre la malla de 2 m en el recuadro X 270 000–278 000, Y 4 759 000–4 767 000 (EPSG:25830); cálculo propio, 01.12.2026. https://centrodedescargas.cnig.es — «Obra derivada de MDT02-cob2 2015-2021 CC-BY 4.0 scne.es».
6. Repositorio de la herramienta: https://github.com/ElviraGD-lab/canopy-growth — `README.md`; consultado el 01.12.2026.
