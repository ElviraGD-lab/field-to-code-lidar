---
title: "¿Cómo son las hojas del PNOA y cómo se descargan todas las hojas del proyecto?"
site:
  hide_footer_links: true
---

## Dónde lo dejamos

Tenemos la tabla de datos del proyecto. Su primera fila son las nubes de puntos del PNOA de las tres coberturas, Asturias y Castilla y León, sobre nuestro cuadrado de 8 por 8 km junto a Puerto de Pajares. El cuadrado está definido en el sistema ETRS89 / UTM, huso 30 norte (EPSG:25830): X de 270 000 a 278 000 m, Y de 4 759 000 a 4 767 000 m. Sobre él hay seis vuelos, dos en cada cobertura. En el disco todavía no están.

## Qué queremos saber

Cómo corta el PNOA el país en archivos y qué significa el nombre de cada archivo. Qué archivos cubren nuestro cuadrado. Cómo descargarlos todos con una sola consulta, y no uno a uno, y cómo asegurarnos de que ha llegado todo. Al final de la lección, todas las nubes de puntos del proyecto estarán en el disco.

## Por qué el país está en hojas

La nube de puntos de toda España son cientos de miles de archivos. En la página de la primera cobertura del Centro de Descargas hay 327 609; en la de la segunda, 322 264, y en la de la tercera, 621 035 [1], [2], [3]. Algo así no se descarga ni se abre como un solo archivo. Por eso el país está cortado en cuadrados, y cada cuadrado es un archivo aparte. Lo llamaremos **hoja**.

En la primera cobertura la hoja mide 2 por 2 km [1]. En la segunda, normalmente también 2 por 2 km, pero en los lotes de mayor densidad hay hojas de 1 por 1 km [2]. En la tercera cobertura hay diez veces más puntos, y la hoja se redujo a 1 por 1 km [3].

A un topógrafo esto le resulta conocido por la distribución de hojas de los mapas topográficos: por la numeración de la hoja se sabe enseguida dónde está, y las hojas vecinas se encuentran sin mirar el mapa.

## Leemos el nombre de la hoja

Tomamos una hoja de la primera cobertura de nuestra zona:

```
PNOA_2012_LOTE_AST_270-4760_ORT-CLA-CIR.laz
```

Cómo se lee lo explica el archivo `LEEME.txt`, que el CNIG publica junto con los datos [4]:

| Parte del nombre | Qué significa |
|---|---|
| `2012` | año del lote (no la fecha del vuelo) |
| `LOTE` | lote |
| `AST` | zona: Asturias |
| `270-4760` | esquina superior izquierda de la hoja en kilómetros: X = 270 000, Y = 4 760 000 |
| `ORT` | altitudes ortométricas, es decir, sobre el nivel del mar |
| `CLA` | puntos clasificados automáticamente |
| `CIR` | variante de color: color infrarrojo de otro vuelo sobre el mismo sitio |

Lo principal aquí es la esquina. El número del nombre no es el centro de la hoja, sino su esquina **superior izquierda**. La hoja `270-4760` de la primera cobertura va de X = 270 000 a 272 000 y de Y = 4 758 000 a 4 760 000: dos kilómetros hacia la derecha y dos kilómetros hacia abajo desde la esquina.

```{figure} ../../images/ch02-02-tile-name-corner.svg
:alt: El nombre de la hoja es su esquina superior izquierda: en X se redondea hacia abajo, en Y hacia arriba

El nombre de la hoja es su esquina superior izquierda: en X se redondea hacia abajo, en Y hacia arriba
```

El año del nombre es el año del lote, no el día del vuelo. Cuándo pasó el avión sobre nuestro sitio lo miramos en las tablas de pasadas, y para esta hoja es julio de 2012.

La hoja de la tercera cobertura se llama de forma un poco distinta:

```
PNOA_2024_AST_270-4760_H30_NPC01.LAZ
```

La esquina se lee igual: X = 270 000, Y = 4 760 000, solo que ahora la hoja es de 1 por 1 km. `H30` es el huso UTM 30. `NPC01` es el nivel de clasificación. Según la página de la tercera cobertura, es la primera clasificación, la automática: suelo, vegetación, edificios y solape de pasadas [3].

## Cómo encontrar la hoja a partir de una coordenada

