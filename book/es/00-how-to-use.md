---
title: "Cómo trabajar con este libro"
---

## Qué clase de libro es

Esto no es un manual escrito por alguien que ya lo sabía todo. Es un diario: hacemos un proyecto real y anotamos cada paso en el orden en que lo dimos. Qué es el proyecto y para qué sirve se cuenta en el prólogo. Aquí hablamos de cómo usar el libro.

Su estructura es sencilla. Hay una pregunta: si con las tres coberturas de PNOA se puede medir cuánto ha crecido el bosque junto a Puerto de Pajares y distinguir ese crecimiento del error del vuelo. Para responderla hace falta una herramienta, y la construimos desde cero, paso a paso. Cada lección le añade una sola cosa. Por eso la teoría no va en un bloque aparte al principio: aparece en el momento en que sin ella no se puede dar el paso siguiente.

## Qué sabrás hacer al final

Entender cómo un avión con un láser obtiene un punto y hasta dónde se puede confiar en ese punto. Leer una nube de puntos: qué hay en el archivo, en qué sistema de altitudes está, quién asignó las clases y cómo. Trabajar con PDAL, la principal herramienta abierta para nubes de puntos, desde la línea de comandos y desde Python. Construir el modelo del terreno y la altura del dosel. Comparar vuelos de distintos años y de distintos sensores: alinearlos, encontrar dónde no coinciden y calcular qué cambio es real y cuál es ruido. Y llevar el cálculo a una forma que otra persona pueda usar: un paquete con tests, un repositorio abierto, un complemento para QGIS.

Detrás de esta lista hay una sola habilidad, y por ella empezó todo: no fiarse de un número hasta entender de dónde ha salido y cuánto puede equivocarse.

## Qué no hay en el libro

Enseñamos desde cero lo nuestro —LiDAR, nubes de puntos y PDAL— y todo aquello sobre lo que se apoya nuestro resultado. La estadística que necesita el proyecto (mediana y NMAD, percentiles, mínimos cuadrados, bootstrap), la pendiente y la exposición de una ladera y la estructura de un complemento para QGIS también las explicamos aquí desde cero, en la lección en la que las necesitemos por primera vez. Otros libros de la serie las tratan con más profundidad: *Spatial Statistics from Scratch* y *PyQGIS from Scratch*; el segundo enseña además el propio lenguaje Python. Aun así, descifraremos con palabras cada línea de código en el mismo sitio: qué hace y por qué está escrita así.

Tampoco hay aquí un repaso de todo lo que puede hacer el LiDAR. Árboles individuales, edificios, vuelos con dron, escáneres terrestres: todo eso existe, pero nuestro proyecto no lo necesita y no vamos por ahí. A cambio, lo que sí necesita está explicado hasta el final.

## Qué hace falta

Un ordenador con macOS, Windows o Linux. Nosotros trabajamos en macOS; donde en los otros sistemas algo se hace de otra manera, lo decimos en el mismo sitio. Los comandos para Windows y Linux están tomados de la documentación de los programas, y marcamos con honestidad los que no hemos ejecutado nosotros mismos.

Todos los programas son gratuitos y abiertos:

- **QGIS**: para ver las nubes y los mapas. Tenemos la versión 4.4.
- **PDAL** con **Python**: todo el procesado. Tenemos PDAL 2.10 y Python 3.12.
- **VS Code**: un editor cómodo para escribir y ejecutar código.
- **Git**: para descargar el repositorio de la herramienta y guardar nuestro trabajo.

No hace falta instalarlos ahora. Las primeras lecciones van sin código: aclaramos qué construimos y reunimos los datos. Antes del primer programa habrá una lección aparte donde se monta el puesto de trabajo completo, paso a paso, y donde se muestra también cómo preparar, ejecutar y guardar el archivo de cada lección.

Los datos son abiertos, del Instituto Geográfico Nacional y de otros organismos públicos; de dónde se saca cada cosa se cuenta en las lecciones sobre los datos. Hará falta un espacio en disco del orden de veinte gigabytes; es una estimación, la cifra exacta la sabremos cuando lo hayamos descargado todo.

De habilidades hace falta una: manejar con soltura un mapa en QGIS con el ratón, es decir, abrir una capa, cambiar el estilo, medir una distancia. No es obligatorio saber programar de antemano. Pero si nunca has abierto un terminal, con el libro *PyQGIS from Scratch* te resultará más fácil.

