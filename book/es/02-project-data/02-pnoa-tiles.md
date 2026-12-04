---
title: "¿Cómo son las hojas del PNOA y cómo se descargan todas las hojas del proyecto?"
site:
  hide_footer_links: true
---

## Dónde lo dejamos

Tenemos la tabla de datos del proyecto: qué hace falta para el crecimiento del bosque, para qué sirve cada conjunto, de dónde sale y con qué condiciones. Su primera fila son las nubes de puntos PNOA-LiDAR de las tres coberturas sobre el cuadrado de 8 por 8 km junto a Puerto de Pajares. El cuadrado está definido en el sistema ETRS89 / UTM, huso 30 norte (EPSG:25830): X de 270 000 a 278 000 m, Y de 4 759 000 a 4 767 000 m. Sobre él hay seis vuelos, tres a cada lado del puerto. En el disco todavía no hay nada.

## Qué queremos saber

Cómo corta el PNOA el país en archivos y qué significa el nombre de cada archivo. Cómo encontrar, a partir de la coordenada de cualquier sitio, el archivo que le corresponde en cada una de las tres coberturas. Cuál de las varias variantes de un mismo archivo hay que tomar. Cuántos archivos necesita el proyecto y cómo descargarlos todos de una vez, y no uno a uno. Cómo hacer la misma consulta para nuestra propia zona. Y si se le puede encargar esto a un programa. Al final de la lección tendremos en el disco todas las nubes de puntos sobre el recuadro, de los seis vuelos. Y tendremos la respuesta a una pregunta que decidirá cómo será el futuro complemento: si puede descargar las hojas por sí mismo.

## Por qué el país está en hojas

La nube de puntos de toda España son cientos de miles de archivos. En la página de la primera cobertura del centro de descargas del CNIG hay 327 609 [1], y en la de la tercera, 621 035 [3]. Algo así no se descarga ni se abre como un solo archivo, de modo que el país está cortado en cuadrados según la malla UTM. Cada cuadrado es un archivo aparte, y se llama **hoja**.

El tamaño de la hoja está escrito en las especificaciones técnicas para el contratista. En la primera y la segunda cobertura la hoja mide 2 por 2 km, y su esquina superior izquierda cae en un número par de kilómetros [5]. En la segunda cobertura hay también hojas de 1 por 1 km, pero solo en los lotes de mayor densidad [2]. En la tercera cobertura hay diez veces más puntos, la hoja se redujo a 1 por 1 km y su esquina superior izquierda cae en un kilómetro entero [6].

A un topógrafo esto le resulta conocido por la distribución de hojas de los mapas topográficos: la numeración de la hoja dice enseguida dónde está, y las hojas vecinas se encuentran sin mirar el mapa.

## Leemos el nombre de la hoja

Tomamos un archivo real de la primera cobertura de Asturias:

```
PNOA_2012_LOTE_AST_274-4764_ORT-CLA-CIR.laz
```

Qué significa cada parte lo explica el CNIG en el archivo de explicaciones `LEEME.txt`, que está en la información auxiliar de la cobertura [4]:

| Parte | Qué significa |
|---|---|
| `PNOA` | el programa |
| `2012` | año del vuelo del lote |
| `LOTE_AST` | lote de Asturias |
| `274-4764` | coordenadas de la esquina superior izquierda en kilómetros: X = 274 000 m, Y = 4 764 000 m |
| `ORT` | altitudes ortométricas, es decir, sobre el nivel del mar, como en un mapa topográfico |
| `CLA` | los puntos están clasificados automáticamente: el contratista ha asignado a cada uno una clase, como suelo, vegetación, edificio, etc. |
| `CIR` | el color de los puntos está tomado de una imagen infrarroja de otro vuelo sobre el mismo sitio |
| `.laz` | nube de puntos comprimida |

Lo principal del nombre es el número `274-4764`. Es la **esquina superior izquierda**, no el centro ni la esquina inferior. Por tanto, la hoja ocupa X de 274 000 a 276 000 m e Y de 4 762 000 a 4 764 000 m: desde el número del nombre, la Y va **hacia abajo** y la X, hacia la derecha. Lo hemos comprobado en el propio archivo: lleva escritos sus límites, y son exactamente esos.

Al otro lado del puerto, la hoja del mismo sitio se llama `PNOA_2010_LOTE4_CYL_274-4764_ORT-CLA-CIR.laz`: otro año, el lote 4 de Castilla y León, pero la misma esquina.

La hoja de la segunda cobertura del mismo sitio en Asturias se llama así:

```
PNOA_2020_AST_274-4764_ORT-CLA-IRC.laz
```

Aquí pone el año 2020, pero el lote se voló de noviembre de 2020 a julio de 2021. Por el nombre no se puede saber cuándo pasó el avión sobre nuestra hoja: el año del nombre es el año del lote, no la fecha del vuelo. La fecha se busca en las tablas de pasadas. En Castilla y León, la misma hoja de la segunda cobertura es `PNOA_2021_CYL-NW_274-4764_ORT-CLA-IRC.laz`, el lote del noroeste de la comunidad.