Como en el nombre está la esquina superior izquierda, la hoja de cualquier punto se encuentra con un simple redondeo. En X redondeamos hacia abajo al tamaño de la hoja, y en Y, hacia arriba:

```
x_km = floor(x / size) * size / 1000
y_km = ceil(y / size) * size / 1000
```

- `x`, `y`: coordenadas del punto en metros, EPSG:25830;
- `size`: tamaño de la hoja en metros, 2000 o 1000;
- `floor`: redondeo hacia abajo; `ceil`: hacia arriba.

Lo comprobamos con la esquina inferior izquierda de nuestro cuadrado, X = 270 000, Y = 4 759 000, para una hoja de 2 por 2 km:

```
x_km = floor(270000 / 2000) * 2000 / 1000 = 135 * 2 = 270
y_km = ceil(4759000 / 2000) * 2000 / 1000 = 2380 * 2 = 4760
```

La hoja `270-4760`. Cubre el cuadrado de 4 758 000 a 4 760 000 en Y, es decir, entra un kilómetro por debajo de nuestro cuadrado, y es normal: las hojas se cortan según su propia malla, no según nuestro recuadro.

## Qué hojas cubren nuestro cuadrado

En X nuestro cuadrado va de 270 a 278 km, y en Y, de 4759 a 4767 km.

**Hojas de 2 por 2 km** (primera y segunda coberturas). En X, las esquinas 270, 272, 274 y 276: cuatro columnas. En Y, las esquinas 4760, 4762, 4764, 4766 y 4768: cinco filas; la fila de abajo coge un kilómetro por debajo del cuadrado, y la de arriba, un kilómetro por encima. Salen 4 × 5 = 20 casillas.

```{figure} ../../images/ch02-02-tile-grid-frame.svg
:alt: Malla de hojas de 2 × 2 km sobre nuestro cuadrado: 4 columnas por 5 filas, 20 casillas

Malla de hojas de 2 × 2 km sobre nuestro cuadrado: 4 columnas por 5 filas, 20 casillas
```

**Hojas de 1 por 1 km** (tercera cobertura). En X, las esquinas 270…277, y en Y, 4760…4767: 8 × 8 = 64 casillas.

Pero tenemos dos vuelos en cada cobertura, y los lotes de Asturias y de Castilla y León se solapan junto al límite. Por eso una misma casilla puede llegar dos veces, con una hoja de cada lado. Y alguna casilla uno de los lados no la voló en absoluto. Estas son las hojas que tiene cada vuelo sobre nuestro cuadrado:

| Vuelo | Tamaño de la hoja | Casillas de la malla | Hojas sobre el cuadrado |
|---|---|---|---|
| Asturias 2012 | 2 × 2 km | 20 | 18 |
| León 2010 | 2 × 2 km | 20 | 20 |
| Asturias 2020–21 | 2 × 2 km | 20 | 14 |
| León 2021 | 2 × 2 km | 20 | 20 |
| Asturias 2024 | 1 × 1 km | 64 | 58 |
| León 2025 | 1 × 1 km | 64 | 56 |
| **Total** | | | **186** |

Los lotes asturianos tienen menos hojas porque el borde sur de nuestro cuadrado ya está al otro lado del puerto, en León, y el avión asturiano no voló allí.

## El color: una hoja en dos variantes

En la primera y la segunda cobertura cada hoja está publicada dos veces, con distinto color de los puntos. El archivo `LEEME.txt` llama así a las variantes [4]:

- `COL`: color de la ortofoto del PNOA;
- `RGB`: color normal de las imágenes tomadas en el momento del vuelo LiDAR;
- `CIR`: color infrarrojo de otro vuelo sobre el mismo sitio;
- `IRC`: color infrarrojo tomado en el momento del vuelo LiDAR.

Para calcular el crecimiento el color no hace falta: medimos alturas. Así que hace falta una sola variante, y la misma para todas las coberturas. Tomamos la infrarroja: `CIR` en la primera cobertura e `IRC` en la segunda. El follaje vivo refleja mucho el infrarrojo cercano, así que con este color el bosque se distingue enseguida en la pantalla de las carreteras y la roca. Nos vendrá bien cuando miremos las nubes a simple vista. En la tercera cobertura hay una sola variante y no hay que elegir.

## Lo descargamos todo con una sola consulta

