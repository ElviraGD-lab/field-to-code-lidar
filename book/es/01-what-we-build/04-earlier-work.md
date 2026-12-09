---
title: "¿Cómo se ha medido ya el crecimiento del bosque con vuelos LiDAR repetidos y dónde se cometieron errores?"
---

## Dónde lo dejamos

El problema está planteado: hace falta un mapa de la velocidad de crecimiento en altura del bosque, en metros por año, con su intervalo de incertidumbre, por parcelas de 20–30 m. Tenemos un número del inventario para comparar: el haya en Asturias crece en altura 0,117 m/año, medido en 3285 árboles. También sabemos cómo se obtiene el crecimiento con el LiDAR: construimos la altura del dosel con cada vuelo y restamos una de otra. Tenemos tres vuelos, uno por cada una de las tres coberturas del PNOA. La densidad ha pasado de 0,5 puntos/m² en la primera cobertura a 5 en la tercera. La serie principal es la asturiana, de 2012 y 2024, y los dos vuelos son de verano, con el bosque con hoja.

Queda abierta una pregunta: si alguien ha hecho esto antes que nosotros y en qué se equivocó.

## Qué queremos saber

Antes de calcular nada, un proyecto científico mira qué se ha hecho ya. Hay dos razones. La primera, no inventar otra vez lo que ya existe. La segunda es más importante: los errores ajenos salen gratis. Si alguien restó dos vuelos y obtuvo un crecimiento el doble del real, nos conviene saberlo de antemano.

Vamos a leer cinco trabajos. No nos interesa todo lo que dicen, sino tres cosas: qué midieron, de qué manera y dónde se equivocaron. Al final de la lección tendremos una tabla «quién, qué midió, con qué error» y una lista corta de lo que nos llevamos de ella a nuestro proyecto.

## Dos caminos: medir el pasado o predecir el futuro

Empezamos por una revisión. Una revisión es un trabajo que reúne y compara otros trabajos sobre un tema. Conviene empezar por ella, porque enseguida da el mapa del tema.

Tompalski y sus coautores reunieron en 2021 los trabajos en los que el crecimiento del bosque se estima con nubes de puntos [1]. Dividen todos los enfoques en dos grupos:

1. **Medir el crecimiento que ya ha ocurrido**, con dos o más vuelos. Se pueden comparar las propias nubes de puntos, las celdas de una malla o los árboles individuales.
2. **Predecir.** El crecimiento medido se mete en modelos de crecimiento del bosque y se calcula cómo será el bosque más adelante.

El detalle también puede ser de dos niveles: el árbol individual o la parcela (la celda) [1].

Nuestro proyecto pertenece al primer grupo, y nuestro nivel es la parcela. Medimos el crecimiento pasado por celdas de 20–30 m. La predicción no nos hace falta: el pliego de condiciones pregunta a qué velocidad crece el bosque, no cómo será.

## Primer error: los vuelos están a distinta altura

Riofrío y sus coautores trabajaron en Canadá, en el bosque de investigación de Petawawa, en Ontario, que es un bosque mixto templado [2]. Allí hay cuatro vuelos LiDAR, todos con hoja: de 2005, 2012, 2016 y 2018. Como vuelo de referencia, los autores tomaron el de 2012.

Primero comprobaron si los vuelos coincidían allí donde no crece nada. Para eso tomaron 4183 puntos en carreteras. No coincidían. El terreno del vuelo de 2005 quedó de media 0,36 m más alto que el del vuelo de referencia de 2012, el de 2016 0,79 m más bajo y el de 2018 0,08 m más alto [2].

Después de la corrección, el crecimiento cambió mucho [2]:

| Periodo | Crecimiento sin corrección | Crecimiento con corrección |
|---|---|---|
| 2005–2018, total | 1,92 m | 2,63 m |
| 2016–2018, por año | 0,63 m/año | 0,33 m/año |

La corrección funciona en los dos sentidos. En los trece años sumó 0,71 m al crecimiento. Pero en el intervalo corto 2016–2018 lo redujo casi a la mitad: el vuelo de 2016 quedó más bajo y, sin corrección, el bosque parecía haber crecido de más. La razón se entiende: el desplazamiento del vuelo se divide entre el número de años. Lo calculamos nosotros. Un desplazamiento de 0,79 m dividido entre 2 años da 0,40 m/año de crecimiento falso o de pérdida falsa. Es más de tres veces lo que crece en total nuestra haya. El mismo desplazamiento en 12 años da 0,066 m/año, y eso sigue siendo más de la mitad del crecimiento del haya.

