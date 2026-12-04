---
title: "¿Qué datos necesita el proyecto y para qué sirve cada uno?"
site:
  hide_footer_links: true
---

## Dónde lo dejamos

Sabemos qué queremos obtener: la velocidad de crecimiento del bosque por parcelas junto a Puerto de Pajares, con su incertidumbre. Sabemos con qué medimos: con LiDAR desde un avión, que ve tanto la parte alta del bosque como el suelo que hay debajo. Sabemos que sobre nuestro cuadrado de 8 por 8 km hay seis vuelos del PNOA, tres coberturas a cada lado del puerto, y que tomamos las tres. Pero con las nubes de puntos no basta para responder a la pregunta. Antes de descargar nada, aclaramos qué más hace falta y para qué.

## Qué queremos saber

Qué datos necesita el proyecto, cada conjunto para su propio paso, nada «por si acaso». Y qué hay que anotar de cada conjunto para que dentro de medio año tanto nosotros como cualquier otra persona podamos encontrarlo, obtenerlo, leerlo y usarlo legalmente. El resultado de la lección es la tabla de datos. Irá al repositorio `canopy-growth` como archivo `docs/data.md`.

## De la pregunta a los datos

Lo más sencillo es no partir de los datos («qué podríamos descargar»), sino de lo que vamos a calcular. La velocidad de crecimiento en una celda es

```
rate = (h_new - h_old) / years
```

donde `h_new` y `h_old` son la altura del dosel en el vuelo nuevo y en el antiguo, y `years`, cuántas temporadas de crecimiento han pasado entre ellos. Recorremos esta línea de izquierda a derecha y, para cada trozo, nos preguntamos de dónde va a salir.

**La altura del dosel.** La dan las nubes de puntos: con los puntos de suelo se construye la superficie del terreno, con los puntos más altos, la superficie del bosque, y la diferencia es la altura. Así que hacen falta las nubes de los seis vuelos sobre el recuadro: tres coberturas de Asturias y tres de Castilla y León. Las distribuye el centro de descargas del CNIG [1].

**Cuántos años.** Los años de la cobertura no sirven: necesitamos los días en que el avión pasó sobre nuestra zona. Los dan las tablas de pasadas, con la fecha y el sensor de cada pasada, que el CNIG distribuye junto con las nubes [1].

**Si se puede confiar en la diferencia.** Un metro de crecimiento frente a un error de medio metro no es en absoluto lo mismo que un metro frente a un error de cinco centímetros. Cuánto puede equivocarse cada vuelo está escrito en las especificaciones técnicas del PNOA para el contratista [2]. No son datos, sino documentos, pero sin ellos no hay con qué comparar la diferencia.

**Dónde hay bosque y de qué tipo.** La velocidad la queremos para el bosque, no para los prados ni las carreteras, y en el haya, el roble y el pino es distinta. Así que hace falta un mapa forestal: dónde hay bosque de qué tipo y cuál es la especie principal. En España es el Mapa Forestal de España a escala 1:25 000, el MFE25. Sirve de base cartográfica del Cuarto Inventario Forestal Nacional [3].

**Qué crecimiento esperar.** Para comprobarnos hace falta un orden de magnitud independiente. Lo dan las tablas de crecimiento del inventario forestal IFN4, que ya abrimos para el haya [4].

**Crecimiento o tala.** Si entre dos vuelos el bosque se taló o se cayó, la diferencia será negativa, y no se puede apuntar como crecimiento. Así que hace falta una capa donde esté marcado cuándo y dónde desapareció el bosque. Para toda Europa, esa capa es el European Forest Disturbance Atlas, un atlas de perturbaciones del bosque hecho con imágenes de satélite Landsat [5].

**El terreno y las pendientes.** Las nubes ya dan el suelo, pero también hace falta un modelo del terreno ya hecho. Con él comprobamos las altitudes de las nubes, sacamos las pendientes (en una ladera, cualquier error en planimetría se convierte en un error en altitud) y dividimos el bosque por intervalos de altitud. Es el MDT02, un modelo del terreno con paso de 2 m del mismo CNIG [1].

**Dónde más falta hace la respuesta.** Nuestro cliente es quien responde de las líneas. Así que hace falta la posición de las líneas de 400 kV. La da OpenStreetMap, el mapa abierto del mundo que dibujan sus colaboradores [6]. Y la propia norma sobre las distancias a los árboles [7].

Aquí acaba la lista. En ella no hay, por ejemplo, imágenes de satélite: no dan la altura del bosque, y para las perturbaciones ya tenemos un atlas hecho con ellas. La regla es sencilla: un conjunto entra en la tabla solo si responde a su trozo de nuestra línea.

