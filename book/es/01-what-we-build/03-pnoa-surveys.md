---
title: "¿Qué es el PNOA y qué vuelos hay sobre Puerto de Pajares?"
---

## Dónde lo dejamos

Sabemos que el LiDAR desde un avión da una nube de puntos en la que están tanto la parte alta del bosque como el suelo que hay debajo. La diferencia da la altura del dosel, y dos vuelos del mismo sitio separados por años dan el crecimiento. Así que ahora necesitamos los vuelos mismos: reales, de nuestro sitio, hechos en años distintos. Volar nosotros no hace falta: eso ya lo ha hecho el Estado.

## Qué queremos saber

Qué es el PNOA, qué vuelos láser ha hecho sobre Puerto de Pajares y cuándo. Y además, qué zona tomamos y por qué precisamente las tres coberturas. Al final de la lección tendremos la tabla de nuestros vuelos: comunidad, cobertura, cuándo se voló y qué sabemos ya de cada uno.

## Un plan nacional

PNOA es el Plan Nacional de Ortofotografía Aérea [1]. Al principio solo tomaba fotografías desde el avión. En 2009 se le añadió el LiDAR, y así apareció su parte PNOA-LiDAR [1]. El objetivo está escrito sin rodeos: obtener información tridimensional de todo el territorio de España con LiDAR aerotransportado y hacer con ella nubes de puntos y modelos del terreno [1]. El programa lo dirige el Instituto Geográfico Nacional, pero el proyecto es conjunto: participan varios ministerios y las comunidades autónomas [1]. Las nubes de puntos y todo lo que se ha hecho con ellas lo distribuye el Centro de Descargas del CNIG [1].

La palabra clave aquí es **cobertura**. Una cobertura es un vuelo completo de todo el país. El país no se vuela en una sola temporada, así que una cobertura se alarga varios años. Se divide en zonas grandes, los lotes, y cada lote se vuela en su plazo. Ha habido tres coberturas. Los años de la tabla van del primer al último vuelo según las tablas de lotes [2], [3], [4]:

| Cobertura | Años | Densidad |
|---|---|---|
| 1.ª | 2008–2016 | 0,5 puntos/m² |
| 2.ª | 2015–2021 | de 0,5 a 4 puntos/m², según el lote |
| 3.ª | 2021–2026 | 5 puntos/m² |

En la página del programa las mismas coberturas llevan años más redondos: 2009–2015, 2015–2021 y 2022–2025 [1]. Las tablas de lotes son más precisas. El primer vuelo de la primera cobertura es de abril de 2008, en Catalunya, y el último, de mayo de 2016, en el suroeste de Andalucía [2]. La tercera cobertura empezó en Catalunya ya en 2021, y el resto de comunidades se voló de junio de 2023 a marzo de 2026 [4]. Cuando las fuentes no coinciden, tomamos las fechas de los propios vuelos.

La densidad de la segunda cobertura varía según el lote: en la página del programa se dice tal cual que se voló con una densidad heterogénea, de 0,5 a 4 puntos por metro cuadrado [3]. La precisión en altitud ha pasado en estos años de 40 cm en la primera cobertura a 10 cm en la tercera [1]. Qué significan esos centímetros lo veremos cuando lleguemos a la precisión. Ahora importa otra cosa: para un mismo sitio tenemos tres vuelos hechos con sensores distintos y con años de diferencia. Es justo lo que hace falta para medir el crecimiento.

Y una salvedad que nos servirá enseguida. «Primera cobertura, 2008–2016» no quiere decir que nuestro puerto se volara en 2008 o en 2016. Son los años de todo el país. Cuándo se voló precisamente nuestro sitio hay que mirarlo por el lote, y dentro del lote, por las propias pasadas.

## Por qué sobre el puerto hay seis vuelos y no tres

Puerto de Pajares está en el límite entre Asturias y Castilla y León. En el PNOA cada comunidad autónoma tiene sus propios lotes, y Asturias y el noroeste de Castilla y León se volaron por separado: en años distintos, con contratistas distintos y con sensores distintos. Las páginas del programa lo muestran para cada cobertura [2], [3], [4]. Por eso sobre nuestra zona no hay tres vuelos, sino seis: dos en cada cobertura, uno a cada lado del puerto.

Los plazos de los lotes son ventanas, a veces de un año. Y cuándo pasó el avión justo sobre nuestra zona está anotado en las tablas de pasadas que el CNIG publica junto con los datos [5]. Las leeremos en detalle en el segundo capítulo; de momento vemos qué dicen de nuestro sitio.