En la tercera cobertura el nombre está construido de otra manera:

```
PNOA_2024_AST_274-4764_H30_NPC01.LAZ
```

`H30` es la letra H y el número del huso UTM, el 30. España está en varios husos UTM: el centro de descargas admite coordenadas en los husos del 28 al 31 [3]. El número de huso del nombre dice en qué sistema de coordenadas están los puntos de la hoja.

`NPC01` es el nivel de clasificación. Según las especificaciones técnicas, es la primera clasificación automática de la nube [7]. El CNIG escribe sin rodeos que los archivos se publican primero con un nivel básico de clasificación y después se sustituyen por los niveles siguientes, NPC02 y NPC03 [3]. Así que la hoja que hemos descargado hoy puede estar dentro de un año en la web como otro archivo. Esto importa para poder repetir el trabajo, y volveremos a ello en los errores.

## Un mismo nombre, cuadrados distintos

Aquí es fácil equivocarse. La hoja `274-4764` existe tanto en la primera como en la tercera cobertura, pero son cuadrados distintos:

```
            X 274 000    275 000    276 000
Y 4 764 000  +----------+----------+
             | 274-4764 | 275-4764 |
             |  (3.ª)   |  (3.ª)   |
Y 4 763 000  +----------+----------+   todo el cuadrado de 2 × 2 km:
             | 274-4763 | 275-4763 |   hoja 274-4764 de la 1.ª y 2.ª coberturas
             |  (3.ª)   |  (3.ª)   |
Y 4 762 000  +----------+----------+
```

La hoja de la primera cobertura ocupa 4 km², y la hoja de la tercera cobertura con el mismo nombre, solo su cuarto superior izquierdo. Para tener el mismo sitio en todas las coberturas, a una hoja de 2 × 2 km hay que sumarle cuatro hojas de 1 × 1 km: `274-4764`, `275-4764`, `274-4763`, `275-4763`.

## Cómo encontrar la hoja a partir de una coordenada

Como el nombre es la esquina, se puede calcular a partir de la coordenada de cualquier punto. Sin mapa, sin la web y de la misma manera para cualquier sitio de España.

**Datos del cálculo**

| Símbolo | Qué es | Valor | Unidades | De dónde |
|---|---|---|---|---|
| `x` | coordenada del punto hacia el este, ETRS89 / UTM 30N | 275 400 | m | punto dentro de nuestro recuadro, tomado como ejemplo |
| `y` | coordenada del punto hacia el norte | 4 762 700 | m | lo mismo |
| `tile_size` | lado de la hoja | 2000 (1.ª y 2.ª coberturas), 1000 (3.ª) | m | especificaciones técnicas PNOA [5], [6] |

La X del borde izquierdo de la hoja es el múltiplo del tamaño de hoja más cercano **por debajo**. La Y del borde superior es el múltiplo más cercano **por encima**, porque la hoja lleva el nombre de su borde superior:

```
x_km = floor(x / tile_size) * tile_size / 1000
y_km = ceil(y / tile_size) * tile_size / 1000
```

`floor` redondea hacia abajo al entero, y `ceil`, hacia arriba.

Primera y segunda coberturas, `tile_size = 2000`:

```
x_km = floor(275400 / 2000) * 2 = floor(137.7) * 2 = 137 * 2 = 274
y_km = ceil(4762700 / 2000) * 2 = ceil(2381.35) * 2 = 2382 * 2 = 4764
```

La hoja `274-4764`.

Tercera cobertura, `tile_size = 1000`:

```
x_km = floor(275.4) = 275
y_km = ceil(4762.7) = 4763
```

La hoja `275-4763`.

Lo comprobamos de una segunda manera, por los límites. La hoja `274-4764` ocupa X 274 000–276 000 e Y 4 762 000–4 764 000, y nuestro punto (275 400; 4 762 700) está dentro. La hoja `275-4763` ocupa X 275 000–276 000 e Y 4 762 000–4 763 000, y el punto también está dentro. Las dos respuestas coinciden.

Una salvedad. Si el punto cae justo en el límite entre hojas, la fórmula elegirá una de las dos vecinas. Es raro, pero para un punto en el límite miramos las dos hojas.

## Qué hojas necesita el proyecto

El proyecto necesita todo el recuadro de 8 × 8 km: X 270 000–278 000, Y 4 759 000–4 767 000. Es toda la zona de la primera parte del proyecto junto a Puerto de Pajares, y aquí no harán falta otras nubes. La segunda zona, en el norte de Galicia, la elegiremos y la descargaremos en el capítulo 17, cuando el método ya esté fijado.