```{figure} ../../images/ch01-04-offset-short-long.svg
:alt: El mismo desplazamiento de un vuelo, 0,79 m: en 2 años da 0,40 m/año de crecimiento falso, en 12 años 0,066 m/año

El mismo desplazamiento de un vuelo, 0,79 m: en 2 años da 0,40 m/año de crecimiento falso, en 12 años 0,066 m/año
```

Otro resultado honesto del mismo trabajo: el crecimiento de las parcelas según el LiDAR coincidió mal con el crecimiento medido en campo, R² = 0,12 [2]. Es decir, incluso después de la corrección, una parcela medida con LiDAR y una parcela medida en campo no son la misma medición.

**Qué nos llevamos:** antes de restar los vuelos, comprobarlos en altitud en sitios donde no crece nada. Cuanto más corto es el intervalo, más estricta tiene que ser la comprobación.

## Segundo error: los árboles salen más bajos de lo que son

Zhao y sus coautores hicieron cuatro vuelos LiDAR sobre una misma zona de Escocia, de 2002 a 2012 [3]. Las alturas de los árboles individuales según el LiDAR coincidieron bien con las de campo (r = 0,94), pero de media salieron 1,5 m más bajas. Comprobaron 598 árboles [3].

Solo hemos leído el resumen, así que el mecanismo que dan los autores no lo hemos comprobado nosotros. La explicación que conocemos la vimos en la lección sobre el LiDAR: con poca densidad, el pulso da a menudo en la copa de lado y no en la punta, y el árbol sale en la nube más bajo de lo que es.

De aquí sacamos una conclusión que todavía hay que comprobar con nuestros datos. En la primera cobertura hay 0,5 puntos/m², y en la tercera, 5. Si el vuelo antiguo rebaja la altura más que el nuevo, la resta mostrará un crecimiento mayor que el real. Entonces el error no es aleatorio, sino que va en un solo sentido.

**Qué nos llevamos:** la distinta densidad de los vuelos da un sesgo del crecimiento en un solo sentido. Hay que estimarlo, no confiar en que se compense con la media.

## Tercer error: el sensor y la estación del año

Gretler y sus coautores compararon tres vuelos en Suiza, de 2014, 2019 y 2020, hechos con sensores distintos y con ajustes distintos [4]. La altura del dosel casi no dependía de los ajustes. Los indicadores de densidad de la copa, en cambio, resultaron muy sensibles, sobre todo a la frecuencia de pulsos del sensor (PRF) [4]. Es un preprint: todavía no ha pasado la revisión por pares. Por eso nos apoyamos en él con cuidado.

Para la estación del año tenemos un ejemplo propio, español. De él trata el apartado siguiente.

**Qué nos llevamos:** nuestro proyecto mide altura, no densidad. Según este trabajo, la altura es justamente lo que menos sufre con el cambio de sensor.

## Qué se ha hecho ya con el PNOA

Tanase y sus coautores hicieron en 2026 lo que más se parece a nuestro problema [5]. Para toda la España peninsular compararon la primera cobertura del PNOA (0,5 puntos/m²) con la segunda (de 0,5 a 4 puntos/m²) [5]. La altura del bosque la tomaron como P98: la altura por debajo de la cual quedan el 98 % de los puntos de la parcela. El punto más alto no se toma, porque un solo punto casual (un pájaro, un cable) puede estropearlo.

Resultados [5]:

- de media en todo el país, el P98 crece 0,2 m/año;
- en los bosques atlánticos (Asturias, Cantabria, País Vasco, Navarra), 0,33 m/año, y en los mediterráneos, 0,12 m/año;
- frente a las parcelas de campo del inventario medidas como mucho un año después del LiDAR, la altura se equivoca de media no más de 0,2 m.

Y un error que los autores mostraron con honestidad. Excluyeron Galicia de las medias: aproximadamente la mitad de la comunidad se voló en la primera cobertura sin hoja. El crecimiento allí salió de 0,8 m/año [5], y eso es sobre todo no crecimiento, sino las hojas que no estaban en el primer vuelo.

