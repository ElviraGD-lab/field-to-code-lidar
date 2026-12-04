---
title: "Prólogo. El puerto, el bosque y los conductores"
---

## Un lugar difícil para todos

Puerto de Pajares es un puerto de la cordillera Cantábrica, en el límite entre Asturias y León. Para un primer proyecto se suele elegir un sitio más fácil: llano, bien volado, con un bosque sencillo. Nosotros hemos hecho lo contrario a propósito, porque aquí lo tienen difícil todos a la vez. Lo tienen difícil quienes viven aquí, quienes responden de las líneas eléctricas y quienes intentan medir algo desde un avión. Si el método aguanta este sitio, en sitios más fáciles no habrá que preocuparse por él. Y si no aguanta, mejor saberlo aquí que después.

Trabajamos en un cuadrado de 8 por 8 kilómetros alrededor del puerto. Cuando calculamos con el modelo digital del terreno qué desnivel tiene, salió de 704 a 2029 metros [1]. Es más de un kilómetro de altitud en una zona que a pie se cruza en un par de horas. La mitad del territorio tiene más de 27° de pendiente, y más de un tercio, más de 30°. Treinta grados es más o menos la pendiente de la escalera de una casa corriente, así que lo más fácil es imaginar nuestro cuadrado como una escalera de varios kilómetros cubierta de hayas. Por esa escalera suben dos líneas de 400 kV; la del este tiene en nuestro cuadrado 33 apoyos y 34 vanos [9].

Lo más peligroso aquí para el bosque y los conductores no es el frío ni el viento por sí mismos, sino la nieve húmeda fuera de temporada. Si cae a finales de otoño, cuando el haya todavía tiene hoja, o al final del invierno, la copa carga un peso que el árbol no soporta, y cae: sobre un conductor o sobre la carretera.

Cómo es esto en la práctica se ve bien en febrero de 2018. El 112 Asturias informaba entonces de unos 10 000 abonados sin suministro eléctrico, de ellos unos 2500 en Mieres, Aller y Lena, y daba las causas: árboles caídos, argayos, hielo y nieve [3]. Pero lo más importante de aquella nota es otra cosa. Las brigadas no podían llegar a las averías, porque las carreteras y los puertos estaban cortados por la nieve y por esos mismos árboles caídos. Y las centrales telefónicas se quedaron sin alimentación, de modo que la comunicación solo volvió cuando se repararon las líneas. Sale una cadena cerrada. Un árbol cae sobre el conductor, otro corta la carretera que lleva hasta ese conductor, y ya no hay por dónde avisar de dónde está exactamente el problema.

En octubre de ese mismo año pasó algo parecido, y este caso ya no lo conocemos por la prensa, sino por los datos. El Servicio de Emergencias del Principado de Asturias nos envió, a petición nuestra, la tabla de llamadas al 112 sobre árboles y líneas de catorce años: 35 461 incidencias [2]. El 28 de octubre de 2018 hay en ella 259 incidencias en toda Asturias; es el quinto día con más incidencias de todo el periodo. Más de la mitad son árboles y ramas sobre carreteras y sobre coches, otras 79 son árboles caídos, 30 son llamadas porque no hay luz y 17 son por conductores y apoyos caídos. En el municipio de Lena, donde está el puerto, hubo aquel día veinte llamadas.

Estos números hay que leerlos con cuidado, y el propio servicio avisa de por qué. Son llamadas, no daños comprobados, y un mismo caso pudo entrar dos veces en la tabla con tipos distintos [2]. Y el árbol que cayó donde no había nadie para llamar no entró en ella. Así que con la tabla no se pueden contar los daños. En cambio, el temporal se ve en ella con claridad, y se ve su firma: árboles, carreteras y conductores, el mismo día.

