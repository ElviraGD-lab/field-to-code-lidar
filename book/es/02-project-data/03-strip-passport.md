---
title: "¿Qué se sabe de cada pasada del vuelo?"
site:
  hide_footer_links: true
---

## Dónde lo dejamos

Sobre nuestro cuadrado de 8 por 8 km junto a Puerto de Pajares hay seis vuelos del PNOA, dos en cada cobertura: el asturiano y el leonés. Las 186 hojas de estos vuelos están en el disco, repartidas en tres carpetas: `pnoa_cov1`, `pnoa_cov2` y `pnoa_cov3`. El cuadrado está definido en el sistema ETRS89 / UTM, huso 30 norte (EPSG:25830): X de 270 000 a 278 000 m, Y de 4 759 000 a 4 767 000 m. Las altitudes del terreno en él van de 704 a 2029 m.

Las fechas de los vuelos sobre el cuadrado ya las conocemos, salvo una: en la segunda cobertura de Asturias la fecha del vuelo no está anotada. El primer paso del plan de solución es la ficha de pasadas: la fecha, la estación y el sensor de cada pasada. Por los trabajos que hemos leído sabemos además otra cosa: el vuelo antiguo poco denso rebaja la altura de los árboles más que el nuevo. Así que no nos basta con saber cuándo se voló, sino también con qué densidad.

## Qué queremos saber

Una hoja de la nube es un cuadrado en el mapa, pero el avión vuela por pasadas. Una pasada es una franja de puntos tomada de una sola vez, y cada una tiene su día, su altura de vuelo y su sensor. Todo eso lo publica el CNIG junto con las nubes, en forma de tablas de pasadas.

En esta lección descargamos esas tablas para nuestros seis vuelos y aclaramos qué hay escrito en ellas y en qué unidades. Después, con esos números calculamos dos cosas que en las tablas no están: qué ancho tiene cada pasada sobre el terreno y cuántos puntos da por metro cuadrado. De paso quedará claro qué pasadas tocan nuestro cuadrado y qué es lo que no está en las tablas en absoluto.

Al final de la lección tendremos la ficha de los seis vuelos, una fila por vuelo.

## Dónde está la información de las pasadas

En la página de cada cobertura del centro de descargas del CNIG hay un menú de contenido auxiliar. En él hay tres archivos comprimidos: las especificaciones técnicas, «Calibraciones y fechas» y la documentación con el archivo `LEEME.txt` [1], [2], [3]. Las especificaciones técnicas ya las leímos cuando nos ocupamos de la precisión. Ahora necesitamos el archivo del medio, uno por cobertura:

| Cobertura | Archivo | Tamaño |
|---|---|---|
| 1.ª | `Calibraciones_y_fechas_LIDAR_1_cobertura.zip` [4] | 45 MB |
| 2.ª | `Calibraciones_y_fechas_LIDAR_2_cobertura.zip` [5] | 768 MB |
| 3.ª | `Calibraciones_y_fechas_LIDAR_3_cobertura.zip` [6] | 196 MB |

El archivo se descarga con un simple clic en la opción del menú. No hace falta registrarse: es un solo archivo, no una cesta de hojas. El segundo es grande porque contiene todos los lotes de la segunda cobertura de toda España. Cada archivo lo descomprimimos en una carpeta con el mismo nombre.

```{figure} ../../images/ch02-03-cnig-auxiliary-menu.png
:alt: Página de la primera cobertura en el centro de descargas del CNIG, con el menú de contenido auxiliar abierto y sus tres opciones

Página de la primera cobertura en el centro de descargas del CNIG, con el menú de contenido auxiliar abierto y sus tres opciones
```

Dentro de los archivos hay carpetas por lotes. Necesitamos seis de ellas:

| Vuelo | Carpeta dentro del archivo | Tabla de pasadas | Informes de calibración del escáner |
|---|---|---|---|
| Asturias, 1.ª | `2012_Asturias/` | `2012_ASTURIAS_info-pasadas` | no hay |
| León, 1.ª | `2010_CyL_NW/` | `2010_CyL_NW_info-pasadas` | `SN048_ALS50_Calibration_Report_290410.pdf`, `SN073_ALS50_Calibration_Report_290410.pdf` |
| Asturias, 2.ª | `Calibraciones_y_fechas_LIDAR_2C/2021_ASTURIAS-2020/` | `VL_graf_plan_AST_tray` | `VL_cal-sen_AST_optech_prime_feb_2020.pdf`, `VL_cal-sen_AST_optech_T2000_dic_2020.pdf` |
| León, 2.ª | `Calibraciones_y_fechas_LIDAR_2C/CYL/2021_CyL_NW/` | `VL_graf_real_CYL-NW_tray` | `VL_cal-sen_CYL-NW_optech_T2000_dic_2020.pdf` |
| Asturias, 3.ª | `Calibraciones_y_fechas/2024_ASTURIAS/` | `etrs89_utm29n_PNOA_2024_GAL-AST_Lineas_VLC_Ejecutado` | cuatro informes de los escáneres 5060463 y 5060489, de enero de 2023 a abril de 2025 |
| León, 3.ª | `Calibraciones_y_fechas/2025_CASTILLA Y LEON/` | `VL_graf_real_CYL_tray` | `VL_cal-sen_CYL_5060466 - July 2024.pdf`, `VL_cal-sen_CYL_5060503 - July 2024.pdf` |