Buscar 186 hojas una a una lleva mucho tiempo, y es fácil equivocarse. En el Centro de Descargas se puede cargar un archivo con el límite de nuestra zona, y el centro encuentra por sí mismo todas las hojas que lo tocan.

**Paso 1. Búsqueda en el mapa.** En la página de la cobertura pulsamos «Buscar en mapa». A la izquierda, en «Ámbito geográfico», hay un icono de carga de archivo. Abre el apartado «Carga un fichero», con el botón «Examinar». El centro admite Shapefile en ZIP, KML, GPX o GeoJSON, en el sistema WGS84 (EPSG:4326). Elegimos el archivo del recuadro `pajares_frame.geojson`, en la lista «Producto» la cobertura, y pulsamos «Ver en mapa».

```{figure} ../../images/ch02-02-cnig-upload-frame.png
:alt: Búsqueda en el mapa con el archivo del recuadro cargado y la primera cobertura elegida

Búsqueda en el mapa con el archivo del recuadro cargado y la primera cobertura elegida
```

**Paso 2. La lista de hojas.** El centro muestra todas las hojas de esa cobertura que tocan el recuadro. Para la primera cobertura son 80: los dos lados del puerto y las dos variantes de color. Pulsamos «Añadir todos», y van todas a la cesta. Repetimos los pasos 1–2 para la segunda y la tercera coberturas.

```{figure} ../../images/ch02-02-cnig-frame-query.png
:alt: Respuesta a la consulta por el recuadro: «LiDAR - 1ª Cobertura (2008-2015): 80 ficheros»

Respuesta a la consulta por el recuadro: «LiDAR - 1ª Cobertura (2008-2015): 80 ficheros»
```

**Paso 3. La cesta.** En la cesta hay 262 archivos: 80 de la primera cobertura, 68 de la segunda y 114 de la tercera. Sin registrarse, el centro no da más de 20 archivos [5], así que para una descarga así hace falta registrarse en la web.

```{figure} ../../images/ch02-02-cnig-basket.png
:alt: Cesta con los archivos de las tres coberturas

Cesta con los archivos de las tres coberturas
```

**Paso 4. La descarga masiva.** En la cesta pulsamos «Iniciar descarga», y en la última pantalla, «Descargar todos los ficheros (utiliza Java)». El navegador guardará un archivo pequeño con la extensión `.jnlp`. Se abre con el programa Open Web Start, que se instala desde openwebstart.com [5]. En el programa elegimos la carpeta y pulsamos «Comenzar descarga». Cada archivo tiene su barra de descarga, y los que fallan se pueden repetir [5]. Nuestras 186 hojas necesarias pesan unos 14,2 GB, así que la descarga dura varias horas.

**Paso 5. Nos quedamos con lo necesario.** De los 262 archivos sobran 76:

- 40 hojas de la primera cobertura en la variante `COL`;
- 34 hojas de la segunda cobertura en la variante `RGB`;
- 2 hojas del lote leonés de 2010 escritas en el huso UTM 29 (`758-4768` y `758-4770`). Son los mismos sitios que ya tenemos en el huso 30, solo que en otro sistema de coordenadas.

Quedan 186 hojas, exactamente las de la tabla de arriba. Las repartimos en las carpetas de las coberturas: `pnoa_cov1`, `pnoa_cov2`, `pnoa_cov3`.

## El archivo del recuadro para tu propia zona