El puerto tiene también una dificultad para nosotros mismos, para los que medimos. España ha volado tres veces todo el país con láser desde un avión: es el programa PNOA. Pero por Puerto de Pajares pasa el límite de dos comunidades, y cada una voló por su cuenta: en su año, con su contratista y con su sensor. Por eso sobre nuestro cuadrado no hay tres vuelos, sino seis [4]. Por el lado de Asturias se voló en julio de 2012, después otra vez —la fecha de ese vuelo no la hemos encontrado en los metadatos— y en agosto de 2024. Por el lado de León, el 26 de octubre de 2010, en julio de 2021 y en septiembre de 2025. Octubre de 2010 nos puso en guardia enseguida: en esa época el haya ya pierde la hoja, y el láser ve ese bosque de una manera muy distinta a la del verano. Los sensores también son distintos: uno tiene un campo de visión de 60° y otro de 26°. Comparar entre sí vuelos así es un trabajo aparte, y en él está la mayor dificultad de este libro.

## El proyecto Pajares

La distancia entre los conductores y los árboles la fija en España la norma ITC-LAT 07. Exige mantener entre el conductor y el árbol un metro y medio más una corrección por la tensión; para una línea de 400 kV salen 4,30 metros. Aparte, la norma manda talar los árboles que alcanzarían los conductores si se inclinan o caen [6].

La regla es sensata, pero su pregunta es estrecha: si el árbol alcanzará el conductor en caso de caer. La posición de los conductores se toma según la temperatura; el viento no interviene en este requisito [6]. Y si el árbol caerá de verdad, la norma no lo pregunta en absoluto. En una línea de montaña esto se nota especialmente. El bosque está en la ladera, por encima de los conductores, y casi cualquier árbol alto de la franja a lo largo de la línea cumple el «alcanzará». Árboles así hay miles; talarlos todos no se puede, y tampoco hace falta. Hace falta un orden: por cuáles empezar.

Ese orden es lo que queremos obtener, y para él no basta la geometría. Hay que saber con qué rapidez se acerca el bosque a los conductores, qué han hecho ya los temporales con este bosque y dónde es más probable que lo vuelvan a hacer. De estas tres preguntas nació el proyecto, con una parte para cada una.

La primera parte es la velocidad de crecimiento del bosque junto a la línea. Un árbol que hoy no llega al conductor llegará dentro de unos años, y conviene saber dentro de cuántos. Esto es `canopy-growth`, y a ello está dedicado este libro.

La segunda es qué han hecho ya los temporales con este bosque: dónde y cuándo cayó y dónde se fue la luz en esos mismos días. Es el catálogo abierto de eventos `storm-forest-damage`.

La tercera une las dos primeras: en qué tramos es más probable que el bosque caiga sobre la línea en el próximo temporal. Es `powerline-treefall-risk`.

El problema no es solo español. Tras la borrasca Arwen, el regulador británico contó casi un millón de hogares sin luz, de los que casi cuatro mil esperaron el suministro más de una semana, y la mayor parte de los daños en la red los causaron el viento y los árboles y ramas caídos sobre las líneas [7].

Los límites del proyecto hay que entenderlos desde el principio. No señalará con el dedo un árbol concreto ni sustituirá los vuelos que las compañías de red encargan para sus líneas: sus datos son decenas de veces más densos. Nuestro resultado son los tramos por los que conviene empezar y una respuesta honesta sobre cuánto se puede confiar en ello. El crecimiento del bosque y el riesgo de los árboles no los calculamos, claro, solo nosotros: lo hacen también las empresas y los científicos. Pero lo hacen con datos cerrados, y desde fuera no se puede comprobar. Lo nuestro es al revés: los datos son gratuitos y nacionales, el código es abierto y cada número se puede volver a calcular.

## `canopy-growth`: por dónde empezamos y por qué es difícil

La idea de la herramienta cabe en una línea. Tenemos la altura del bosque en 2012 y la altura del mismo bosque en 2024; restamos una de otra, dividimos entre el número de años y obtenemos la velocidad de crecimiento. La dificultad se ve en cuanto se estiman dos números: cuánto buscamos y con qué precisión medimos.