En la segunda y la tercera cobertura, las tablas están más adentro, en la subcarpeta `03_TRAYECTORIAS`, y los informes, en `01_CALIBRACIONES`.

Cada tabla de pasadas es un shapefile: varios archivos con el mismo nombre y distintas extensiones. En el `.shp` están las líneas, una por pasada: es el eje de la pasada, el camino del avión sobre el terreno. En el `.dbf` está la tabla, una fila por pasada. Los demás archivos son auxiliares, por ejemplo el `.prj`, con el sistema de coordenadas. La tabla `.dbf` la abre cualquier programa SIG, pero las líneas no se pueden ver sin un programa así. Al SIG todavía no hemos llegado. Por eso las filas de todas las pasadas que tocan nuestro cuadrado las hemos copiado a una tabla corriente, `pajares_strips.csv` [7]. Se abre con cualquier programa de hojas de cálculo, y en cada fila se indica de qué archivo comprimido y de qué archivo está sacada.

```{figure} ../../images/ch02-03-strips-table.png
:alt: El archivo pajares_strips.csv en un programa de hojas de cálculo: las primeras filas, vuelos Asturias 2012 y León 2010, con las columnas height_m, fov_deg, prf_khz, speed y source

El archivo pajares_strips.csv en un programa de hojas de cálculo: las primeras filas, vuelos Asturias 2012 y León 2010, con las columnas height_m, fov_deg, prf_khz, speed y source
```

## Qué hay escrito de cada pasada

Las seis tablas las hicieron seis contratistas distintos, y cada uno tiene sus propios nombres de columna. Pero el sentido es casi siempre el mismo, y una vez entendido, podremos leer la ficha de cualquier vuelo del PNOA.

**Número de pasada.** Una pasada casi siempre tiene varias denominaciones. En la tabla de Asturias 2012, la pasada 71 se llama a la vez `071_120716_172818`: el número, la fecha 16.07.2012 y la hora de inicio, 17:28:18. En León 2025, la pasada aparece como `1181_20250926_111722` y `01181_20250926_111722`. Es la misma pasada, solo que los distintos campos los llevan personas distintas. En las propias nubes, cada punto lleva también anotado el número de pasada. Cuál de estos números es el que figura allí lo veremos cuando abramos el archivo de la nube.

**Fecha.** Los campos se llaman `Fecha`, `VOLADO`, `FECHA_AAM`, y están escritos igual: año, mes y día seguidos, por ejemplo `20250926`. Encontramos una excepción: en el plan de la segunda cobertura de Asturias no hay fecha en absoluto. Volveremos a él.

**Avión y escáner.** El avión figura por su tipo (`C-421`) o por su matrícula (`EC-ERS`, `F-HVEY`). El escáner a veces está anotado con mucho detalle. En la tabla leonesa de 2010 se llama `ALS_50_073_290410`: un aparato Leica ALS50 con el número de serie 073, calibrado el 29.04.2010. El informe de calibración con ese número y esa fecha está al lado, en la misma carpeta. La calibración es la comprobación del aparato sobre un campo de calibración con puntos conocidos: cuánto está girado el escáner respecto a la unidad inercial y a qué distancia está de la antena GNSS. Sin esos números, los puntos no caerían en su sitio. Para nuestros seis vuelos importa una cosa: qué aparato, y con qué calibración, voló cada pasada.

**Altura de vuelo.** Se llama `Ho_media`, `HO`, `ALTITUD_ME`. Es la altitud del avión sobre el nivel del mar, no sobre el terreno. La tabla de Asturias 2012 tiene dos campos de altura a la vez, `Ho_media` y `he_media`, y sobre nuestro cuadrado el segundo es 56,1–56,5 m mayor que el primero. A un topógrafo esta diferencia le resulta conocida. `Ho` es la altitud ortométrica, desde el nivel del mar, y `he`, la elipsoidal, desde el elipsoide en el que trabaja el GNSS. La diferencia entre ellas es la ondulación del geoide sobre el elipsoide, `N = h − H` [8]. En las demás tablas no se dice qué altura está anotada. Para nuestros cálculos es poco: 56 m son alrededor del 4 % de la altura sobre el terreno en Asturias 2012 (1382 m, el cálculo está más abajo) y del 2–3 % en los demás vuelos, que volaron más alto. En ese mismo porcentaje se equivocarían el ancho de la pasada y la densidad.