Cuántas hojas cubren el recuadro se calcula con la misma regla que el nombre de la hoja.

**Primera y segunda coberturas, hojas de 2 × 2 km.** En X el recuadro va de 270 a 278 km: son las hojas 270, 272, 274 y 276, cuatro columnas. En Y, el nombre de la hoja es su borde superior. El borde inferior del recuadro, 4759 km, cae en la hoja de 4758 a 4760 km, y el superior, 4767 km, en la hoja de 4766 a 4768 km. Así que las filas son 4760, 4762, 4764, 4766 y 4768, cinco en total. Salen 4 × 5 = 20 casillas.

**Tercera cobertura, hojas de 1 × 1 km.** En X, hojas de 270 a 277, y en Y, de 4760 a 4767. Salen 8 × 8 = 64 casillas.

Cada casilla la voló el lote de Asturias, el de Castilla y León o los dos: el límite entre comunidades cruza el recuadro, y los lotes se volaron con margen más allá de su límite. Cuántas hojas tiene cada lote no se sabe calculando: eso solo lo sabe el centro de descargas. Esta es su respuesta a la consulta por el recuadro [11] (cómo se hace esa consulta, más abajo):

| Cobertura | Lote | Hojas | Volumen según la lista del CNIG, MB (redondeado a décimas) |
|---|---|---|---|
| 1.ª | Asturias 2012 | 18 | 369,4 |
| 1.ª | Castilla y León 2010 | 20 | 353,4 |
| 2.ª | Asturias 2020/21 | 14 | 1494,6 |
| 2.ª | Castilla y León 2021 | 20 | 2976,4 |
| 3.ª | Asturias 2024 | 58 | 3509,1 |
| 3.ª | Castilla y León 2025 | 56 | 4860,1 |
| | **total** | **186** | **13 563,0** |

Lo cotejamos con el cálculo. Castilla y León tiene 20 hojas en la primera y en la segunda cobertura, es decir, todas las casillas ocupadas. A Asturias 2012 le faltan dos casillas de la fila de abajo, `274-4760` y `276-4760`: están enteras del lado de León. A Asturias 2020/21 le falta toda la fila de abajo y otras dos casillas, `276-4762` y `276-4764`. En la tercera cobertura, a 64 casillas les corresponden 58 + 56 = 114 hojas: muchas casillas las han volado los dos lotes. No hay casillas vacías.

Por el volumen se ve cuánto han crecido los datos. Una hoja de la primera cobertura de Asturias, de 4 km², pesa unos 20 MB, y las cuatro hojas de la tercera cobertura sobre esos mismos 4 km², unos 244 MB, casi doce veces más.

## El color: una hoja en dos variantes

En la primera y la segunda cobertura cada hoja está publicada dos veces, en dos variantes de color [1], [2]. La diferencia está solo en el color con el que se han coloreado los puntos:

- `COL` y `RGB`: color normal. En la primera cobertura se tomó de la ortofoto del PNOA, y en la segunda, de una imagen tomada en el mismo vuelo que el LiDAR.
- `CIR` e `IRC`: color infrarrojo. En la primera cobertura se tomó de otro vuelo sobre el mismo sitio, y en la segunda, de una imagen del mismo vuelo [4].

Los puntos son los mismos en las dos variantes. Lo hemos cotejado en una hoja leonesa de la primera cobertura: los archivos `CIR` y `COL` tienen los mismos límites y el mismo número de puntos, 3 796 964. Para la altura del bosque el color no hace falta: el crecimiento lo calculamos con las coordenadas de los puntos. Descargar las dos variantes no tiene sentido: es el doble de tiempo y de espacio.

Nosotros tomamos la **variante infrarroja**: `CIR` en la primera cobertura e `IRC` en la segunda. Si hace falta distinguir a simple vista el bosque del prado, es más cómoda: el follaje vivo refleja mucho el infrarrojo cercano, y con este coloreado la vegetación destaca enseguida. En la tercera cobertura no hay que elegir: hay un solo archivo por hoja, y los puntos están coloreados a la vez con cuatro canales: rojo, verde, azul e infrarrojo [3].

## Se pueden descargar las hojas con código

Esta pregunta no nos importa por curiosidad. Queremos que el complemento funcione en cualquier zona de España: la persona dibuja la zona y la herramienta toma por sí misma las hojas que hacen falta. Si el CNIG permite que un programa descargue archivos, el complemento puede hacerlo por sí mismo. Si no, la herramienta tiene que trabajar con una carpeta de hojas que la persona ha descargado antes.

Esto es lo que hemos encontrado. Para muchos archivos, el CNIG ofrece la descarga masiva: los archivos se reúnen en una cesta y después se lanza una aplicación en Java que los descarga en el ordenador [8]. Es cómodo para una persona, pero un programa no puede lanzar por sí mismo esa aplicación. Para los modelos del terreno, el CNIG tiene acceso para programas: una interfaz web estándar, OGC API – Coverages, a través de la cual un programa pide un trozo del modelo del terreno [10]. Para las nubes de puntos no hemos encontrado una descripción así, ni en las páginas de los productos ni en el manual de descarga [1]–[3], [8].