## Cuatro preguntas para cada conjunto

Encontrar los datos es la mitad del trabajo. Dentro de medio año habrá que recordar de dónde salen, de qué versión son y qué se puede hacer con ellos. Y otra persona que quiera repetir nuestro trabajo debe obtener exactamente lo mismo. Para eso hay en la ciencia una lista corta de principios, FAIR [8]. Los datos deben poder **encontrarse** (*Findable*), **obtenerse** (*Accessible*), **leerse** junto con otros datos (*Interoperable*) y **volver a usarse** (*Reusable*). Para nosotros esto se convierte en cuatro preguntas para cada conjunto:

1. Dónde está y cómo se llama: enlace permanente, versión, fecha.
2. Cómo se obtiene: si es libre, si hace falta registrarse o una clave.
3. En qué formato y en qué sistema de coordenadas está.
4. Qué se puede hacer con él: licencia y atribución obligatoria.

Las respuestas a estas preguntas son las columnas de nuestra tabla.

## Licencias: qué permiten y qué exigen

Datos abiertos no quiere decir «sin condiciones». Las condiciones están escritas en la licencia, y nuestros conjuntos tienen, sobre todo, dos.

**CC BY 4.0** la tienen todos los datos del CNIG: las nubes, las tablas de pasadas y el modelo del terreno [10]. Permite copiar, modificar y usar los datos, también en trabajos comerciales. La condición es una: citar al autor y la licencia e indicar qué hemos cambiado [9]. El IGN exige que la atribución esté a la vista, junto a los datos [10]. La misma licencia tiene el atlas de perturbaciones [5].

**ODbL** es la de OpenStreetMap [6], y tiene una segunda condición. La atribución «© OpenStreetMap contributors» hace falta siempre, en cualquier mapa donde se vean sus datos. Y si hemos modificado los datos mismos y los publicamos como base de datos (por ejemplo, la posición precisada de los apoyos), esa base también tiene que salir con ODbL [11]. La imagen del mapa se puede publicar como queramos, pero con la atribución. Una base hecha a partir de su base, solo con la misma licencia.

Para las tablas del inventario, el MITECO pide que se cite la fuente [4]. La licencia del mapa forestal no la hemos encontrado en su página [3], así que en la tabla lo escribimos tal cual: «comprobar al descargar». Mientras no lo comprobemos, no lo usamos en la publicación.

## La tabla de datos del proyecto

Este es el resultado de la lección. Irá al repositorio `canopy-growth` como archivo `docs/data.md`, junto al código. Así, quien abra la herramienta verá sobre qué se apoya.

| Datos | Para qué | Quién los publica | Dónde [n] | Formato, sistema de coordenadas | Licencia | Atribución |
|---|---|---|---|---|---|---|
| Nubes PNOA-LiDAR, coberturas 1.ª a 3.ª, Asturias y Castilla y León | altitud del suelo y del bosque en tres fechas | IGN, CNIG | [1] | LAZ; ETRS89 / UTM 30N | CC BY 4.0 | `LiDAR-PNOA-cob1 2012 CC-BY 4.0 scne.es`: fórmula del CNIG, una por cobertura y año |
| Tablas de pasadas y de calibración | fecha y sensor de cada pasada | IGN, CNIG | [1] | shapefile, PDF | CC BY 4.0 | la misma |
| Especificaciones técnicas PNOA | errores admitidos de cada vuelo | IGN | [2] | PDF | CC BY 4.0 | la misma |
| MDT02, 2.ª cobertura | comprobación de altitudes, pendientes, intervalos de altitud | IGN, CNIG | [1] | ráster de 2 m; ETRS89 / UTM 30N | CC BY 4.0 | «MDT02-cob2 2015-2021 CC-BY 4.0 scne.es» |
| Mapa Forestal de España, MFE25 | dónde hay bosque y de qué especie | MITECO | [3] | capa de mapa | comprobar al descargar | comprobar |
| Tablas de crecimiento IFN4 | crecimiento esperado, comprobación del orden de magnitud | MITECO | [4] | tablas de Excel | citar la fuente | «Fuente: MITECO, IFN4» |
| European Forest Disturbance Atlas | dónde desapareció el bosque entre vuelos | Viana-Soto, Senf (TUM) | [5] | ráster de 30 m; ETRS89-LAEA (EPSG:3035) | CC BY 4.0 | autores, versión, DOI |
| Líneas de 400 kV, OpenStreetMap | dónde más falta hace la respuesta | colaboradores de OSM | [6] | capa vectorial | ODbL 1.0 | «© OpenStreetMap contributors» |
| ITC-LAT 07 | distancia de los conductores a los árboles | BOE | [7] | texto de la norma | texto oficial | enlace al BOE |