```{figure} ../../images/ch02-03-heights-geoid.svg
:alt: Las dos alturas de un mismo avión, la elipsoidal `he` desde el elipsoide y la ortométrica `Ho` desde el geoide, cercano al nivel del mar; entre el elipsoide y el geoide, sobre nuestro cuadrado, hay unos 56 m

Las dos alturas de un mismo avión, la elipsoidal `he` desde el elipsoide y la ortométrica `Ho` desde el geoide, cercano al nivel del mar; entre el elipsoide y el geoide, sobre nuestro cuadrado, hay unos 56 m
```

**Campo de visión (FOV).** El escáner mueve el haz de un lado a otro, en sentido transversal al vuelo. El ángulo entre las posiciones extremas del haz es el campo de visión. Según las tablas, va de 26° en León 2010 a 60° en Asturias 2012.

**Frecuencia de pulsos (PRF)**: cuántos pulsos por segundo envía el láser. Aquí es donde más difieren las tablas, y una misma magnitud está escrita de cuatro maneras: `70 Khz` como texto, `68200` (hercios), `700` (kilohercios) y `1100000` (otra vez hercios). Las distinguimos por el valor: un número de más de varios miles son hercios. En nuestra tabla todos los valores están pasados a kilohercios. Al lado está la frecuencia de oscilación del espejo (`scan_hz`): cuántas veces por segundo recorre el haz la pasada de un borde al otro.

**Velocidad.** Solo en una tabla están escritas las unidades: `120 kts`, 120 nudos. En las demás hay solo números: 150, 159.4, 120. Que también son nudos se puede comprobar con la propia tabla. En León 2021, para la pasada 171 están anotados el principio y el final del eje y la hora de inicio y de fin. Un eje de 89 885 m recorrido en 1091,7 s da 82,34 m/s. Un nudo es una milla náutica por hora, 1852/3600 m/s [9], así que 82,34 m/s son 160,0 nudos. En la tabla pone `160.0`. Por tanto, son nudos.

**Solape**: en qué porcentaje se superponen las pasadas vecinas. Solo está anotado en la segunda y la tercera cobertura: 15–18 %.

## Una pasada es una franja, no una línea

La línea del shapefile es el eje, el camino del avión. Pero los puntos caen en una franja alrededor del eje. El ancho de esa franja lo fijan dos números: la altura sobre el terreno y el campo de visión.

En la figura de abajo, la pasada aparece en un corte transversal al vuelo: el avión vuela alejándose de nosotros, «hacia dentro de la página». Va a una altura `h_agl` sobre el terreno (height above ground level). El haz se desvía de la vertical la mitad del campo de visión, `fov/2`, hacia cada lado, y sobre el terreno se aleja del eje a derecha e izquierda. La altura del avión sobre el terreno no la da la tabla: en ella está la altitud sobre el nivel del mar, `h_asl`, y a esa hay que restarle la altitud del terreno, `z_ground`.

```{figure} ../../images/ch02-03-strip-cross-section.svg
:alt: La pasada en un corte transversal al vuelo: el avión, el eje de la pasada debajo, la altura sobre el terreno `h_agl`, las mitades del campo de visión `fov/2` y el ancho de la pasada sobre el terreno `swath`; a la izquierda, la altitud sobre el nivel del mar `h_asl` y la altitud del terreno `z_ground`

La pasada en un corte transversal al vuelo: el avión, el eje de la pasada debajo, la altura sobre el terreno `h_agl`, las mitades del campo de visión `fov/2` y el ancho de la pasada sobre el terreno `swath`; a la izquierda, la altitud sobre el nivel del mar `h_asl` y la altitud del terreno `z_ground`
```

El haz desviado `fov/2` se aleja del eje `h_agl · tan(fov / 2)`: es el cateto del triángulo rectángulo de la figura. Lo mismo hacia el otro lado. El ancho total de la franja es:

```
swath = 2 * h_agl * tan(fov / 2)
h_agl = h_asl - z_ground
```

**Datos del cálculo**

| Símbolo | Qué es | Valor | Unidades | De dónde |
|---|---|---|---|---|
| `h_asl` | altura de vuelo sobre el nivel del mar, media de las 12 pasadas de Asturias 2012 cuyos ejes cruzan el cuadrado | 2749 | m | `pajares_strips.csv` [7], columna `height_m` (campo `Ho_media`) |
| `z_ground` | altitud del terreno: el punto medio del intervalo del cuadrado, 704–2029 m | 1367 | m | altitudes del cuadrado según el modelo del terreno |
| `fov` | campo de visión | 60 | ° | ídem, columna `fov_deg` |

```
h_agl = 2749 - 1367 = 1382 m
swath = 2 * 1382 * tan(30°) = 2 * 1382 * 0.5774 = 1596 m
```

Una pasada de la primera cobertura de Asturias, a la altitud media del cuadrado, tiene unos 1,6 km de ancho.