Ahí está la estación del año. Un bosque caducifolio sin hoja lo ve el LiDAR más bajo y más ralo. Si el primer vuelo es de invierno y el segundo de verano, la resta mostrará un «crecimiento» que no ha existido. El haya es caducifolia, así que para nosotros es un peligro directo. Nuestra serie asturiana 2012–2024 está volada en verano, con hoja, y esquiva esta trampa.

Ahora comparamos los números. Según el LiDAR, el bosque atlántico crece 0,33 m/año, y según el inventario, el haya crece 0,117 m/año. La diferencia es de casi el triple. No tiene por qué ser un error: se miden cosas distintas. El inventario mide el mismo árbol. El P98 mide la parcela, y en ella las copas se cierran, el bosque joven va creciendo y hay plantaciones de eucalipto (0,439 m/año, también según nuestra tabla del inventario). Pero de momento esto es nuestra explicación y no un hecho comprobado. La pregunta queda abierta, y la comprobaremos en nuestra zona.

## Tabla de trabajos y errores

| Quién | Dónde, vuelos | Qué midió | El error y su tamaño | Qué nos llevamos |
|---|---|---|---|---|
| Tompalski et al. 2021 [1] | revisión | maneras de estimar el crecimiento con nubes | — | nuestro camino: el crecimiento pasado, al nivel de parcela |
| Riofrío et al. 2022 [2] | Canadá, 4 vuelos 2005–2018 | crecimiento en altura de parcelas | desplazamiento de los vuelos en altitud de hasta 0,79 m; sin corrección, crecimiento 2016–2018 casi el doble | comprobar los vuelos en sitios inmóviles antes de restar |
| Zhao et al. 2018 [3] | Escocia, 4 vuelos 2002–2012 | altura y crecimiento de árboles | altura de los árboles 1,5 m por debajo de la de campo (598 árboles) | estimar cuánto rebaja la altura el vuelo antiguo poco denso |
| Gretler et al. 2026, preprint [4] | Suiza, 3 vuelos 2014–2020 | altura y densidad del dosel | la densidad depende mucho del sensor, la altura casi nada | medimos altura, no densidad |
| Tanase et al. 2026 [5] | España, PNOA 1 y 2 | crecimiento del P98 en todo el país | media Galicia sin hoja → «crecimiento» de 0,8 m/año | solo vuelos con hoja; nuestra serie 2012–2024 es de verano |

## Qué nos llevamos y qué queda abierto

Nos llevamos cuatro reglas:

1. Antes de restar, comprobar los vuelos en altitud allí donde no crece nada.
2. Tener en cuenta la diferencia de densidad: del vuelo antiguo poco denso hay que esperar alturas rebajadas.
3. Comparar solo vuelos con hoja.
4. Tomar un intervalo largo. Uno corto multiplica el error.

El tercer vuelo es nuestra defensa contra el primer error. Si un vuelo ha quedado más alto, el punto intermedio se saldrá de la recta entre los extremos. Riofrío y sus coautores encontraron sus desplazamientos con las carreteras. Nosotros tendremos tanto sitios inmóviles como el tercer vuelo.

Quedan abiertas tres preguntas. ¿Cuánto se han separado en altitud nuestros tres vuelos? ¿Cuánto rebaja la altura del haya la cobertura antigua de 0,5 puntos/m²? ¿Qué mide exactamente el P98 de una parcela comparado con el crecimiento de un árbol del inventario? Las respuestas las darán las comprobaciones con nuestros datos, a su debido tiempo.

En los trabajos que hemos leído, la primera y la segunda cobertura del PNOA ya se han comparado para todo el país. La tercera cobertura, un mapa por parcelas con intervalo de incertidumbre y la comprobación con tres vuelos no han aparecido en ellos. Decir «nadie lo ha hecho» no podemos: hemos leído cinco trabajos, no todos.

## Dato curioso

Tanase y sus coautores compararon el LiDAR del PNOA con el láser espacial GEDI. En las ocho comunidades donde se hizo la comparación, GEDI daba el bosque más alto que el LiDAR: de media, entre 1,9 m en Madrid y 6,7 m en Asturias [5]. En el texto del artículo pone «+5,9 m», pero esa media no sale de su propia tabla 6: la media de las ocho comunidades es de unos 3,5 m (cálculo propio). Los mapas globales de altura por satélite se separan del LiDAR del PNOA entre 2,9 y 7,8 m de media [5]. Para un crecimiento de decenas de centímetros al año, el satélite todavía es demasiado grueso, y el LiDAR aerotransportado no.