«No lo hemos encontrado» no quiere decir todavía «no existe», y lo escribimos así, con honestidad. Pero construir una herramienta para otras personas sobre un método que no está descrito en ninguna parte y que puede dejar de funcionar cualquier día no se puede. Por eso la decisión para el proyecto es esta: `canopy-growth` y el complemento trabajan con una carpeta de hojas descargadas por la persona. La herramienta entiende por el nombre del archivo qué hojas hacen falta para la zona y comprueba si están todas, y la persona las descarga con la cesta o con la descarga masiva. Así lo haremos ahora. Si algún día el CNIG abre el acceso para programas, añadirlo no será difícil: todo lo demás no cambia por eso.

## Lo descargamos todo con una sola consulta

No hace falta buscar las hojas una a una. En la página de búsqueda en el mapa, el centro de descargas admite un archivo con el contorno de la zona y encuentra por sí mismo todas las hojas que toca ese contorno. Sirven Shapefile en un archivo ZIP, KML, GPX o GeoJSON, con las coordenadas del archivo en WGS84 [11].

Ese archivo para nuestro recuadro está hecho: `pajares_frame.geojson`, en el repositorio del libro, en la carpeta `code/ch02/` [12]. Es un archivo de texto corriente. Si se abre en cualquier editor de texto, dentro se ven las cuatro esquinas del recuadro, escritas con longitud y latitud. Cada lado del recuadro está desplazado en él 10 m hacia dentro. Los bordes del recuadro caen exactamente en los límites de las hojas, y sin ese desplazamiento la búsqueda podría enganchar hojas vecinas que quedan fuera del recuadro.

El orden es este:

1. En la página de búsqueda en el mapa [11], elegir la carga de un archivo e indicar `pajares_frame.geojson`. Debajo, elegir el producto, LiDAR de la 1.ª cobertura, y pulsar el botón para mostrarlo en el mapa.

```{figure} ../../images/ch02-02-cnig-upload-frame.png
:alt: Panel de búsqueda en el mapa: cargado el archivo `pajares_frame.geojson`, elegido el producto LiDAR 1ª Cobertura

Panel de búsqueda en el mapa: cargado el archivo `pajares_frame.geojson`, elegido el producto LiDAR 1ª Cobertura
```

2. El servidor responde con la lista de todos los archivos que tocan el recuadro: para la primera cobertura son 80. Los añadimos todos a la cesta de una vez.

```{figure} ../../images/ch02-02-cnig-frame-query.png
:alt: Respuesta a la consulta con el archivo del recuadro para la 1.ª cobertura: «80 ficheros», en la lista aparecen las dos variantes de color de cada hoja

Respuesta a la consulta con el archivo del recuadro para la 1.ª cobertura: «80 ficheros», en la lista aparecen las dos variantes de color de cada hoja
```

3. Lo mismo para la 2.ª cobertura (68 archivos) y la 3.ª (114 archivos). En la cesta quedan 262 archivos.

```{figure} ../../images/ch02-02-cnig-basket.png
:alt: Cesta del centro de descargas con 262 archivos y el botón para iniciar la descarga

Cesta del centro de descargas con 262 archivos y el botón para iniciar la descarga
```

4. Desde la cesta lanzamos la descarga masiva [8] y lo descargamos todo en una sola carpeta vacía, por ejemplo `data/raw/_download/`. Según la lista del CNIG, son 17 769 MB.

5. Repartimos los archivos por coberturas según el año del nombre: 2010 y 2012, a `data/raw/pnoa_cov1/`; 2020 y 2021, a `data/raw/pnoa_cov2/`; 2024 y 2025, a `data/raw/pnoa_cov3/`.

6. Borramos lo que el proyecto no necesita: 76 archivos. Es el color normal de la primera y la segunda coberturas: 40 archivos con `COL` en el nombre y 34 con `RGB`. Y además dos hojas del huso 29, de las que hablamos más abajo. Quedan 186.

También se puede no descargar lo que sobra. En los resultados de la búsqueda hay un filtro por variante de color: si antes de añadir a la cesta se elige en él la variante infrarroja de cada lote, en la cesta entrarán solo los archivos que hacen falta, y la descarga será 4 GB menor. Nosotros lo añadimos todo de una vez: así es más sencillo, y lo que sobra se borra en un minuto.

Las dos hojas del huso 29 son `PNOA_2010_LOTE4_CYL_758-4768_ORT-CLA-CIR.laz` y `PNOA_2010_LOTE4_CYL_758-4770_ORT-CLA-CIR.laz`. Es el mismo terreno junto al borde oeste del recuadro, solo que en el huso UTM vecino, el 29: el lote de Castilla y León de 2010 se publicó con hojas en los dos husos. Nosotros trabajamos en el huso 30, así que esas dos hojas las borramos.