El sistema de coordenadas del atlas de perturbaciones es paneuropeo, no el mismo que el de nuestras nubes. Es justo el caso para el que la tabla tiene la columna «formato, sistema de coordenadas»: algo así conviene verlo antes de trabajar, no después.

## Dato curioso

El modelo del terreno MDT02, con el que vamos a comprobar las altitudes de las nubes, está hecho también con LiDAR: con los puntos de suelo de la segunda cobertura del PNOA [1]. Así que no es una comprobación del todo independiente: si la segunda cobertura tiene un error en algún sitio, también está en el modelo. Para nuestro problema no es grave, porque buscamos fallos gordos, como un vuelo entero que ha quedado un metro más alto. Pero hay que saber que la comprobación es medio nuestra: si no, es fácil fiarse de ella más de lo que merece.

## Secretos del programador

- **La tabla de datos vive junto al código.** No en una carpeta aparte de «documentos», sino en el repositorio de la herramienta: el código y la descripción de sus datos cambian juntos.
- **En git no van los datos, sino la manera de obtenerlos.** Las nubes pesan gigabytes y no se meten en el repositorio. Lo que se mete es de dónde y cómo sacarlas.
- **La licencia, con su código estándar.** Las licencias tienen nombres cortos SPDX: `CC-BY-4.0`, `ODbL-1.0`. Los programas que comprueban licencias entienden precisamente esos.
- **La atribución, al pie de la letra.** El texto de la atribución lo copiamos tal como lo pide la fuente, sin contarlo con otras palabras.

## Términos nuevos

| Término | Qué es |
|---|---|
| tabla de datos | lista de los conjuntos del proyecto: qué, para qué, de dónde, en qué formato y con qué condiciones |
| FAIR | principios: los datos se pueden encontrar, obtener, leer y volver a usar |
| licencia | condiciones con las que el autor permite usar los datos |
| CC BY 4.0 | licencia abierta: se puede todo si se cita al autor, la licencia y los cambios |
| ODbL | licencia abierta de bases de datos: atribución siempre, y la base modificada, con la misma licencia |
| atribución (attribution) | texto obligatorio que va junto a los datos o al mapa |
| MFE25 | Mapa Forestal de España 1:25 000 |
| atlas de perturbaciones del bosque | capa donde está marcado cuándo y dónde desapareció el bosque |
| SPDX | nombres cortos estándar de las licencias |

## Si algo falla

- **Datos «por si acaso».** Un conjunto sin su paso en el cálculo solo ocupa disco y tiempo. Si no sabes decir a qué trozo del cálculo responde, no hace falta.
- **La licencia, «luego».** Dentro de medio año, antes de publicar, ya no habrá quien la recuerde. La anotamos el mismo día en que encontramos el conjunto.
- **La atribución con nuestras palabras.** La fuente pide un texto concreto; contarlo con otras palabras puede no cumplir la condición de la licencia.
- **Se ha tomado «abierto» por «sin condiciones».** Casi todos los datos abiertos tienen al menos una condición: la atribución.
- **No se ha anotado la versión.** Del atlas de perturbaciones que hemos descrito ya hay en su página una versión más nueva [5]. Sin el número de versión, dentro de un año nadie repetirá nuestro resultado.

## Tus datos

- **Tu línea de cálculo.** Escribe lo que calcula tu problema en una línea, como nuestra `rate = (h_new - h_old) / years`, y para cada trozo busca un conjunto de datos.
- **Tus cuatro preguntas.** Para cada conjunto, responde dónde está, cómo se obtiene, en qué formato está y qué se puede hacer con él.
- **Tus atribuciones.** Busca en la página de cada fuente qué atribución pide y cópiala al pie de la letra.

## Tres preguntas para pensar

1. ¿Por qué con las nubes de puntos solas no basta para obtener la velocidad de crecimiento del bosque?

::::{dropdown} Respuesta
Las nubes dan solo altitudes. Para obtener la velocidad hay que saber cuánto tiempo ha pasado (tablas de pasadas), si se puede confiar en la diferencia (especificaciones técnicas), dónde hay bosque y de qué tipo (mapa forestal), si no se ha talado (atlas de perturbaciones) y dónde más falta hace la respuesta (líneas).
::::

2. ¿En qué se diferencian para nosotros las licencias CC BY 4.0 y ODbL?

::::{dropdown} Respuesta
Las dos exigen atribución. CC BY 4.0 se queda ahí: con los datos del CNIG podemos hacer lo que queramos si citamos al autor, la licencia y los cambios. ODbL añade una segunda condición: si hemos modificado datos de OpenStreetMap y los publicamos como base de datos, tiene que salir con la misma licencia. La imagen de un mapa con sus líneas se puede publicar como queramos, pero con la atribución.
::::