La fórmula se puede comprobar con los datos de la segunda cobertura de Asturias. En la tabla de este lote no solo está la altura, sino también el ancho: el plan fija una altura sobre el terreno de 2000 m (campo `BASE_ALT`), un campo de visión de 48° y un ancho de pasada de 1781 m (campo `SWATH`). Con la fórmula sale `2 * 2000 * tan(24°) = 1781` m: lo mismo, al metro.

En la montaña hay una particularidad. El avión mantiene una misma altitud sobre el mar, pero el terreno debajo sube y baja. Sobre el fondo del valle, a 704 m, la misma pasada de Asturias 2012 tiene 2361 m de ancho. Sobre una cumbre de 2029 m, solo 831 m. La franja se estrecha sobre las crestas y se ensancha sobre los valles.

```{figure} ../../images/ch02-03-swath-valley-summit.svg
:alt: El mismo avión de Asturias 2012 a 2749 m sobre el mar, sobre el fondo del valle (2045 m sobre el terreno, pasada de 2361 m) y sobre una cumbre (720 m y 831 m)

El mismo avión de Asturias 2012 a 2749 m sobre el mar, sobre el fondo del valle (2045 m sobre el terreno, pasada de 2361 m) y sobre una cumbre (720 m y 831 m)
```

## Qué pasadas caen sobre nuestro cuadrado

De aquí se deduce enseguida que las pasadas de nuestro cuadrado no se pueden contar solo por el eje. El eje puede pasar a cien metros del borde del cuadrado, y la franja tocarlo de todos modos. Por eso buscamos las pasadas así: tomábamos el eje y lo ensanchábamos hasta la franja con el terreno a la altitud más baja del cuadrado, 704 m. Así la franja sale lo más ancha posible, y no se pierde ninguna pasada.

Por sus ejes cruzan el cuadrado 45 pasadas de los seis vuelos, y con sus franjas lo tocan otras 11. En total son 56 pasadas, y todas están en la tabla [7]: la columna `axis_crosses_frame` indica si el eje cruza el cuadrado, y `axis_distance_m`, a cuántos metros está de él.

En la figura se ve con el vuelo leonés de 2010, dibujado con las coordenadas reales de los ejes de su tabla.

```{figure} ../../images/ch02-03-strips-over-frame.svg
:alt: Pasadas del vuelo León 2010 sobre nuestro cuadrado, vistas desde arriba: los ejes de las pasadas 44–52 del 26.10.2010 y sus franjas, y la pasada transversal TR-09 del 20.10.2010; en la esquina noroeste del cuadrado no hay ningún eje

Pasadas del vuelo León 2010 sobre nuestro cuadrado, vistas desde arriba: los ejes de las pasadas 44–52 del 26.10.2010 y sus franjas, y la pasada transversal TR-09 del 20.10.2010; en la esquina noroeste del cuadrado no hay ningún eje
```

Estas 11 pasadas no han añadido fechas nuevas, salvo una. La pasada `TR-09` es transversal: no se voló de oeste a este, como las demás, sino de norte a sur, y es del 20 de octubre, no del 26. Su eje pasa 681 m al oeste del cuadrado. Si el terreno debajo está a 704 m de altitud, la franja entra en el cuadrado 150 m. Si está a 1367 m, solo 2 m.

La figura muestra también algo que no esperábamos. Los ejes de las pasadas 44–48 empiezan solo hacia X ≈ 272 200, dos kilómetros al este del borde del cuadrado. La esquina noroeste, de unos 2 por 4 km, no la cruza ningún eje de este vuelo, y las franjas solo entran en ella por los bordes. Si en esa esquina hay puntos y de qué día son, por la tabla de pasadas no se puede saber. Es lo primero que comprobaremos cuando abramos las nubes: si la esquina resulta vacía o volada otro día, para León 2010 habrá que aplicar allí reglas propias.

## Cuántos puntos por metro cuadrado

Ahora la segunda magnitud que no está en las tablas: la densidad. Miramos la pasada desde arriba y tomamos un segundo de vuelo. En ese segundo el avión recorre `speed` metros, y la franja cubre un rectángulo de `speed` de largo y `swath` de ancho. En ese mismo segundo el láser envía `prf` pulsos, y el espejo los reparte en zigzag a lo ancho de la franja. De cada pulso vuelve al menos un retorno, el primero.

```{figure} ../../images/ch02-03-density-one-second.svg
:alt: Un segundo de vuelo, visto desde arriba: un rectángulo de `speed × 1 s` de largo y `swath` de ancho, con el zigzag del barrido y los puntos de los pulsos dentro; no está a escala

Un segundo de vuelo, visto desde arriba: un rectángulo de `speed × 1 s` de largo y `swath` de ancho, con el zigzag del barrido y los puntos de los pulsos dentro; no está a escala
```

Por tanto, los primeros retornos por metro cuadrado son:

```
density = prf / (speed * swath)
```

Así es precisamente como definen la densidad las especificaciones técnicas del PNOA. Las especificaciones de 2012 hablan de 0,5 puntos de primer retorno por metro cuadrado dentro de una sola pasada, sin los puntos del solape con las pasadas vecinas [10].