Comprobamos que está todo. En Finder, en la parte de abajo de la ventana de la carpeta, se ve cuántos elementos tiene: deben ser 38 en `pnoa_cov1`, 34 en `pnoa_cov2` y 114 en `pnoa_cov3`.

En la lista de la web, el nombre está escrito con guiones y en mayúsculas, por ejemplo `PNOA-2024-AST-274-4764-H30-NPC01.LAZ` [3]. En el archivo descargado, las partes van separadas por guiones bajos. El nombre se lee igual.

No es obligatorio registrarse, pero conviene. Según el CNIG, un usuario registrado descarga sin limitaciones y ve el historial de sus descargas [9]. Para un centenar de archivos esto viene bien.

Los archivos originales no los cambiamos ni les cambiamos el nombre nunca: el nombre es la ficha de la hoja, y por él la encontrará cualquiera que quiera repetir nuestro trabajo. Al lado anotamos la fecha de descarga y la página de la que se han sacado los archivos.

## El archivo del recuadro para tu propia zona

El archivo `pajares_frame.geojson` no es un programa, sino un texto con coordenadas. Para buscar las hojas de tu zona no hace falta programar: basta con cambiar en él las cuatro esquinas.

Abrimos el archivo en un editor de texto sencillo: en macOS, TextEdit; en Windows, el Bloc de notas. Dentro hay esto:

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

Solo hay que cambiar las cinco líneas que hay dentro de `"coordinates"`. Cada una es una esquina: `[longitud, latitud]` en grados WGS84 [13]. En nuestro caso son las esquinas suroeste, sureste, noreste y noroeste, y la última línea repite la primera: el contorno tiene que cerrarse. La palabra `pajares_frame` se puede cambiar por un nombre propio. Todo lo demás lo dejamos como está.

De dónde sacar las coordenadas de tus esquinas. Lo más sencillo es Google Maps: con un clic derecho sobre un punto del mapa, en la primera línea del menú aparecen sus coordenadas en grados; un clic sobre ellas las copia [14]. Google escribe primero la latitud y luego la longitud, por ejemplo `43.020789, -5.822545`. En nuestro archivo hay que ponerlas al revés: `[-5.822545, 43.020789]`.

Tres reglas para que el archivo se pueda leer:

- **Primero la longitud, luego la latitud.** Nuestra zona, como la mayor parte de España, está al oeste de Greenwich, así que su longitud es negativa, con signo menos.
- **Punto decimal, no coma.** `43.02` y no `43,02`: en este archivo la coma separa los números.
- **Guardarlo como texto sin formato con la terminación `.geojson`.** En TextEdit, primero hay que convertir el documento en texto sin formato (Format → Make Plain Text); si no, el archivo se guarda con formato y la web no lo entiende.

Si el borde de tu zona cae justo en un kilómetro redondo de la malla UTM, como el nuestro, desplaza las esquinas un poco hacia dentro. Nosotros las desplazamos 10 m, que son unos 0,0001 grados. Si no, la búsqueda puede enganchar hojas vecinas más allá del borde.

El archivo terminado se carga en la búsqueda en el mapa exactamente igual que el nuestro. Con este mismo archivo se pueden buscar en el centro de descargas otros productos, por ejemplo modelos del terreno: el producto se elige en la misma lista [11].

## Dato curioso

En el `LEEME.txt` de la primera cobertura hay una breve nota que es fácil pasar por alto. En el lote `2017_NAVARRA` (así se llama en este archivo, aunque la página de la cobertura indica los años 2008-2015) los códigos de las clases son distintos que en todo el resto del país: allí la clase 12 significa el modelo del terreno de 2014, y no el solape de pasadas, como en los demás sitios, y la clase 11 es ruido [4]. Un mismo número en el mismo campo del archivo significa cosas distintas en lotes distintos. Por eso el archivo de explicaciones conviene leerlo antes de fiarse de las clases, sobre todo si se juntan en un mismo trabajo datos de varios lotes.

## Secretos del programador

- **El nombre de la hoja es la clave.** A los archivos descargados no se les cambia el nombre. Todo lo que hay que saber de la hoja ya está escrito en el nombre, y el programa encontrará las hojas precisamente por él.
- **Una carpeta por cobertura.** Las hojas con el mismo número de coberturas distintas quedan cerca, pero no se mezclan.
- **La hoja se calcula, no se busca.** La fórmula con `floor` y `ceil` da el nombre de la hoja para cualquier punto. Pronto se la enseñaremos al programa.
- **El `LEEME.txt`, junto a los datos.** Hay que ponerlo en la misma carpeta que las nubes: dentro de medio año no habrá que recordar qué significa `CIR` o la clase 12.
- **Primero calcular, luego descargar.** Cuando se sabe de antemano cuántas casillas tiene que haber, la respuesta del servidor se comprueba en un minuto, y una hoja de más o una que falta se ven enseguida.
- **La fecha de descarga, el mismo día.** Los archivos de la tercera cobertura cambian de nivel de clasificación, así que sin la fecha no se puede decir qué versión hemos calculado.