3. ¿Para qué apuntar la licencia y la atribución en la tabla enseguida y no antes de publicar?

::::{dropdown} Respuesta
Antes de publicar ya no habrá quien las recuerde, y un error con la licencia es incumplir las condiciones con las que nos dieron los datos. La tabla rellenada el día en que encontramos el conjunto convierte el «no hay que olvidarlo» en una regla: antes de publicar no hacemos memoria, miramos.
::::

## Tres ejercicios

1. Queremos publicar en un artículo un mapa de la altura del dosel construido con nubes del PNOA, con las líneas de OpenStreetMap por encima. ¿Qué atribuciones hacen falta? ¿Tiene que salir el propio mapa con ODbL? ¿Y si publicamos la posición de los apoyos que hemos precisado como un archivo de datos aparte?

::::{dropdown} Respuesta
Bajo el mapa hacen falta dos atribuciones: `Obra derivada de LiDAR-PNOA-cob3 2022-2025 CC-BY 4.0 scne.es` —la fórmula del CNIG para lo que se construye con los datos, que ya indica la licencia y que el mapa es derivado (para otra cobertura, su número y año)— y «© OpenStreetMap contributors». El mapa en sí es una imagen y no una base de datos, así que no hace falta publicarlo con ODbL, pero la atribución es obligatoria. El archivo con los apoyos precisados es una base hecha a partir de la base de OSM, así que tiene que salir con ODbL.
::::

2. La densidad del vuelo de Asturias es: primera cobertura, 0,5 puntos/m²; segunda, 1; tercera, 5. ¿Cuántos puntos caen de media en una celda de 20 × 20 m en cada cobertura?

::::{dropdown} Respuesta

```
area = 20 * 20 = 400 m2
points_cov1 = 0.5 * 400 = 200
points_cov2 = 1 * 400 = 400
points_cov3 = 5 * 400 = 2000
```

200, 400 y 2000 puntos.
::::

3. Un ejemplo supuesto. Un pulso ha salido en vertical hacia abajo y ha dado dos retornos: el primero de la parte alta de la copa y el último del suelo, 0,2 microsegundos más tarde. ¿Qué altura tiene el árbol?

::::{dropdown} Respuesta

```
height = c * dt / 2 = 299792458 * 0.2e-6 / 2 = 30.0 m
```

Treinta metros. Se divide entre dos porque la luz ha recorrido esa diferencia dos veces, hacia abajo y de vuelta.
::::

## Notas y fuentes

1. Centro de Descargas del CNIG: LiDAR 1ª, 2ª y 3ª Cobertura; MDT02. https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura, https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura, https://centrodedescargas.cnig.es/CentroDescargas/lidar-tercera-cobertura — 02.12.2026.
2. PNOA, Instituto Geográfico Nacional. PNOA-LiDAR: Especificaciones técnicas. https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas — 02.12.2026.
3. MITECO. Mapa Forestal de España a escala 1:25.000 (MFE25). https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/mapa-forestal-espana/mfe_25.html — 02.12.2026.
4. MITECO. Inventario Forestal Nacional. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html — 02.12.2026.
5. Viana-Soto A., Senf C. European Forest Disturbance Atlas, versión 2.1.1, 2024. Zenodo. https://zenodo.org/records/13333034 — 02.12.2026 (en la página se indica que hay una versión más nueva).
6. OpenStreetMap. Copyright and License. https://www.openstreetmap.org/copyright — 02.12.2026.
7. Real Decreto 223/2008, ITC-LAT 07; texto consolidado oficial BOE-A-2008-5269: https://www.boe.es/eli/es/rd/2008/02/15/223/con — 02.12.2026.
8. Wilkinson M. D. et al. 2016. The FAIR Guiding Principles for scientific data management and stewardship. *Scientific Data* 3: 160018. https://doi.org/10.1038/sdata.2016.18
9. Creative Commons. Attribution 4.0 International (CC BY 4.0). https://creativecommons.org/licenses/by/4.0/ — 02.12.2026.
10. Instituto Geográfico Nacional. Conditions of use of IGN-CNIG digital geographic information (Orden FOM/2807/2015). https://www.ign.es/web/resources/docs/IGNCnig/FOOT-Condiciones_Uso_eng.pdf — 02.12.2026.
11. Open Data Commons. Open Database License (ODbL) v1.0, apartados 4.3 y 4.4. https://opendatacommons.org/licenses/odbl/1-0/ — 02.12.2026.