**Datos del cálculo**

| Símbolo | Qué es | Valor | De dónde |
|---|---|---|---|
| `rate_mean` | crecimiento medio en altura del haya en Asturias | 0,117 m/año, 3285 árboles | [8] |
| `rate_pass` | lo mismo a la altitud del puerto, 1201–1400 m | 0,104 m/año, 777 árboles | [8] |
| `years` | temporadas de crecimiento entre los vuelos de 2012 y 2024 | 12 | [4] |
| `rmse_z` | error de altitud admitido en el vuelo de 2012 | 0,20 m | [5] |

Primero, cuánto buscamos:

```
growth = rate * years
growth_pass = 0.104 * 12 = 1.25 m
growth_mean = 0.117 * 12 = 1.40 m
```

En doce años el haya gana entre 1,2 y 1,4 metros. Eso es lo que tenemos que llegar a ver.

Ahora, con qué precisión medimos. Según las especificaciones técnicas, al vuelo de 2012 se le permite un error de altitud de 0,20 metros. Al principio parece que hay mucho margen: un metro veinte frente a veinte centímetros. Pero en el mismo documento hay una salvedad que parece escrita para nuestro puerto: en bosque cerrado y en pendientes fuertes se admite un error de hasta tres veces ese valor [5].

```
error_forest = 3 * rmse_z = 3 * 0.20 = 0.60 m
```

Sesenta centímetros al lado de un crecimiento de un metro veinte ya no son un margen, sino la mitad de lo que buscamos. Por el lado de León, las tolerancias del vuelo antiguo son el doble de amplias [5], y allí el error admitido en bosque en ladera se iguala al propio crecimiento. Y esto es solo lo que está escrito en los documentos. El vuelo antiguo es diez veces menos denso que el nuevo, y a una malla de puntos poco densa se le escapa más a menudo la punta misma de la copa, de modo que en ella el árbol parece más bajo de lo que es.

De aquí sale la pregunta de todo el libro: **¿se puede medir con tres coberturas de PNOA de distinta calidad cuánto ha crecido el bosque y distinguir el crecimiento real del error del vuelo?**

La respuesta aún no la sabemos; en eso está el sentido del trabajo. Pero tenemos en qué apoyarnos, y el apoyo principal es que tenemos tres vuelos y no dos. El tercero no está para hacer bulto. Un topógrafo lo conoce por el triángulo. Con dos ángulos medidos, el tercero se obtiene por cálculo; tres ángulos medidos dan un error de cierre, y por él se ve cuánto se puede confiar en los tres. Con la altura del bosque pasa lo mismo. Si el bosque creció de forma regular, el vuelo intermedio debe caer sobre la recta entre el primero y el último. Si no cae, es que o bien los vuelos no encajan entre sí, o bien en ese sitio se taló el bosque. Con dos fechas eso no se puede saber nunca.

A la salida, la herramienta debe dar tres cosas. Un mapa de la velocidad de crecimiento en metros por año, siempre con su incertidumbre. La ficha de cada pasada de cada vuelo: si sirve o no y por qué. Y un informe de dónde se puede confiar en el número. Y para que no solo un programador pueda usar la herramienta, al final montaremos con ella un complemento para QGIS. Servirá a quienes mantienen las calles bajo las líneas, a los servicios forestales y a todos los que quieren comparar vuelos nacionales de distintos años y no saben si se puede.

El crecimiento de un árbol individual la herramienta no lo mostrará: con la densidad de puntos antigua no se puede hacer con honestidad, y solo saldrán parcelas de 20–30 metros. Tampoco dirá la causa del crecimiento.