**Datos del cálculo**

| Símbolo | Qué es | Valor | Unidades | De dónde |
|---|---|---|---|---|
| `prf` | frecuencia de pulsos | 70 000 | 1/s | `pajares_strips.csv` [7], columna `prf_khz` (70 kHz) |
| `speed` | velocidad del avión: 120 nudos × 1852/3600 | 61,73 | m/s | ídem, columna `speed`; nudo [9] |
| `swath` | ancho de pasada a la altitud media, cálculo de arriba | 1596 | m | cálculo de arriba |

```
density = 70000 / (61.73 * 1596) = 0.71 points/m2
```

La exigencia para este vuelo es de 0,5 puntos/m² [10], [11], y nuestro cálculo da 0,71. Hay una segunda comprobación. Las especificaciones traducen 0,5 puntos/m² en una distancia entre puntos de no más de 1,41 m [10]: es `1 / sqrt(0.5)`. Nosotros tenemos `1 / sqrt(0.71) = 1.19` m, también dentro del límite.

Este cálculo es grueso, y hay que tenerlo presente. No tiene en cuenta el solape de las pasadas vecinas, donde hay más puntos. Supone que cada pulso llega y vuelve. Y una misma pasada en la montaña no es homogénea: sobre el valle, Asturias 2012 da 0,48 puntos/m², y sobre la cumbre, 1,36. Pero para comparar los vuelos entre sí, esta precisión basta.

Hay también una duda de verdad. Las especificaciones de 2012 permiten planificar un campo de visión de no más de 50° efectivos [10], y en la tabla de Asturias 2012 pone 60°. O bien en el campo está anotado el ángulo total del escáner y este trabajó a 50°, o bien se voló con un ángulo más abierto. Con 50°, la pasada a la altitud media habría tenido 1289 m de ancho, y la densidad, 0,88 puntos/m². Qué ángulo hubo de verdad lo mostrarán los propios puntos: cada uno lleva anotado el ángulo con el que salió el haz.

## Qué no está en las tablas

**Las fechas de la segunda cobertura de Asturias.** En el archivo de este lote solo están las líneas planificadas: en el nombre del archivo pone `plan`, y no `real`, como en el lote leonés vecino. El plan es cómo se pensaba volar, no el registro de cómo se voló. En él no hay ni fecha, ni avión, ni escáner, y los informes de calibración son dos: para dos aparatos Optech distintos, de febrero y de diciembre de 2020. Cuál de ellos voló nuestro cuadrado no se puede saber por el archivo. La fecha del vuelo sigue siendo desconocida. La buscaremos en los propios puntos: cada punto lleva anotado el tiempo GNSS.

**El informe de calibración de Asturias 2012.** En la carpeta del lote, además de la tabla, solo está `zon_AST-CANT.pdf`. El escáner figura como `LiteMapper6800`, sin número de serie, y no tenemos con qué comprobar su calibración.

**La trayectoria real.** En las tablas están el eje de la pasada, la altura y la velocidad, pero no lo que registraba el propio avión: la posición y las inclinaciones segundo a segundo. Esa trayectoria el PNOA no la publica. Para la ficha tampoco hace falta, pero significa que no podremos volver a calcular los puntos desde cero. Si algo del vuelo resulta desplazado, habrá que corregirlo con las propias nubes.

## La ficha de los seis vuelos

Lo reunimos todo en una tabla. La altura sobre el nivel del mar es la media de las pasadas cuyos ejes cruzan el cuadrado. El ancho y la densidad están calculados para el terreno a la altitud media, 1367 m, como arriba.

| Vuelo | Fechas sobre el cuadrado | Avión | Escáner | Altura de vuelo, m | Campo de visión | Frecuencia, kHz | Velocidad, nudos | Ancho de pasada, m | Densidad calculada, puntos/m² | Densidad según las exigencias del lote [11]–[13] |
|---|---|---|---|---|---|---|---|---|---|---|
| Asturias 2012 | 16–17.07.2012, una pasada el 26.08.2012 | Azt | LiteMapper6800 | 2749 | 60° | 70 | 120 | 1596 | 0,71 | 0,5 |
| León 2010 | 26.10.2010; esquina noroeste, sin aclarar | C-421 | Leica ALS50 n.º 073, calibración 29.04.2010 | 4845 y 4300 | 26° y 36° | 68,2 y 79 | 150 | 1606 y 1906 | 0,55 y 0,54 | 0,5 |
| Asturias 2020–21 | no anotada (solo el plan) | — | Optech, uno de los dos | plan: 2000 sobre el terreno | 48° | 200 | — | 1781 (plan) | 1,36 (plan) | 1 |
| León 2021 | 19.07.2021, una pasada el 07.10.2021 | EC-ERS | Optech Galaxy T2000, calibración de diciembre de 2020 | 4410 | 50° | 700 | unos 159 | 2838 | 3,0 | 2 |
| Asturias 2024 | 19.08.2024, dos pasadas el 03.08.2025 | F-HVEY | Optech Galaxy T2000 n.º 5060463 | 3655 | 42° | 500 y 600 | 120 | 1757 | 4,6 y 5,5 | 5 |
| León 2025 | 26 y 30.09.2025 | EC-ERS | Optech Galaxy T2000 n.º 5060503, calibración de julio de 2024 | 3790 | 36,5° | 900 | unos 159 | 1598 | 6,9 | 5 |