## Términos nuevos

| Término | Qué es |
|---|---|
| hoja | un archivo de la nube, un cuadrado de 2 × 2 km (1.ª y 2.ª coberturas) o de 1 × 1 km (3.ª) |
| nombre de la hoja | coordenadas de la esquina superior izquierda en kilómetros, por ejemplo `274-4764` |
| esquina superior izquierda | el punto que da nombre a la hoja: la X menor y la Y mayor |
| variante de color | la misma hoja con otro coloreado de los puntos: `COL`/`RGB`, color normal; `CIR`/`IRC`, infrarrojo; los puntos son los mismos |
| nivel de clasificación | en la 3.ª cobertura: `NPC01`, la primera clasificación automática, y después `NPC02`, `NPC03` |
| huso UTM | en el nombre de una hoja de la 3.ª cobertura, `H30`: la letra H y el número del huso; nuestra zona está en el huso 30 |
| cesta | lista de archivos de la web del CNIG que se descargan juntos |
| descarga masiva | la manera oficial del CNIG de descargar muchos archivos: una aplicación en Java desde la cesta |
| búsqueda por archivo | búsqueda en el centro de descargas a partir del contorno de una zona guardado en un archivo (Shapefile, KML, GPX, GeoJSON) |
| GeoJSON | archivo de texto con las coordenadas de un contorno; cada esquina se escribe como `[longitud, latitud]` en WGS84 |
| `LEEME.txt` | así se llama el archivo de explicaciones del CNIG para una cobertura: nombres de archivos, clases, fechas |

## Si algo falla

- **Se ha tomado un mismo nombre por un mismo sitio.** La hoja `274-4764` de la primera cobertura ocupa 4 km², y la de la tercera, solo una cuarta parte de ella. Si se comparan como si fueran el mismo cuadrado, tres cuartas partes de la «diferencia» serán sencillamente terreno ajeno.
- **Se ha tomado la esquina por la inferior.** Si se piensa que `4764` es el borde inferior, la hoja se desplaza una hoja entera hacia arriba, y los puntos se buscan donde no están.
- **Se han descargado las dos variantes de color.** El doble de tiempo y de espacio con los mismos puntos: en la carpeta de la primera cobertura habrá 76 archivos en lugar de 38.
- **Han llegado hojas del huso 29.** `758-4768` y `758-4770` en la primera cobertura son el mismo terreno en otro sistema de coordenadas. No nos hacen falta.
- **Se han confundido la latitud y la longitud.** Google Maps da primero la latitud, y en el archivo GeoJSON se escribe primero la longitud. Si no se cambian de orden, el contorno queda lejos de la zona (con nuestras esquinas, en el océano Índico), y la búsqueda no encuentra nada.
- **El archivo se ha guardado con formato.** TextEdit guarda por defecto el documento con formato. La web no leerá un archivo así: primero texto sin formato, y después guardarlo con la terminación `.geojson`.
- **El volumen «no cuadra».** El CNIG escribe «MB», pero en realidad cuenta por 1 048 576 bytes (la hoja `PNOA_2010_LOTE4_CYL_274-4764_ORT-CLA-CIR.laz` figura en la lista con 20,78, y en el disco tiene 21 785 563 bytes). Finder cuenta por millones de bytes, así que los 13 563 «MB» del CNIG los mostrará como unos 14,2 GB.
- **Se ha tomado el año del nombre por la fecha del vuelo.** `PNOA_2020_AST…` se voló en algún momento entre noviembre de 2020 y julio de 2021, y cuándo exactamente sobre nuestra hoja, el nombre no lo dice.
- **No se han anotado el nivel y la fecha.** `NPC01` se sustituirá con el tiempo en la web por `NPC02`. Si no se anota qué se ha descargado exactamente y cuándo, el resultado no se puede repetir.
- **Se han elegido las hojas por las pasadas y no por la zona.** Una pasada es larga y se sale mucho de la zona. Si se toman todas las hojas por las que pasan las pasadas de nuestro cuadrado, entrarán en la lista hojas que quedan fuera de su borde. Las hojas hay que elegirlas por los límites de la zona.
- **El navegador ha cambiado el nombre del archivo.** Si en la carpeta de descargas ya había un archivo con ese nombre, el navegador añade «(1)» al nombre, y el nombre deja de ser la ficha de la hoja. Es mejor descargar directamente en una carpeta vacía.

## Tus datos