## Secretos del programador

Un artículo científico no se lee de principio a fin. Primero el resumen. Luego la tabla con los datos: dónde, cuándo, con qué densidad. Luego los resultados con números. Y siempre el apartado de limitaciones, normalmente hacia el final: ahí los propios autores escriben dónde flojea su trabajo.

En un PDF ayuda la búsqueda, Cmd+F en Mac y Ctrl+F en Windows. Busca las palabras inglesas que delatan un error: `offset`, `bias`, `leaf-off`, `density`, `excluded`. La palabra `excluded`, en el trabajo de Tanase, te lleva directamente a Galicia.

Los trabajos nuevos sobre un tema se encuentran avanzando desde el antiguo. En Google Scholar, debajo de cada artículo hay un enlace «Cited by»: son todos los que lo han citado después.

## Términos nuevos

| Término | En palabras sencillas |
|---|---|
| revisión (review) | trabajo que reúne y compara otros trabajos sobre un tema |
| preprint | artículo publicado antes de la revisión por pares; se puede leer, pero hay que apoyarse en él con cuidado |
| armonización vertical de los vuelos (vertical harmonisation) | desplazamiento de un vuelo en altitud para que los sitios inmóviles coincidan con los del vuelo de referencia |
| P98 | la altura por debajo de la cual quedan el 98 % de los puntos de la parcela |
| leaf-on / leaf-off | vuelo con hoja / sin hoja |
| PRF (pulse repetition frequency) | cuántos pulsos por segundo envía el LiDAR |

## Si algo falla

**El artículo es de pago y solo se abre la página del resumen.** Busca la versión del autor: en la web del instituto, en un repositorio institucional o como preprint. El trabajo de Riofrío y sus coautores, por ejemplo, está publicado en PDF abierto [2].

**Se ha tomado un número del resumen sin sus condiciones.** «0,33 m/año» es correcto para los bosques atlánticos, sin Galicia, con el P98, entre la primera y la segunda cobertura. Sin estas condiciones, el número induce a error.

**Se ha tomado un preprint por un resultado comprobado.** Un preprint no ha pasado la revisión por pares, y sus conclusiones todavía pueden cambiar. En la tabla lo hemos marcado así.

**No se ha cotejado un número del resumen con la tabla.** En el resumen de Tanase y sus coautores, el error de 1,6–3,7 m se atribuye a las alturas del LiDAR del PNOA. Pero en el apartado de resultados es la diferencia entre el mapa por satélite de Su y sus coautores y el LiDAR del PNOA [5]. El «+5,9 m» de GEDI del resumen tampoco cuadra con la tabla 6. Por eso los números los tomamos de las tablas y de los resultados, y cotejamos el resumen con ellos.

**Se comparan magnitudes distintas.** El crecimiento de un árbol del inventario y el crecimiento del P98 de una parcela son mediciones distintas. Antes de sorprenderte por la diferencia, comprueba si se ha medido lo mismo.

## Tus datos

Si tu zona está en España, busca tu comunidad en el trabajo de Tanase y sus coautores [5]. En la figura 1 se ven los años y los meses de los vuelos de las dos coberturas, y en el apartado de resultados, el crecimiento por biomas. Comprueba dos cosas: si tu bosque se voló con hoja en los dos vuelos y cuántos años hay entre ellos. Si uno de los vuelos es de invierno y el bosque es caducifolio, esos vuelos no se pueden restar.

Fuera de España, hazle las mismas dos preguntas a tu programa nacional: la estación de cada vuelo y el intervalo entre ellos.

## Tres preguntas para pensar

1. ¿Por qué el desplazamiento de un vuelo en altitud es más peligroso en un intervalo corto que en uno largo?

::::{dropdown} Respuesta
El crecimiento se calcula como la diferencia de alturas dividida entre el número de años. El desplazamiento del vuelo no depende del intervalo, pero se divide entre el número de años. En dos años se divide entre 2, y en doce, entre 12. Por eso, en un intervalo corto, el mismo error da un crecimiento falso seis veces mayor.
::::

2. ¿Por qué nuestro proyecto mide la altura y no la densidad del dosel?