En León 2010 y Asturias 2024 hay dos valores: parte de las pasadas se volaron con unos ajustes y parte con otros. La velocidad de León 2021 y 2025 varía en las tablas de una pasada a otra, entre 150 y 165 nudos. Para los dos vuelos hemos tomado 159 nudos: es lo que sale por la longitud del eje y el tiempo en las pasadas que hemos comprobado.

En Asturias 2020–21, el ancho y la densidad son del plan, campos `SWATH` y `AVR_PD`. El plan no da la velocidad, así que la densidad no la podemos calcular nosotros. Si el plan la calculó con la misma fórmula, 1,36 puntos/m² con 200 kHz y un ancho de 1781 m suponen una velocidad de 82,6 m/s, unos 160 nudos, casi como en los vuelos leoneses de 2021 y 2025. De momento es una suposición; la comprobaremos con los puntos.

Lo principal de esta tabla para nuestro proyecto son las dos últimas columnas. De los vuelos antiguos a los nuevos, la densidad se ha multiplicado más o menos por diez: 0,5–0,7 puntos/m² en la primera cobertura y 5–7 en la tercera. Es justo la diferencia por la que el vuelo antiguo puede rebajar la altura de los árboles. Ahora la conocemos en números para cada uno de los seis vuelos. Hasta qué punto coinciden estos números con los puntos reales lo comprobaremos cuando abramos las nubes.

## Dato curioso

La velocidad de la tabla no siempre es la del vuelo. En la pasada 71 de Asturias 2012, un eje de 22 491 m se recorrió en 402,6 s. Son 55,87 m/s, o 108,6 nudos, y en la tabla pone «120 kts». En la pasada 80 del mismo vuelo salen 110,4 nudos. En cambio, en León 2021 el cálculo por el tiempo coincidió con la tabla hasta la décima de nudo. Parece que en la tabla asturiana de 2012 se escribió la velocidad planificada, una sola para todas las pasadas, y en la leonesa de 2021, la real. Para la densidad esto importa: con 109 nudos en lugar de 120, la densidad calculada de Asturias 2012 sube de 0,71 a 0,78 puntos/m².

## Secretos del programador

- **El nombre de una columna no es una promesa.** `DEM_ALT`, en el plan de Asturias, suena a «altitud del modelo del terreno», pero es la altitud del avión sobre el mar. La altura sobre el terreno está en `BASE_ALT`. Comprueba el sentido de un campo con otros campos de la misma fila: el ancho de 1781 m solo cuadró con la altura de 2000 m sobre el terreno.
- **Las unidades, por el valor y recalculando.** Si no hay unidades, busca en la misma tabla una manera de calcular la magnitud por un segundo camino: la velocidad, por la longitud del eje y el tiempo; la frecuencia, por el orden de magnitud del número.
- **Conserva los nombres originales.** En nuestra tabla hay una columna `source`: el archivo comprimido y la ruta del archivo de donde sale la fila. Dentro de medio año, con ella encontrarás en un minuto de dónde ha salido cualquier número.
- **Busca la franja con margen.** Cuando no está claro si una pasada toca la zona, toma el terreno más bajo: la franja sale más ancha, y una pasada de más en la lista es mejor que una perdida.

## Términos nuevos

| Término | Qué es |
|---|---|
| tabla de pasadas | shapefile del CNIG: el eje de cada pasada y una fila con su fecha, avión, escáner y ajustes |
| eje de la pasada | camino del avión sobre el terreno; la línea de la tabla de pasadas |
| ancho de pasada (swath) | ancho de la franja de puntos sobre el terreno: `2 * h_agl * tan(fov / 2)` |
| campo de visión (FOV, field of view) | ángulo entre las posiciones extremas del haz en sentido transversal al vuelo |
| frecuencia de pulsos (PRF, pulse repetition frequency) | cuántos pulsos por segundo envía el láser |
| frecuencia de barrido | cuántas veces por segundo recorre el haz la pasada de un borde al otro |
| altura sobre el terreno (`h_agl`) | altura del avión sobre el terreno que tiene debajo: altitud sobre el mar menos altitud del terreno |
| densidad de puntos | número de puntos de primer retorno por metro cuadrado en una sola pasada |
| calibración del escáner | comprobación del aparato sobre un campo de calibración: giros y desplazamientos del escáner respecto a la unidad inercial y a la antena GNSS |
| ondulación del geoide (`N`) | diferencia entre la altura elipsoidal y la altitud ortométrica, `N = h − H` |
| nudo | milla náutica por hora, 1852/3600 m/s |