- **Tu hoja.** Toma las coordenadas de tu sitio en su huso UTM y calcula con la fórmula el nombre de la hoja en la primera y en la tercera cobertura. Después busca esa hoja en la página de la cobertura del centro de descargas: el nombre debe coincidir.
- **Tu lote.** Mira en el nombre qué lote y qué año tiene tu hoja en cada cobertura, y busca en `LEEME.txt` qué significan las letras que van detrás de las coordenadas.
- **Tu zona completa.** Calcula cuántas casillas de cada cobertura cubren tu zona. Después haz tu propio archivo del recuadro, la consulta en el centro de descargas, y compara la respuesta con el cálculo: si cada casilla tiene su hoja.

## Tres preguntas para pensar

1. ¿Por qué la hoja `274-4764` de la primera cobertura y la hoja `274-4764` de la tercera no son el mismo sitio?

::::{dropdown} Respuesta
El nombre de la hoja son las coordenadas de su esquina superior izquierda, pero el tamaño de las hojas es distinto. En la primera cobertura, la hoja de 2 × 2 km ocupa X 274 000–276 000 e Y 4 762 000–4 764 000. En la tercera, la hoja de 1 × 1 km con la misma esquina ocupa X 274 000–275 000 e Y 4 763 000–4 764 000, solo el cuarto superior izquierdo. Para cubrir el mismo sitio hacen falta cuatro hojas de la tercera cobertura.
::::

2. ¿Por qué descargamos solo una variante de color y por qué precisamente la infrarroja?

::::{dropdown} Respuesta
Los puntos son los mismos en las dos variantes, solo cambia el color, y el crecimiento del bosque lo calculamos con las coordenadas. La segunda variante no añade nada más que tiempo y espacio en el disco. Tomamos la infrarroja porque en ella el follaje vivo destaca mucho, y es más fácil distinguir a simple vista el bosque del prado. En la tercera cobertura no hay que elegir: hay un solo archivo, que tiene el color normal y también el canal infrarrojo.
::::

3. ¿Por qué importa para el proyecto la respuesta a la pregunta «se pueden descargar las hojas con código»?

::::{dropdown} Respuesta
De ella depende cómo es el complemento. Si el CNIG diera acceso para programas a las nubes, el complemento podría descargar por sí mismo las hojas de la zona dibujada. No hemos encontrado un acceso descrito, y no se puede construir una herramienta sobre un método no descrito. Por eso `canopy-growth` trabaja con una carpeta de hojas descargadas por la persona: determina por los nombres qué hojas hacen falta y comprueba si están todas.
::::

## Tres ejercicios

1. Un punto está en X = 271 300, Y = 4 765 600 (ETRS89 / UTM 30N). ¿Cómo se llama la hoja que contiene este punto en la primera cobertura y en la tercera? ¿Qué cuatro hojas de la tercera cobertura cubren la hoja `276-4762` de la primera?

::::{dropdown} Respuesta

```
1st coverage, tile_size = 2000:
x_km = floor(271300 / 2000) * 2 = floor(135.65) * 2 = 135 * 2 = 270
y_km = ceil(4765600 / 2000) * 2 = ceil(2382.8) * 2 = 2383 * 2 = 4766
-> 270-4766

3rd coverage, tile_size = 1000:
x_km = floor(271.3) = 271
y_km = ceil(4765.6) = 4766
-> 271-4766
```

En la primera cobertura, la hoja `270-4766`; en la tercera, la `271-4766`. La hoja `276-4762` de la primera cobertura ocupa X 276 000–278 000 e Y 4 760 000–4 762 000. La cubren las hojas de la tercera cobertura `276-4762`, `277-4762`, `276-4761` y `277-4761`.
::::

2. Una hoja de la segunda cobertura de Asturias se llama `PNOA_2020_AST_274-4764_ORT-CLA-IRC.laz`. ¿Se puede decir por este nombre que el bosque de la hoja se voló en 2020? ¿Por qué importa esto para el crecimiento del haya?

::::{dropdown} Respuesta
No se puede. En el nombre está el año del lote, y el lote de Asturias de la segunda cobertura se voló de noviembre de 2020 a julio de 2021; la fecha del vuelo sobre nuestro sitio no está anotada en las tablas de pasadas de este lote. Para el haya importa: en invierno está sin hoja, y en verano, con hoja. El láser ve ante todo el follaje, y un bosque sin hoja tiene para él otro aspecto. Mientras no se conozca la fecha, tampoco se sabe si este vuelo se puede comparar con los de verano.
::::

3. Hemos descargado la hoja `PNOA_2024_AST_274-4764_H30_NPC01.LAZ`. Responde a las cuatro preguntas para un conjunto de datos: dónde está y cómo se llama, cómo se obtiene, en qué formato y sistema de coordenadas está, y qué se puede hacer con él.