| Lado | Cobertura | Ventana de vuelo del lote [2]–[4] | Sobre nuestra zona [5] | Densidad del lote | Hoja |
|---|---|---|---|---|---|
| Asturias | 1.ª | mayo — octubre de 2012 | 16–17 de julio de 2012, una pasada el 26 de agosto | 0,5 | sí |
| León | 1.ª | octubre — noviembre de 2010 | 26 de octubre de 2010 | 0,5 | comienzo de la caída de la hoja |
| Asturias | 2.ª | noviembre de 2020 — julio de 2021 | fecha no indicada en las tablas | 1 | desconocido |
| León | 2.ª | junio — octubre de 2021 | 19 de julio de 2021, una pasada el 7 de octubre | 2 | sí |
| Asturias | 3.ª | mayo de 2024 — febrero de 2026 | 19 de agosto de 2024, dos pasadas el 3 de agosto de 2025 | 5 | sí |
| León | 3.ª | septiembre de 2025 — marzo de 2026 | 26 y 30 de septiembre de 2025 | 5 | sí |

```{figure} ../../images/ch01-03-survey-timeline.svg
:alt: Los seis vuelos sobre nuestro sitio: ventana del lote y fechas de vuelo sobre el sitio

Los seis vuelos sobre nuestro sitio: ventana del lote y fechas de vuelo sobre el sitio
```

En esta tabla ya se ve dónde nos esperan las dificultades.

La primera es octubre de 2010. En esa época el haya empieza a perder la hoja, y de la lección anterior recordamos que el láser, en un bosque caducifolio, ve ante todo el follaje: de él viene el primer retorno. Un bosque que ha perdido parte de la hoja el láser lo ve de otra manera, y compararlo con el bosque de verano hay que hacerlo con cuidado.

La segunda es la segunda cobertura de Asturias. El lote se voló de noviembre de 2020 a julio de 2021, y la fecha del vuelo sobre nuestra zona no está anotada en las tablas. Si se voló en invierno, es un bosque sin hoja; si en julio, con hoja, y para nosotros no da igual. Intentaremos encontrar la fecha en los propios puntos cuando aprendamos a leerlos. De momento escribimos con honestidad: desconocida.

La tercera son los distintos sensores. Incluso en un solo lote de la segunda cobertura de Asturias figuran dos escáneres distintos [3]. Cada aparato ve el bosque un poco a su manera, y también eso habrá que tenerlo en cuenta.

```{figure} ../../images/ch01-03-pnoa-third-coverage-dates.png
:alt: Página de la tercera cobertura del PNOA, tabla de fechas por comunidades, se ven las filas Principado de Asturias y Castilla y León

Página de la tercera cobertura del PNOA, tabla de fechas por comunidades, se ven las filas Principado de Asturias y Castilla y León
```

## Nuestra zona

No trabajamos con toda Asturias, sino con un cuadrado de 8 por 8 kilómetros alrededor del puerto. Sus límites en coordenadas son: X de 270 000 a 278 000 m, Y de 4 759 000 a 4 767 000 m, sistema ETRS89 / UTM, huso 30 norte. El sistema tiene un código corto, EPSG:25830, por el que lo reconoce cualquier programa. ETRS89 es el sistema geodésico oficial de España [7], y en él están también los vuelos del PNOA sobre nuestra zona.

El cuadrado se eligió por varios motivos a la vez. Entra en él el collado del puerto y los dos lados del límite: el municipio de Lena en Asturias y Villamanín en León. Lo cruzan las dos líneas de 400 kV [8]. Las altitudes van de 704 a 2029 m [6], es decir, del fondo del valle a las cumbres, con bosque en todas las altitudes donde lo hay. Y es lo bastante pequeño para que todos los vuelos quepan en un solo ordenador: 64 km². Podríamos haber tomado un cuadrado mayor, pero todo aquello por lo que estamos aquí ya ha entrado en este.

## Para qué las tres coberturas

Para el crecimiento bastarían dos vuelos: restar de la altura nueva la antigua. ¿Para qué entonces el tercero?

Dos vuelos dan una sola diferencia, y no hay con qué comprobarla. Si uno de los vuelos ha quedado un poco más alto de lo que debería, ese error pasa entero al crecimiento y no lo notamos. Con tres vuelos tenemos dos diferencias. Si el bosque creció de forma regular, el vuelo intermedio debe caer sobre la recta entre el primero y el último. Si no cae, es que algo va mal: o los vuelos no encajan entre sí, o en ese sitio el bosque se taló o se cayó. Un topógrafo lo conoce por el triángulo: dos ángulos dan el tercero por cálculo, y tres ángulos medidos dan un error de cierre, por el que se ve cuánto se puede confiar en las mediciones.