## Si algo falla

- **Se han elegido las pasadas solo por el eje.** Entonces se pierden las pasadas que tocan el borde del cuadrado con su franja. Nosotros tenemos 11 así de 56, y una de ellas se voló otro día.
- **Se ha tomado la frecuencia sin unidades.** 68200 y 700, en tablas distintas, son 68,2 y 700 kHz. Si 68200 se toma por kilohercios, la densidad sale mil veces mayor.
- **Se ha tomado la altitud sobre el mar por la altura sobre el terreno.** Entonces el ancho de pasada de Asturias 2012 saldría de 3174 m en lugar de 1596, y la densidad, la mitad.
- **Coordenadas en otro huso UTM.** La tabla de Asturias 2024 está en el huso 29: se ve por el `utm29n` del nombre del archivo y por el campo `HUSO`. En la tabla de Asturias 2012, en las pasadas que cruzan el límite entre husos, el principio está anotado en un huso y el final en otro (campos `Huso_Inici` y `Huso_Final`). Antes de comparar con nuestro cuadrado, lo pasamos todo al huso 30.
- **Se ha tomado el plan por el vuelo realizado.** Un archivo con `plan` en el nombre es una intención, no un registro. De él no se pueden sacar fechas ni aparatos.

## Tus datos

- **Tus pasadas.** En la página de tu cobertura, descarga el archivo de calibraciones y fechas, busca la carpeta de tu lote y apunta, para las pasadas sobre tu zona, la fecha, el escáner, la altura, el campo de visión, la frecuencia y la velocidad.
- **Tus unidades.** Comprueba la velocidad de al menos una pasada por la longitud del eje y el tiempo, si están en la tabla.
- **Tu densidad.** Calcula el ancho de pasada y la densidad para el punto más bajo y el más alto de tu zona, y compáralos con la densidad que exige el lote.

## Tres preguntas para pensar

1. El avión mantiene una misma altitud sobre el mar. ¿Por qué sobre una cumbre hay más puntos por metro cuadrado que sobre un valle?

::::{dropdown} Respuesta
Sobre la cumbre, el avión está más cerca del terreno, `h_agl` es menor, y la franja es más estrecha. En el mismo segundo, el mismo número de pulsos cae en una superficie menor. En Asturias 2012 son 1,36 puntos/m² sobre la cumbre de 2029 m y 0,48 sobre el fondo del valle, a 704 m.
::::

2. ¿Por qué las pasadas que tocan nuestro cuadrado las buscamos por la franja y no por el eje, y qué cambió eso?

::::{dropdown} Respuesta
Los puntos no están en el eje, sino en una franja de entre un kilómetro y medio y tres de ancho. El eje puede pasar de largo junto al cuadrado, y la franja tocarlo. Por los ejes salieron 45 pasadas, y por las franjas, otras 11. Entre ellas está la pasada transversal `TR-09` del 20.10.2010, es decir, otro día de vuelo de León 2010, aunque su franja apenas toca el borde mismo del cuadrado.
::::

3. ¿Por qué de la segunda cobertura de Asturias no sabemos ni la fecha ni el escáner, aunque la tabla de este lote existe?

::::{dropdown} Respuesta
En el archivo solo está el plan: cómo se pensaba volar. En el plan no hay ni fecha, ni avión, ni aparato. Los informes de calibración son dos, para dos escáneres, y cuál voló nuestro cuadrado no se puede saber por el archivo.
::::

## Tres ejercicios

1. La pasada `1221_20250930_103910` del vuelo León 2025: altura de vuelo 3850,555 m, campo de visión 36,5°, frecuencia 900 kHz, velocidad según la tabla 149,7 nudos. Debajo, el terreno está a 1500 m de altitud. Calcula el ancho de pasada y la densidad.

::::{dropdown} Respuesta

```
h_agl   = 3850.555 - 1500 = 2350.6 m
swath   = 2 * 2350.6 * tan(18.25°) = 2 * 2350.6 * 0.3297 = 1550 m
speed   = 149.7 * 1852 / 3600 = 77.01 m/s
density = 900000 / (77.01 * 1550) = 7.54 points/m2
```

Unos 7,5 puntos/m², más de los 5 exigidos. Si se toma la velocidad por la longitud del eje y el tiempo de esta misma pasada, 96 615 m en 1178,1 s, son 159,4 nudos, y la densidad sale de 7,08 puntos/m².
::::

2. El eje de una de las pasadas cruza el punto X = 273 500, Y = 4 761 200 (EPSG:25830). ¿En qué hojas de la primera y de la tercera cobertura cae este punto (solo la esquina del nombre de la hoja)?

::::{dropdown} Respuesta

