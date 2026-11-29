---
title: "1.1. ¿Quién necesita la velocidad de crecimiento del bosque y para qué?"
---

## Dónde lo dejamos

Conocemos el lugar, el Puerto de Pajares, y sabemos que construimos tres herramientas. La primera, `canopy-growth`, calcula la velocidad de crecimiento del bosque. Todavía no hay código.

## Qué queremos entender

**La pregunta.** ¿Quién va a usar la velocidad de crecimiento y qué decisión tomará con ella?

**Nuestra hipótesis.** La norma de líneas necesita la altura del árbol hoy. La velocidad hace falta para saber *cuándo* un árbol seguro se volverá peligroso.

**Cómo lo comprobaremos.** Abriremos la norma y veremos qué magnitudes exige. Después abriremos el inventario forestal y sacaremos de él una velocidad de crecimiento real.

## Datos de partida

| Magnitud | Valor | Fuente |
|---|---|---|
| Margen de altura del conductor sobre el suelo, D_add | 5,3 m | ITC-LAT 07, apdo. 5.5 |
| Margen hasta los árboles, D_add | 1,5 m | ITC-LAT 07, apdo. 5.12.1 |
| D_el para la red de 420 kV | 2,80 m | ITC-LAT 07, tabla 15 |
| D_el para la red de 245 kV | 1,70 m | ITC-LAT 07, tabla 15 |
| Crecimiento en altura del haya, Asturias | 0,117 m/año, 3285 árboles | IFN4, tabla 926, recálculo nuestro |
| Crecimiento del eucalipto, Asturias | 0,44 m/año, 772 árboles | IFN4, tabla 926, recálculo nuestro |

### Paso 1. Qué dice la norma

Las reglas de las líneas aéreas en España están en la instrucción ITC-LAT 07. Contiene tres cosas que nos hacen falta.

**La primera, la distancia D_el.** Es la menor separación en el aire con la que no salta una descarga entre un conductor en tensión y un objeto puesto a tierra. Un árbol es un objeto puesto a tierra. **El árbol no necesita tocar el conductor: basta con que se acerque a menos de D_el.** Para la red de 420 kV, la tabla 15 da 2,80 m; para la de 245 kV, 1,70 m.

**La segunda, la altura del conductor sobre el suelo.** Con la flecha máxima, no es menor que 5,3 + D_el ni menor que 6 m.

**La tercera, los árboles, apartado 5.12.1.** En él hay dos requisitos distintos:

1. *La zona de protección.* La franja bajo los conductores extremos se amplía hacia cada lado 1,5 + D_el, y como mínimo 2 m.
2. *Los árboles peligrosos.* Hay que talar todo árbol que, al inclinarse o caer, pueda alcanzar los conductores en su posición normal. La posición de los conductores para esta regla la fija la hipótesis de temperatura (apdo. 3.2.3, b).

El segundo requisito afecta también a los árboles **fuera de la franja**: un árbol alto en la ladera por encima de la línea alcanza el conductor desde lejos.

La norma no fija cada cuánto hay que revisar los árboles. Así que el titular de la línea decide por sí mismo cuándo volver a la zona. Para esa decisión es para lo que hace falta la velocidad.

### Paso 2. El esquema y la condición

```{figure} ../../images/ch01-01-tree-and-conductor.svg
:alt: Un árbol de altura H a una distancia horizontal d de un conductor situado a una altura h. L es la distancia de la base del árbol al conductor. Terreno llano.
:width: 90%

Un árbol de altura *H* a una distancia horizontal *d* de un conductor situado a una altura *h*. *L* es la distancia de la base del árbol al conductor. Terreno llano.
```

El árbol cae como una aguja que gira alrededor de su base. La distancia de la base del árbol al conductor es:

**L = √(d² + h²)**

El árbol es peligroso si **H ≥ L − D_el**.

Mientras el árbol es más bajo, tiene un margen **m = L − D_el − H**. El árbol crece a una velocidad *v*, y el margen se acabará al cabo de

**t = m / v**

La norma pregunta por *H* hoy. La fórmula *t = m / v* responde a la pregunta del titular de la línea: dentro de cuántos años hay que volver.

### Paso 3. El cálculo con números de los documentos

No tenemos un árbol inventado, así que calculamos lo que se puede calcular con honestidad.

**La altura del conductor de una línea de 400 kV** (la tensión más elevada de la red es 420 kV): 5,3 + 2,80 = **8,1 m**. Es más que 6 m, así que la condición se cumple.

**La ampliación de la zona de protección para esa misma línea:** 1,5 + 2,80 = **4,3 m** hacia cada lado.

**La velocidad de crecimiento.** La tabla 926 del IFN4 para Asturias da el crecimiento medio anual en altura de árboles medidos dos veces: en 1998 y en 2009–2010. Cada fila de la tabla es un grupo de árboles: formación arbolada, especie, clase diamétrica, altitud y orientación. Para el haya hay 341 grupos y 3285 árboles. La media ponderada por el número de árboles es:

*v* (haya) = **0,117 m/año**

**Cuántos años tarda un árbol en recorrer la distancia D_el = 2,80 m:**

- haya: 2,80 / 0,117 = **24 años**;
- eucalipto: 2,80 / 0,44 = **6 años**.

### Paso 4. La comprobación por un segundo camino

Calculamos la media del haya de otra manera: primero por intervalos de altitud y después juntando los intervalos.