::::{dropdown} Respuesta
- *Dónde está y cómo se llama:* centro de descargas del CNIG, página LiDAR 3ª Cobertura; archivo `PNOA_2024_AST_274-4764_H30_NPC01.LAZ`, nivel de clasificación NPC01, fecha de descarga.
- *Cómo se obtiene:* gratis, desde la cesta de la web; el registro no es obligatorio, pero quita los límites al número de descargas.
- *Formato y sistema:* LAZ, nube de puntos comprimida; ETRS89 / UTM, huso 30 (EPSG:25830), altitudes ortométricas; los puntos están coloreados con los canales RGB e infrarrojo.
- *Qué se puede hacer:* licencia del IGN compatible con CC BY 4.0: se puede usar y modificar si se cita la fuente con la fórmula que da el CNIG en la página de la cobertura. Para los propios archivos es `LiDAR-PNOA-cob3 2022-2025 CC-BY 4.0 scne.es`, y para lo que hemos construido con ellos, `Obra derivada de LiDAR-PNOA-cob3 2022-2025 CC-BY 4.0 scne.es` [3].
::::

## Notas y fuentes

1. Centro de Descargas del CNIG. LiDAR 1ª Cobertura (2008-2015): descripción del producto, hojas de 2 × 2 km, variantes RGB e IRC, número de archivos. https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura — 04.12.2026.
2. Centro de Descargas del CNIG. LiDAR 2ª Cobertura (2015-2021): hojas de 2 × 2 km (1 × 1 km en los lotes de mayor densidad), variantes RGB e IRC. https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura — 03.12.2026.
3. Centro de Descargas del CNIG. LiDAR 3ª Cobertura (2022-2025): hojas de 1 × 1 km, color RGBI, niveles de clasificación NPC01–NPC03, husos UTM 28–31, número de archivos, fórmulas de atribución. https://centrodedescargas.cnig.es/CentroDescargas/lidar-tercera-cobertura — 04.12.2026.
4. CNIG. Información auxiliar LiDAR 1ª cobertura, archivo `LEEME.txt`: apartados «Nomenclatura de ficheros» y «Clasificación de los ficheros». Se descarga desde la página de la cobertura: https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura — 03.12.2026.
5. Instituto Geográfico Nacional. Especificaciones Técnicas para el Plan Nacional de Ortofotografía Aérea LiDAR (PNOA-LiDAR), 2020, apartado «Distribución de hojas». https://pnoa.ign.es/resources/archivos/EspTec/191003_Especificaciones_VL_2020.pdf — 03.12.2026.
6. Instituto Geográfico Nacional. 241004-LID3-SPC-LID-00122-IGN, Ed. 2.0, Especificaciones técnicas, nube de puntos, 3ª cobertura, apartado «Distribución de hojas». https://pnoa.ign.es/resources/archivos/EspTec/241004-LID3-SPC-LID-00122-IGN%20%20Ed%202.0%20Esp.%20Tec.NP.pdf — 03.12.2026.
7. Instituto Geográfico Nacional. Especificaciones técnicas de la clasificación datos LiDAR 3ª cobertura, versión 260320, «Nomenclatura NPC01». https://pnoa.ign.es/resources/archivos/EspTec/Especificaciones_tecnicas_clasificacion-LID3.pdf — 03.12.2026.
8. Instituto Geográfico Nacional, CNIG. Descarga masiva de archivos con Java. https://desarrolloweb.ign.es/CentroDescargasV3IHM/txtInfoDesc/ManualDescargaAutomatica_ES.pdf — 03.12.2026.
9. Moral Fernández L., Velasco Tirado A. 2025. The CNIG Download Centre. Free and open use of Spain's geospatial data. *Abstracts of the ICA* 10: 201. https://doi.org/10.5194/ica-abs-10-201-2025
10. Instituto Geográfico Nacional, CNIG. API de acceso y descarga de coberturas (OGC API – Coverages) del Sistema Cartográfico Nacional. https://api-coverages.idee.es — 03.12.2026.
11. Centro de Descargas del CNIG. Buscar en mapa: búsqueda por archivo cargado (Shapefile en ZIP, KML, GPX o GeoJSON; coordenadas WGS84, EPSG:4326); respuesta a la consulta por el recuadro para las tres coberturas; filtro de variantes de color. https://centrodedescargas.cnig.es/CentroDescargas/buscar-mapa — 04.12.2026.
12. Archivo del recuadro `pajares_frame.geojson`, repositorio del libro. https://github.com/ElviraGD-lab/field-to-code-lidar/tree/main/code/ch02
13. Butler H. et al. 2016. RFC 7946. The GeoJSON Format: coordenadas en WGS84, orden «longitud, latitud», contorno cerrado. https://www.rfc-editor.org/rfc/rfc7946
14. Google. Ayuda de Google Maps: Search by latitude & longitude; coordenadas con el clic derecho, la latitud antes que la longitud. https://support.google.com/maps/answer/18539 — 04.12.2026.