Y para una cosa conviene estar preparados de antemano. Para el haya vieja y lenta, la respuesta puede acabar siendo esta: «el crecimiento es menor de tantos centímetros al año; estos vuelos no permiten decirlo con más precisión». Eso también es un resultado, y lo anotaremos con un número. Pero entonces hay que comprobar que la herramienta sabe no solo poner límites, sino también medir. Para eso tenemos una segunda zona, el norte de Galicia, donde crece el eucalipto, y crece varias veces más rápido que el haya. Allí llegaremos al final y lo ejecutaremos todo a ciegas: con el mismo código y los mismos ajustes, sin retocar nada.

Empezamos por el principio: qué es el LiDAR y cómo mide, qué hay en un archivo de puntos, cómo se trabaja con ellos. No hace falta saber nada de LiDAR de antemano. Tenemos una sola regla, y la mantendremos todo el libro: primero anotamos qué esperamos obtener y solo después calculamos. Si no, es demasiado fácil convencerse de que ha salido justo lo que tenía que salir.

## Notas y fuentes

1. CNIG, Instituto Geográfico Nacional. MDT02, 2.ª cobertura, hojas MTN25 0078-3 y 0103-1. Altitudes y pendiente sobre la malla de 2 m en el recuadro X 270 000–278 000, Y 4 759 000–4 767 000 (EPSG:25830); cálculo propio, 01.12.2026. https://centrodedescargas.cnig.es — «Obra derivada de MDT02-cob2 2015-2021 CC-BY 4.0 scne.es».
2. Fuente: Servicio de Emergencias del Principado de Asturias (SEPA) – 112 Asturias. Extracción de 19/11/2026. Tabla de incidencias 15.06.2012–19.11.2026; cálculo propio, 01.12.2026.
3. 112 Asturias. «112 Asturias coordinará las actuaciones para el restablecimiento del suministro eléctrico y telefónico», febrero de 2018. https://www.112asturias.es/112-asturias-coordinara-actuaciones-para-restablecimiento-suministro-electrico-telefonico — consultado el 01.12.2026.
4. Instituto Geográfico Nacional. PNOA-LiDAR, Información auxiliar: tablas de pasadas de las tres coberturas, Asturias y Castilla y León. https://centrodedescargas.cnig.es — consultado el 01.12.2026. Atribución: fórmula del CNIG para cada cobertura, por ejemplo `LiDAR-PNOA-cob1 2012 CC-BY 4.0 scne.es`.
5. Instituto Geográfico Nacional. Especificaciones técnicas PNOA: 2010, versión 100113; 2012, versión 120117; filas «Precisión general altimétrica» y «Precisión global horizontal nadiral». PDF consultado el 01.12.2026. https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas
6. Real Decreto 223/2008, ITC-LAT 07, apartados 5.2 (tabla 15) y 5.12.1; texto consolidado oficial BOE-A-2008-5269: https://www.boe.es/eli/es/rd/2008/02/15/223/con — 02.12.2026. Aclaraciones: Guía técnica de aplicación ITC-LAT 07, Ministerio de Industria, abril de 2019, revisión 2: https://industria.gob.es/Calidad-Industrial/seguridadindustrial/instalacionesindustriales/lineas-alta-tension/Paginas/lineas-alta-tension.aspx
7. Ofgem. Informe sobre el funcionamiento de las redes tras la borrasca Arwen, 9 de junio de 2022. https://ofgem.gov.uk/publications/ofgem-publishes-full-report-following-six-month-review-networks-response-storm-arwen — 01.12.2026.
8. MITECO. Cuarto Inventario Forestal Nacional, Asturias, tabla 926 (archivo `33-926.xls`), haya: código 071; medias ponderadas por el número de árboles, cálculo propio, 01.12.2026. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html
9. © colaboradores de OpenStreetMap (ODbL): líneas de 400 kV en el recuadro; apoyos comprobados con la ortofoto de PNOA. Tablas del proyecto consultadas el 01.12.2026. https://www.openstreetmap.org