El archivo del recuadro es un archivo de texto corriente en formato GeoJSON. Este es el nuestro entero:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {"name": "pajares_frame"},
      "geometry": {
        "type": "Polygon",
        "coordinates": [[
          [-5.819261, 42.949015],
          [-5.721550, 42.951382],
          [-5.724721, 43.023161],
          [-5.822545, 43.020789],
          [-5.819261, 42.949015]
        ]]
      }
    }
  ]
}
```

Para tu zona, en él solo cambian los números de `coordinates` y, si quieres, el nombre de `name`. Tres reglas:

1. **Primero la longitud, luego la latitud.** Así lo exige el estándar GeoJSON [6]. En el mapa de Google las coordenadas se muestran al revés, primero la latitud [7]. Si no se cambian de orden, el recuadro acabará en el océano Índico.
2. **Las esquinas en orden, y la primera repetida al final.** Tenemos cinco pares de números para cuatro esquinas: el polígono tiene que cerrarse.
3. **Encoger un poco el recuadro hacia dentro.** Los bordes de nuestro cuadrado caen exactamente en los límites de las hojas. Si el recuadro toca un límite, el centro añade también la hoja vecina del otro lado. Por eso las esquinas están 10 m dentro del cuadrado: por ejemplo, no X = 270 000, Y = 4 759 000, sino 270 010, 4 759 010.

El archivo se crea en cualquier editor de texto sencillo: en Mac es TextEdit en el modo «Format → Make Plain Text», y en Windows, el Bloc de notas. Hay que guardarlo con la extensión `.geojson`. El archivo terminado de nuestro recuadro está en la carpeta `code/ch02` del repositorio del libro. Con un archivo así se pueden buscar en el centro también otros productos, no solo LiDAR.

## Dato curioso

El año del nombre de la hoja y la fecha del vuelo a veces se separan mucho. El lote de la segunda cobertura de Asturias se voló de noviembre de 2020 a julio de 2021, y en los nombres de las hojas pone 2020. Si calculáramos el crecimiento con los años de los nombres, un error de medio año se comería fácilmente, en un intervalo corto, una parte apreciable del crecimiento. Por eso las fechas las tomamos siempre de las tablas de pasadas y no del nombre.

## Secretos del programador

- **El nombre de la hoja es su dirección.** Por él se sabe sin mapa dónde está la hoja y cuáles son sus vecinas. Deja los nombres de los archivos tal como los da el centro, y no les cambies el nombre.
- **Cuenta antes y después.** Antes de descargar, sabes cuántos tienen que llegar (186); después de descargar, cuenta los archivos de cada carpeta. Si coinciden, puedes seguir trabajando.
- **Quita lo que sobra con una regla.** Las variantes de color y los duplicados del otro huso se quitan según una lista que se pueda comprobar, no a ojo.

## Términos nuevos

| Término | Qué es |
|---|---|
| hoja | un archivo de nube de puntos: un cuadrado de 2 × 2 km o de 1 × 1 km |
| nombre de la hoja | nombre del archivo, en el que están escritos el año del lote, la zona, la esquina superior izquierda en km y el tipo de datos |
| esquina superior izquierda | el punto que da nombre a la hoja: X es su borde izquierdo, e Y, el superior |
| variante de color | la misma hoja con distinto color de los puntos: `COL`, `RGB`, `CIR`, `IRC` |
| NPC01 | nivel de clasificación de la tercera cobertura: la primera, la automática |
| `LEEME.txt` | archivo del CNIG que explica los nombres y las clases |
| archivo del recuadro | archivo con el límite de la zona, con el que el centro de descargas busca las hojas |
| GeoJSON | formato de texto para figuras geográficas; en él, las coordenadas van en el orden longitud, latitud |
| descarga masiva | descarga de todos los archivos de la cesta con un solo programa |

## Si algo falla

- **Se ha tomado la esquina por el centro.** Entonces la hoja «se desliza» un kilómetro, y la mitad de las hojas necesarias no se encuentran. El número del nombre es la esquina superior izquierda.
- **Se ha redondeado la Y hacia abajo.** En Y se redondea hacia arriba, porque la esquina es la superior.
- **Se han confundido la longitud y la latitud en el archivo del recuadro.** El centro busca las hojas en el océano y no encuentra nada.
- **El recuadro va justo por el límite de las hojas.** En la lista entran hojas vecinas más allá del borde de la zona. Encogemos el recuadro 10 m hacia dentro.
- **Se han dejado las dos variantes de color.** Cada casilla se contará dos veces, y se gastará el doble de disco.
- **No se han visto las hojas de otro huso UTM.** En el lote leonés de 2010, dos hojas de nuestro sitio están escritas en el huso 29. En nuestro sistema de coordenadas no caerán en su sitio.

## Tus datos

- **Tu hoja.** Toma la coordenada de tu sitio en el huso UTM en el que está y busca con la fórmula la hoja en cada cobertura.
- **Tu archivo del recuadro.** Haz un archivo del recuadro para tu zona, cárgalo en la búsqueda en el mapa y compara el número de hojas con el que esperabas por la malla.
- **Tu recuento.** Después de la descarga, cuenta los archivos de cada carpeta y compáralos con la respuesta del centro, descontando las variantes de color que sobran.

## Tres preguntas para pensar

1. ¿Por qué para la coordenada X la hoja se busca redondeando hacia abajo, y para la Y, hacia arriba?

::::{dropdown} Respuesta
La hoja lleva el nombre de su esquina superior izquierda. El borde izquierdo de la hoja es la X menor dentro de ella, así que en X redondeamos hacia abajo. El borde superior es la Y mayor, así que en Y redondeamos hacia arriba.
::::

2. La malla de 2 × 2 km da 20 casillas sobre nuestro cuadrado. ¿Por qué Asturias 2020–21 tiene solo 14 hojas, y León 2021, 20?

::::{dropdown} Respuesta
Los lotes se dividen por comunidades. La parte sur de nuestro cuadrado está al otro lado del puerto, en León, y el lote asturiano no llega hasta allí. El lote leonés cubre todas las casillas del cuadrado.
::::

3. ¿Para qué se encoge el recuadro 10 m hacia dentro?

::::{dropdown} Respuesta
Los bordes de nuestro cuadrado coinciden con los límites de las hojas. Un recuadro que toca un límite cogerá también la hoja vecina del otro lado. Un recuadro encogido toca solo las hojas que de verdad están sobre el cuadrado.
::::

## Tres ejercicios

1. Un apoyo de la línea está en el punto X = 275 430, Y = 4 763 180 (EPSG:25830). ¿Cómo se llaman sus hojas en la primera y en la tercera cobertura (solo la esquina)?

::::{dropdown} Respuesta

```
2 km: x_km = floor(275430 / 2000) * 2 = 137 * 2 = 274
      y_km = ceil(4763180 / 2000) * 2 = 2382 * 2 = 4764