```{figure} ../../images/ch01-03-three-surveys-line.svg
:alt: Tres vuelos y una recta: si un vuelo está desplazado, el punto central se sale de la recta; esquema sin valores reales

Tres vuelos y una recta: si un vuelo está desplazado, el punto central se sale de la recta; esquema sin valores reales
```

Por eso tomamos las tres coberturas. La serie principal es la asturiana: los vuelos de 2012 y de 2024 están hechos en verano, con hoja, y entre ellos hay doce temporadas de crecimiento. La serie leonesa va al lado. Comparar las dos series sobre el bosque común es una comprobación más: dos series independientes del mismo bosque deben dar un crecimiento parecido.

## Dato curioso

En la página de la primera cobertura se ve que las exigencias de precisión en altitud cambiaron durante la cobertura. En los primeros lotes, de Catalunya al noroeste de Castilla y León, son 0,40 m, y en los posteriores, a partir de Galicia occidental, 0,20 m [2]. El límite pasó justo por nuestro puerto. León se voló en 2010 con la exigencia antigua, y Asturias en 2012, con la nueva, el doble de estricta. La misma cobertura, el mismo puerto, y la precisión es distinta a cada lado.

## Secretos del programador

- **Las fechas, en formato año-mes-día.** `2010-10-26`, y no «26.10.2010»: estas fechas se ordenan bien como texto, y los programas las leen sin errores.
- **Cada vuelo, con un nombre corto.** Comunidad y año: `AST_2012`, `CYL_2010`. Así, en las tablas, en los archivos y en el código un mismo vuelo se llama siempre igual.
- **De dónde sale la fecha, lo anotamos.** La ventana del lote y la fecha de la pasada son cosas distintas. Junto a cada fecha escribimos de qué tabla está sacada.

## Términos nuevos

| Término | Qué es |
|---|---|
| PNOA | Plan Nacional de Ortofotografía Aérea; PNOA-LiDAR es su parte láser |
| cobertura | un vuelo completo de todo el país; dura varios años |
| lote | zona grande que se vuela con un solo encargo; cada lote tiene sus plazos, su contratista y su sensor |
| CNIG | Centro Nacional de Información Geográfica: distribuye los datos del PNOA a través de su centro de descargas |
| EPSG:25830 | código del sistema de coordenadas ETRS89 / UTM, huso 30 norte |
| serie de vuelos | los tres vuelos de una comunidad sobre un mismo sitio: la serie asturiana y la leonesa |
| caída de la hoja | época en la que los árboles caducifolios pierden la hoja; el láser ve ese bosque de otra manera |

## Si algo falla

- **Se han tomado los años de la cobertura por la fecha del vuelo.** «2008–2016» son los años de todo el país. La fecha de nuestro sitio la miramos por el lote y por las pasadas.
- **Se ha tomado la ventana del lote por la fecha del vuelo.** El lote de la segunda cobertura de Asturias se voló durante nueve meses; sobre nuestra zona el avión pasó un único día de esos meses.
- **Se han juntado los dos lados del puerto en una sola serie.** Los vuelos asturianos y los leoneses se hicieron en años distintos y con sensores distintos. No se mezclan, se comparan.
- **Se ha sustituido una fecha desconocida por una suposición.** Si no hay fecha, se escribe tal cual: «desconocida». Una suposición en una tabla de datos, un mes después, parece un hecho.

## Tus datos

- **Tus vuelos.** En las páginas de las tres coberturas del PNOA, busca el lote en el que cae tu zona y apunta las ventanas de vuelo de cada cobertura.
- **Tu límite.** Si la zona está en el límite entre dos comunidades, sobre ella hay el doble de vuelos. Cuenta cuántos tienes.
- **Tu hoja.** Para cada vuelo, apunta en qué mes pudo hacerse y piensa si el bosque tenía hoja.

## Tres preguntas para pensar

1. ¿Por qué sobre Puerto de Pajares hay seis vuelos y no tres?

::::{dropdown} Respuesta
El puerto está en el límite entre dos comunidades autónomas, y en el PNOA cada una tiene sus propios lotes. Asturias y Castilla y León se volaron por separado en cada una de las tres coberturas, así que sobre nuestra zona hay dos vuelos en cada cobertura.
::::

2. ¿Qué aporta el tercer vuelo, si el crecimiento se puede calcular con dos?

::::{dropdown} Respuesta
Una comprobación. Con dos vuelos sale una sola diferencia, y el error de uno de los vuelos no se puede distinguir del crecimiento. Con tres vuelos, el intermedio debe caer sobre la recta entre los extremos si el bosque creció de forma regular. Si no cae, vemos que algo va mal: los vuelos no coinciden o el bosque se taló. Es como el error de cierre en un triángulo con los tres ángulos medidos.
::::