::::{dropdown} Respuesta
Según el trabajo de Gretler y sus coautores [4], los indicadores de densidad dependen mucho del sensor y de sus ajustes, sobre todo de la frecuencia de pulsos, y la altura casi nada. Nuestras tres coberturas están voladas con sensores distintos y con densidades distintas. Es más fiable comparar la altura entre ellas. El trabajo todavía es un preprint, así que esto lo comprobaremos.
::::

3. ¿Por qué Tanase y sus coautores excluyeron Galicia de las medias?

::::{dropdown} Respuesta
Aproximadamente la mitad de Galicia se voló en la primera cobertura sin hoja. El LiDAR ve más bajo un bosque caducifolio sin hoja, así que la diferencia con el segundo vuelo, de verano, mostró un «crecimiento» de 0,8 m/año, en buena parte de hojas y no de crecimiento.
::::

## Tres ejercicios

1. En el trabajo canadiense, el vuelo de 2016 se separó del de referencia en 0,79 m. ¿Cuánto crecimiento falso al año da ese desplazamiento en un intervalo de 2 años y en uno de 12 años? Compáralo con el crecimiento del haya, 0,117 m/año.

::::{dropdown} Respuesta
0,79 / 2 = 0,395 m/año, que es 3,4 veces el crecimiento del haya. 0,79 / 12 = 0,066 m/año, que es el 56 % del crecimiento del haya. Incluso en nuestro intervalo largo, un desplazamiento así se comería más de la mitad del crecimiento. Por tanto, también nosotros necesitamos comprobar los vuelos en altitud.
::::

2. El problema del proyecto empieza con un metro y medio de margen hasta el conductor. ¿En cuántos años crecerá el bosque 1,5 m si tomamos el crecimiento del haya según el inventario, 0,117 m/año, y si tomamos el de los bosques atlánticos según el LiDAR, 0,33 m/año?

::::{dropdown} Respuesta
1,5 / 0,117 = 12,8 años. 1,5 / 0,33 = 4,5 años. La diferencia es de casi el triple, y para el calendario de la poda y tala de la calle es una diferencia enorme. Por eso es tan importante entender qué mide exactamente cada uno de estos números.
::::

3. Hemos tomado tres coberturas y no dos. ¿Qué error de esta lección ayuda a detectar el tercer vuelo y cómo?

::::{dropdown} Respuesta
El desplazamiento de un vuelo en altitud, como en el trabajo de Riofrío y sus coautores. Si el bosque crece de forma regular, el vuelo intermedio debe caer sobre la recta entre el primero y el último. Si un vuelo está desplazado, el punto intermedio se saldrá de la recta y lo veremos.
::::

## Notas y fuentes

1. Tompalski P., Coops N. C., White J. C., Goodbody T. R. H., Hennigar C. R., Wulder M. A., Socha J., Woods M. E. 2021. Estimating changes in forest attributes and enhancing growth projections: a review of existing approaches and future directions using airborne 3D point cloud data. *Current Forestry Reports*. https://doi.org/10.1007/s40725-021-00135-w — resumen e introducción, 07.12.2026.
2. Riofrío J. et al. 2022. *Canadian Journal of Forest Research* 52: 1334–1352. https://doi.org/10.1139/cjfr-2022-0055; PDF abierto: https://www.cclmportal.ca/sites/default/files/2023-08/cjfr-2022-0055.pdf — 07.12.2026.
3. Zhao K., Suarez J. C., Garcia M., Hu T., Wang C., Londo A. 2018. Utility of multitemporal lidar for forest and carbon monitoring: tree growth, biomass dynamics, and carbon flux. *Remote Sensing of Environment* 204: 883–897. https://doi.org/10.1016/j.rse.2017.09.007 — resumen, 07.12.2026.
4. Gretler et al. 2026. Preprint EGUsphere egusphere-2026-1689, discusión abierta el 31.03.2026. https://doi.org/10.5194/egusphere-2026-1689 — 07.12.2026.
5. Tanase M. A., Martini J. P., Garcia Garcia D., Zavala M. Á., Ruiz-Benito P. 2026. Forest structure and its changes from multi-temporal lidar data: a homogeneously derived database for peninsular Spain. *Annals of Forest Research* 69(1): 3–20. https://doi.org/10.15287/afr.2026.4341; página del artículo: https://afrjournal.org/index.php/afr/article/view/4341 (a 08.12.2026 el enlace DOI lleva a una dirección de la revista que no funciona) — texto completo, tablas 1 y 6, apartado Results, 08.12.2026.
