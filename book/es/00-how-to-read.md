---
title: "Cómo leer este libro"
---

## Qué libro es este

**Es el diario de un proyecto de ingeniería.** Construimos una herramienta abierta, `canopy-growth`, que calcula a qué velocidad crece el bosque a partir de las coberturas LiDAR nacionales y gratuitas de España. Empezamos con una carpeta vacía y llegamos hasta una herramienta que funciona y un resultado.

El LiDAR lo aprendemos desde cero, sobre la marcha. Cada cosa nueva aparece cuando el proyecto la necesita, y no antes.

**Cada lección es un paso del proyecto, no un tema de manual.**

## Para quién es

Para el ingeniero, el técnico o el estudiante que conoce el trabajo de campo: el levantamiento, las coordenadas, los mapas, QGIS. Para empezar no hace falta saber de LiDAR ni saber programar.

Todo el camino se puede repetir en una zona propia. Donde hay que poner datos propios, aparece la nota «Tus datos», que dice qué hay que cambiar exactamente.

## Qué aprendemos aquí y qué tomamos hecho

Aquí aprendemos desde cero:

- cómo mide el LiDAR y qué precisión tiene un punto;
- qué hay dentro de un archivo de nube de puntos;
- cómo procesar las nubes con el programa PDAL;
- cómo construir el modelo digital del terreno (MDT) y la altura del dosel;
- cómo comparar dos coberturas y distinguir el crecimiento del error;
- cómo convertir el código en una herramienta: paquete, pruebas y complemento.

Algunas herramientas solo las aplicamos. Las enseñan otros libros de la serie *From Field to Code*: Python y los complementos de QGIS, *PyQGIS from Scratch*; la estadística, *Spatial Statistics from Scratch*; las imágenes de satélite, *Remote Sensing from Scratch*. Donde hace falta una de estas herramientas, nombramos el libro y el capítulo y damos una explicación breve, suficiente para nuestro paso.

## Cómo es una lección

Todas las lecciones tienen la misma estructura:

1. **Dónde lo dejamos**: en pocas líneas, para no tener que volver atrás.
2. **Qué queremos entender**: la pregunta, nuestra hipótesis y cómo la comprobaremos. Se escribe antes del cálculo.
3. **Datos de partida**: una tabla con todos los números y sus fuentes; después, los pasos: esquema, fórmula, cálculo, código y comprobación por un segundo camino.
4. **Qué ha salido**: el resultado junto a la hipótesis. Si no coinciden, eso también es un resultado.
5. **Si algo falla**: los errores que tuvimos y cómo encontramos la causa.
6. **Tus datos**: qué cambiar para una zona propia.
7. **Resumen**: los conceptos nuevos y el código nuevo.
8. **Preguntas para un ingeniero**: dos o tres preguntas de comprensión, con la respuesta debajo de cada una.
9. **Ejercicios**: tres ejercicios cortos de memoria.
10. **La pregunta que queda abierta.**
11. **Notas y fuentes.**

## De dónde salen los números

**Cada número del libro tiene una fuente.** El orden es este:

1. nuestros datos, los que hemos descargado y calculado nosotros mismos;
2. documentos oficiales: especificaciones técnicas del vuelo, metadatos del vuelo, certificados de los aparatos, normas;
3. artículos científicos;
4. la prensa, solo para contar un suceso, nunca para un cálculo.

En el libro no hay ejemplos inventados. Si todavía no tenemos el número que hace falta, lo decimos tal cual.

## Cómo nos comprobamos

Un número puede parecer verosímil y ser falso. Por eso tenemos tres reglas:

- **El umbral se escribe antes del cálculo.** Primero decidimos qué resultado damos por bueno, y solo después calculamos.
- **Cada cálculo se comprueba por un segundo camino**, como una medición de control en el campo.
- **Un resultado negativo se publica igual que uno positivo.** Si una cobertura antigua no permite medir el crecimiento, lo decimos con un número.

## Qué hace falta para trabajar

Un ordenador con Windows, macOS o Linux y espacio libre en el disco para los datos. Todos los programas son gratuitos y abiertos. Los instalamos cuando hacen falta por primera vez, y mostramos cada paso.

El código de las lecciones está en el repositorio del libro, en la carpeta `code/`. El código de la herramienta, en el repositorio `canopy-growth`.

## Si encontramos un error

El libro y la herramienta son abiertos. Un error en el texto o en el código se puede comunicar en la página del repositorio del libro, en la sección Issues: qué lección, qué está mal y cómo debería ser.

El texto del libro se distribuye con la licencia CC BY 4.0, y el código, con la licencia Apache-2.0. Datos LiDAR: PNOA cedido por © Instituto Geográfico Nacional.

**La primera pregunta del proyecto: quién necesita la velocidad de crecimiento del bosque y para qué.**