1 km: x_km = floor(275430 / 1000) = 275
      y_km = ceil(4763180 / 1000) = 4764
```

En la primera cobertura, `274-4764`, y en la tercera, `275-4764`.
::::

2. ¿Qué paso del plan de solución se apoya en las fechas de los vuelos y por qué no le sirve el año del nombre de la hoja?

::::{dropdown} Respuesta
El paso 1, la ficha de pasadas: fecha, estación y sensor de cada pasada. El año del nombre es el año del lote, y un lote se vuela durante meses. La hoja de la segunda cobertura de Asturias se llama `2020`, y el lote se voló de noviembre de 2020 a julio de 2021. Por el nombre no se puede saber la estación, y de la estación depende si el haya tenía hoja.
::::

3. En la tercera cobertura la densidad es de 5 puntos/m². ¿Cuántos puntos hay de media en una hoja de 1 × 1 km?

::::{dropdown} Respuesta

```
area = 1000 * 1000 = 1 000 000 m2
points = 5 * 1 000 000 = 5 000 000
```

Unos cinco millones de puntos por hoja, y un solo vuelo tiene sobre el cuadrado más de cincuenta hojas.
::::

## Notas y fuentes

1. CNIG. LiDAR — 1ª Cobertura (2008–2015): «Superficies de 2x2 km de extensión», 327 609 ficheros; licencia y fórmulas de atribución `LiDAR-PNOA-cob1`. https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura — 07.12.2026.
2. CNIG. LiDAR — 2ª Cobertura (2015–2021): hojas de 2 × 2 km, en parte de los lotes de 1 × 1 km; 322 264 ficheros. https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura — 07.12.2026.
3. CNIG. LiDAR — 3ª Cobertura (2022–2025): «Superficies de 1x1 km», 621 035 ficheros; niveles de clasificación NPC01–NPC03. https://centrodedescargas.cnig.es/CentroDescargas/lidar-tercera-cobertura — 07.12.2026.
4. CNIG. Información auxiliar LiDAR, 1ª y 2ª cobertura, archivo `LEEME.txt`, apartado «Nomenclatura de ficheros». Página de la cobertura → «Contenido auxiliar» → «Documentación auxiliar». Leído el 07.12.2026.
5. CNIG. Manual de descarga automática. https://centrodedescargas.cnig.es/CentroDescargas/txtInfoDesc/ManualDescargaAutomatica_ES.pdf — 07.12.2026.
6. IETF. RFC 7946, The GeoJSON Format, 2016, apartados 3.1.1 y 4. https://www.rfc-editor.org/rfc/rfc7946 — 07.12.2026.
7. Google. Ayuda de Google Maps: cómo encontrar las coordenadas de un sitio. https://support.google.com/maps/answer/18539 — 07.12.2026.