## Cómo es una lección

Cada lección responde a una pregunta, y esa pregunta está en el título. Dentro, el orden es siempre el mismo, para no gastar fuerzas en buscar:

- **Dónde lo dejamos**: qué está ya hecho y qué hay en el disco.
- **Qué queremos saber**: para qué necesita el proyecto este paso.
- El desarrollo, ladrillo a ladrillo. Antes de cada cálculo van escritos los datos: qué tomamos, de dónde y en qué unidades.
- **Dato curioso**: algo llamativo sobre el tema.
- **Secretos del programador**: trucos que ahorran tiempo.
- **Términos nuevos**: lo que ha aparecido en esta lección.
- **Si algo falla**: qué puede salir mal y qué aspecto tiene.
- **Tus datos**: dónde poner tu propia zona y qué debe salir.
- **Tres preguntas para pensar** sobre lo esencial de la lección y **tres ejercicios**: uno del tema nuevo y dos de repaso. Las respuestas están escondidas detrás de un botón.
- **Notas y fuentes**: todo lo que hemos usado, con enlaces.

Las lecciones no dan nada por supuesto unas de otras. Todo lo que hace falta de lo ya visto se repite en el mismo sitio: el comando y su explicación. Está hecho a propósito. Un comando no se aprende a la primera, sino a la décima.

## Cómo estudiar para que se quede en la cabeza

Teclea el código a mano, no lo copies. Es más lento, y justo por eso funciona: mientras escribes, ves de qué está hecha la línea.

No abras la respuesta hasta haberlo intentado. Un ejercicio resuelto con un error enseña más que una solución correcta leída.

Compara tu resultado con el nuestro. En la lección siempre se dice qué debe salir. Si te ha salido otra cosa, no es motivo para desanimarse, sino el minuto más útil de la lección: significa que hay algo que entender.

Y pon tus propios datos. El libro está escrito sobre un solo puerto, pero cada paso se puede repetir en cualquier zona de España donde haya vuelos de PNOA.

## Qué se puede usar y dónde avisar de los errores

El libro es abierto y vive en el repositorio [field-to-code-lidar](https://github.com/ElviraGD-lab/field-to-code-lidar). El texto y las figuras se pueden usar con licencia CC BY 4.0, y el código con Apache-2.0: tómalo, cámbialo, solo indica la fuente. Los archivos terminados de cada lección irán apareciendo en la carpeta `code/` a medida que se escriban las lecciones; ahora está vacía. La herramienta está en un repositorio aparte, [canopy-growth](https://github.com/ElviraGD-lab/canopy-growth).

Si encuentras un error, en el texto, en un número o en un código que no arranca, escríbenos. Para el libro, en [los Issues de su repositorio](https://github.com/ElviraGD-lab/field-to-code-lidar/issues/new): la página, qué está mal y, si lo sabes, cómo debería ser. Para un código que no funciona, añade el comando, el texto completo del error, tu sistema y las versiones de PDAL y Python. Los errores de la propia herramienta van a los Issues de `canopy-growth`.

Los datos de PNOA que usamos pertenecen al Instituto Geográfico Nacional, y su mención es obligatoria. El CNIG da la fórmula exacta en la página de cada cobertura: para las nubes, `LiDAR-PNOA-cob<cobertura> <año> CC-BY 4.0 scne.es` —por ejemplo, `LiDAR-PNOA-cob3 2022-2025 CC-BY 4.0 scne.es`— y para lo que construimos con ellas, las mismas palabras precedidas de `Obra derivada de`.

## Notas y fuentes

1. Repositorio del libro: https://github.com/ElviraGD-lab/field-to-code-lidar — archivos `README.md`, `CONTRIBUTING.md`, `LICENSE`, `LICENSE-docs`; consultado el 01.12.2026.
2. Repositorio de la herramienta: https://github.com/ElviraGD-lab/canopy-growth — `environment.yml` (Python 3.12, `libpdal-core` 2.10); consultado el 01.12.2026.
3. Versiones en nuestro ordenador: PDAL 2.10.2, Python 3.12.16 — ejecutados el 01.12.2026; QGIS 4.4 — instalado el 01.12.2026.
4. Centro de Descargas, CNIG: https://centrodedescargas.cnig.es — consultado el 01.12.2026.