```
2 km: x_km = floor(273500 / 2000) * 2 = 136 * 2 = 272
      y_km = ceil(4761200 / 2000) * 2 = 2381 * 2 = 4762
1 km: x_km = floor(273500 / 1000) = 273
      y_km = ceil(4761200 / 1000) = 4762
```

En la primera cobertura, `272-4762`, y en la tercera, `273-4762`.
::::

3. En el vuelo Asturias 2024, dos pasadas se volaron el 03.08.2025, y las demás, el 19.08.2024. El haya crece en altura una media de 0,117 m/año. ¿Cuánto crecerá entre esas dos fechas? ¿Se pueden comparar estas pasadas entre sí y ver el crecimiento, si la precisión en altitud de la tercera cobertura es de 10 cm?

::::{dropdown} Respuesta
Entre el 19.08.2024 y el 03.08.2025 hay 349 días, que son 0,955 años. El haya crecerá 0,117 × 0,955 = 0,11 m. Es más o menos lo mismo que el error admitido, 0,10 m. El crecimiento de ese año no se puede distinguir del error, así que las dos fechas las tratamos como un solo vuelo. Pero allí donde están las pasadas de 2025, en la ficha anotamos su propia fecha: al calcular la velocidad de crecimiento en un intervalo de 12 años, un año de diferencia cambia el resultado alrededor de un 8 %: es un año de cada doce.
::::

## Notas y fuentes

1. CNIG. Centro de Descargas: LiDAR — 1ª Cobertura (2008–2015), menú de contenido auxiliar. https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura — 08.12.2026.
2. CNIG. Centro de Descargas: LiDAR — 2ª Cobertura (2015–2021), menú de contenido auxiliar. https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura — 08.12.2026.
3. CNIG. Centro de Descargas: LiDAR — 3ª Cobertura (2022–2025), menú de contenido auxiliar. https://centrodedescargas.cnig.es/CentroDescargas/lidar-tercera-cobertura — 08.12.2026.
4. CNIG. Calibraciones y fechas, LiDAR 1ª cobertura: archivo de 45 153 537 bytes, actualizado el 03.10.2019; carpetas `2012_Asturias`, `2010_CyL_NW`. https://centrodedescargas.cnig.es/CentroDescargas/documentos/Calibraciones_y_fechas_LIDAR_1_cobertura.zip — 08.12.2026.
5. CNIG. Calibraciones y fechas, LiDAR 2ª cobertura: archivo de 767 804 340 bytes, actualizado el 01.10.2026; carpetas `2021_ASTURIAS-2020`, `CYL/2021_CyL_NW`. https://centrodedescargas.cnig.es/CentroDescargas/documentos/Calibraciones_y_fechas_LIDAR_2_cobertura.zip — 08.12.2026.
6. CNIG. Calibraciones y fechas, LiDAR 3ª cobertura: archivo de 195 929 692 bytes, actualizado el 17.11.2026; carpetas `2024_ASTURIAS`, `2025_CASTILLA Y LEON`. https://centrodedescargas.cnig.es/CentroDescargas/documentos/Calibraciones_y_fechas_LIDAR_3_cobertura.zip — 08.12.2026.
7. Tabla de pasadas de los seis vuelos sobre el cuadrado, copiada de los archivos [4]–[6]: 56 pasadas; la fuente de cada fila está en la columna `source`. Repositorio del libro, `code/ch02/pajares_strips.csv`. https://github.com/ElviraGD-lab/field-to-code-lidar/blob/main/code/ch02/pajares_strips.csv — 08.12.2026.
8. Instituto Geográfico Nacional. El nuevo modelo de geoide para España EGM08-REDNAP: relación `N = h − H`. https://datos-geodesia.ign.es/geoide/EGM08-REDNAP_Spain_IGN.pdf — 08.12.2026.
9. BIPM. The International System of Units (SI), 9th edition, tabla 8: milla náutica de 1852 m, nudo de 1852/3600 m/s. https://www.bipm.org/documents/20126/41483022/SI-Brochure-9-EN.pdf — 08.12.2026.
10. Instituto Geográfico Nacional. Especificaciones técnicas PNOA 2012, versión 120117: apartados «Campo de visión transversal (FOV)», «Frecuencia de pulso», «Resolución espacial. Densidad promedio». https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas — 08.12.2026.
11. PNOA, IGN. PNOA-LiDAR: Primera cobertura, tabla de lotes (densidad AST y CYL NW). https://pnoa.ign.es/web/portal/pnoa-lidar/primera-cobertura — 08.12.2026.
12. PNOA, IGN. PNOA-LiDAR: Segunda cobertura, tabla de lotes (densidad AST y CyL-NW). https://pnoa.ign.es/web/portal/pnoa-lidar/segunda-cobertura — 08.12.2026.
13. PNOA, IGN. PNOA-LiDAR: Tercera cobertura, densidad de 5 puntos/m². https://pnoa.ign.es/web/portal/pnoa-lidar/tercera-cobertura — 08.12.2026.