| Altitud, m | Árboles | Crecimiento, m/año |
|---|---|---|
| 0–200 | 1 | −0,27 |
| 201–400 | 34 | 0,19 |
| 401–600 | 115 | 0,10 |
| 601–800 | 319 | 0,18 |
| 801–1000 | 647 | 0,11 |
| 1001–1200 | 979 | 0,14 |
| 1201–1400 | 777 | 0,10 |
| 1401–1600 | 413 | 0,05 |

Suma de árboles: 3285; no se ha perdido ninguna fila. Media ponderada por intervalos: 0,117 m/año. Coincide.

## Qué ha salido

La hipótesis se ha confirmado a medias.

- La norma necesita, efectivamente, la altura del árbol y la posición del conductor. En la norma no hay velocidad.
- Pero la norma no dice cada cuánto revisar. **La velocidad de crecimiento convierte una revisión puntual en un plan: dónde se volverá peligroso un árbol antes.**

Y una observación que no esperábamos. **La media de 0,117 m/año esconde una gran diferencia.** A la altitud del puerto (1201–1400 m), el haya crece 0,10 m/año, y más arriba, 0,05. Un único número para toda la provincia no sirve para nuestra zona. La herramienta tiene que medir el crecimiento en el sitio.

### El pliego de condiciones de `canopy-growth` en una página

**Entrada:** las nubes de puntos LiDAR del PNOA de una zona, de dos o tres coberturas; el marco de la zona.

**Salida:** un mapa de la velocidad de crecimiento del dosel en m/año; para cada celda, un intervalo de incertidumbre; donde el crecimiento es menor que el ruido, un límite superior «menos de X m/año»; un informe de las comprobaciones.

**Quién lo necesita:**

| Usuario | Su pregunta |
|---|---|
| titular de la línea | dónde se acabará antes el margen hasta el conductor |
| servicio forestal | cómo crece el bosque por especies y altitudes sin nuevos trabajos de campo |
| investigador | si se puede confiar en las coberturas antiguas del PNOA para medir el crecimiento |

**Qué damos:** la velocidad con su intervalo; un mismo método para cualquier zona de España; código abierto y todas las comprobaciones.

**Qué no prometemos:** la altura de cada árbol por separado; la posición del conductor (es la parte 3 del proyecto); una predicción de la caída del árbol; un resultado allí donde las coberturas no permiten distinguir el crecimiento del error.

## Si algo falla

- **La tabla 926 no se abre.** El archivo está en el formato antiguo `.xls`. En Python lo lee el paquete `xlrd`; en LibreOffice se abre directamente.
- **La media ha salido distinta.** La media simple de las 341 filas da un número erróneo: en un grupo hay 1 árbol, y en otro, 60. Hace falta ponderar por el número de árboles (la columna NÚM PIES).
- **En la tabla hay crecimientos negativos.** No es un error del archivo. La altura en el campo se mide con un error de metros, y el crecimiento en 11 años es de un metro, más o menos. Por grupos, los valores van de −0,64 a +0,77 m/año. Solo podemos fiarnos de la media de cientos de árboles.

## Tus datos

- Hay tablas del IFN4 para cada provincia: en el nombre del archivo, las dos primeras cifras son el código de la provincia (33, Asturias).
- Buscamos en la tabla 926 la especie principal de nuestra zona y nuestro intervalo de altitud.
- La tensión de nuestra línea → D_el según la tabla 15.

## Resumen

Conceptos nuevos: D_el; zona de protección; árbol peligroso; margen *m*; tiempo *t = m / v*; media ponderada.

Código nuevo: todavía ninguno. Tenemos la primera página del proyecto: el pliego de condiciones.

## Preguntas para un ingeniero

**1. Un árbol está fuera de la zona de protección. ¿Puede ser peligroso según la norma?**
Sí. La regla de los árboles peligrosos mira la altura del árbol y la distancia al conductor, no el límite de la franja.

**2. ¿Por qué en la condición aparece L − D_el y no L?**
La descarga salta a través del aire. El árbol ya es peligroso a una distancia D_el del conductor.

**3. ¿Por qué no podemos tomar 0,117 m/año para el Puerto de Pajares?**
Es la media de toda la provincia. A la altitud del puerto, según la misma tabla, el crecimiento es de 0,10 m/año, y más arriba, de 0,05.

## Ejercicios

1. Escribimos de memoria, con nuestras propias palabras, los dos requisitos del apartado 5.12.1.
2. Dibujamos el esquema «árbol y conductor» y rotulamos *h*, *d*, *H* y *L*.
3. Una línea de 220 kV (red de 245 kV). Calculamos la altura mínima del conductor sobre el suelo y la ampliación de la zona de protección.

*Respuesta al 3: 5,3 + 1,70 = 7,0 m; 1,5 + 1,70 = 3,2 m.*

## La pregunta que queda abierta

El haya del puerto crece en 12 años unos 1,2–1,4 m. El error de una cobertura LiDAR antigua puede ser del mismo tamaño. ¿Se puede distinguir siquiera un crecimiento así de un error?

## Notas y fuentes

1. Real Decreto 223/2008, ITC-LAT 07, apdos. 5.2, 5.5, 5.12.1, tabla 15. BOE-A-2008-5269. https://www.boe.es/buscar/pdf/2008/BOE-A-2008-5269-consolidado.pdf
2. MITECO. Cuarto Inventario Forestal Nacional, Principado de Asturias, tabla 926 «Media del incremento anual de altura por formación arbolada, especie, clase diamétrica, altitud y exposición».