3. ¿Por qué nos preocupan el vuelo de León de octubre de 2010 y la segunda cobertura de Asturias?

::::{dropdown} Respuesta
Los dos pueden mostrar el bosque sin hoja. En octubre el haya empieza a perder la hoja. Y de la segunda cobertura de Asturias no se conoce la fecha sobre nuestra zona; el lote se voló de noviembre a julio. El láser, en un bosque caducifolio, ve ante todo el follaje, así que un bosque sin hoja lo ve de otra manera, y comparar ese vuelo con uno de verano hay que hacerlo con cuidado.
::::

## Tres ejercicios

1. La densidad de la primera cobertura es de 0,5 puntos/m², y la de la tercera, de 5 puntos/m². ¿Cuántos puntos caen de media en un cuadrado de 25 × 25 m en cada cobertura y cuántas veces más hay en la tercera?

::::{dropdown} Respuesta

```
area = 25 * 25 = 625 m2
points_cov1 = 0.5 * 625 = 312.5
points_cov3 = 5 * 625 = 3125
ratio = 3125 / 312.5 = 10
```

Unos trescientos puntos frente a tres mil, diez veces más. Es el «vuelo antiguo diez veces menos denso que el nuevo» del prólogo.
::::

2. Un pulso láser ha vuelto al cabo de 8 microsegundos. ¿Qué distancia ha medido?

::::{dropdown} Respuesta

```
range = c * t / 2 = 299792458 * 8e-6 / 2 = 1199 m
```

Unos 1200 m. Se divide entre dos porque la luz ha recorrido ese camino dos veces, de ida y de vuelta.
::::

3. El roble albar gana en Asturias 0,124 m/año [9]. ¿En cuántos años recorrería toda la distancia de 4,30 m que la norma exige para una línea de 400 kV?

::::{dropdown} Respuesta

```
years = 4.30 / 0.124 = 34.7
```

Unos treinta y cinco años: algo más rápido que el haya de media en Asturias, con la que salían unos treinta y siete.
::::

## Notas y fuentes

1. PNOA, Instituto Geográfico Nacional. PNOA-LiDAR: Presentación. https://pnoa.ign.es/web/portal/pnoa-lidar/presentacion — 08.12.2026.
2. PNOA, IGN. PNOA-LiDAR: Primera cobertura (tabla de lotes: AST, CYL NW). https://pnoa.ign.es/web/portal/pnoa-lidar/primera-cobertura — 08.12.2026.
3. PNOA, IGN. PNOA-LiDAR: Segunda cobertura (tabla de lotes: AST, CyL-NW). https://pnoa.ign.es/web/portal/pnoa-lidar/segunda-cobertura — 08.12.2026.
4. PNOA, IGN. PNOA-LiDAR: Tercera cobertura (tabla por comunidades: Principado de Asturias, Castilla y León). https://pnoa.ign.es/web/portal/pnoa-lidar/tercera-cobertura — 08.12.2026.
5. Instituto Geográfico Nacional. PNOA-LiDAR, Información auxiliar: tablas de pasadas de la 1.ª, 2.ª y 3.ª cobertura, Asturias y Castilla y León. Centro de Descargas del CNIG: https://centrodedescargas.cnig.es — 01.12.2026. Atribución: fórmula del CNIG para cada cobertura, por ejemplo `LiDAR-PNOA-cob1 2012 CC-BY 4.0 scne.es`.
6. CNIG, IGN. MDT02, 2.ª cobertura, hojas MTN25 0078-3 y 0103-1; altitudes en el recuadro X 270 000–278 000, Y 4 759 000–4 767 000 (EPSG:25830); cálculo propio, 01.12.2026. https://centrodedescargas.cnig.es — «Obra derivada de MDT02-cob2 2015-2021 CC-BY 4.0 scne.es».
7. Real Decreto 1071/2007, de 27 de julio, por el que se adopta ETRS89 como sistema geodésico oficial en España (BOE-A-2007-15822). https://www.boe.es/buscar/pdf/2007/BOE-A-2007-15822-consolidado.pdf — 02.12.2026.
8. © colaboradores de OpenStreetMap (ODbL): líneas de 400 kV en el recuadro. https://www.openstreetmap.org — datos del proyecto, 04.10.2026.
9. MITECO. Cuarto Inventario Forestal Nacional, Principado de Asturias, tabla 926, archivo `33-926.xls`, roble albar – código 042, media ponderada de 694 árboles; cálculo propio, 02.12.2026. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html
