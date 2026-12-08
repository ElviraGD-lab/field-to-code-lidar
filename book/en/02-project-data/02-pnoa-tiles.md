---
title: "How are PNOA tiles organised, and how do we download all the tiles for the project?"
site:
  hide_footer_links: true
---

## Where we left off

We have the project data table. Its first row is the PNOA point clouds of three coverages, Asturias and Castilla y León, over our 8 by 8 km square at Puerto de Pajares. The square is defined in the ETRS89 / UTM zone 30N system (EPSG:25830): X from 270,000 to 278,000 m, Y from 4,759,000 to 4,767,000 m. Over it lie six surveys, two in each coverage. They are not on the disk yet.

## What we want to know

How PNOA cuts the country into files and what the name of each file means. Which files cover our square. How to download them all with one request rather than one by one, and how to make sure everything has arrived. By the end of the lesson all the point clouds of the project will be on the disk.

## Why the country comes in tiles

The point cloud of the whole of Spain is hundreds of thousands of files. The Centro de Descargas page of the first coverage lists 327,609 of them, of the second 322,264, of the third 621,035 [1], [2], [3]. This cannot be downloaded or opened as a single file. So the country is cut into squares, and each square is a separate file. We will call it a **tile**.

In the first coverage a tile is 2 by 2 km [1]. In the second it is usually also 2 by 2 km, but in lots with higher density there are 1 by 1 km tiles [2]. In the third coverage there are ten times as many points, and the tile was reduced to 1 by 1 km [3].

A surveyor knows this from the sheet layout of topographic maps: the sheet reference tells at once where the sheet lies, and the neighbouring sheets can be found without a map.

## Reading a tile name

We take a first-coverage tile from our area:

```
PNOA_2012_LOTE_AST_270-4760_ORT-CLA-CIR.laz
```

How to read it is explained by the file `LEEME.txt`, which CNIG publishes together with the data [4]:

| Part of the name | What it means |
|---|---|
| `2012` | year of the lot (not the flight date) |
| `LOTE` | lot |
| `AST` | area: Asturias |
| `270-4760` | upper left corner of the tile in kilometres: X = 270,000, Y = 4,760,000 |
| `ORT` | orthometric heights, that is, above sea level |
| `CLA` | the points are classified automatically |
| `CIR` | colour version: infrared colour from another flight over the same place |

The main thing here is the corner. The number in the name is not the centre of the tile but its **upper left** corner. Tile `270-4760` of the first coverage lies from X = 270,000 to 272,000 and from Y = 4,758,000 to 4,760,000: two kilometres to the right and two kilometres down from the corner.

```{figure} ../../images/ch02-02-tile-name-corner.svg
:alt: A tile is named after its upper-left corner: X is rounded down, Y is rounded up

A tile is named after its upper-left corner: X is rounded down, Y is rounded up
```

The year in the name is the year of the lot, not the day of the flight. We looked up in the strip tables when the aircraft flew over our place, and for this tile it is July 2012.

A third-coverage tile is named a little differently:

```
PNOA_2024_AST_270-4760_H30_NPC01.LAZ
```

The corner reads the same way: X = 270,000, Y = 4,760,000, only the tile is now 1 by 1 km. `H30` is UTM zone 30. `NPC01` is the classification level. According to the page of the third coverage, this is the first, automatic classification: ground, vegetation, buildings and strip overlap [3].

## How to find a tile from a coordinate

Since the name holds the upper left corner, the tile for any point is found by simple rounding. In X we round down to the tile size, in Y up:

```
x_km = floor(x / size) * size / 1000
y_km = ceil(y / size) * size / 1000
```

- `x`, `y` – coordinates of the point in metres, EPSG:25830;
- `size` – tile size in metres: 2,000 or 1,000;
- `floor` – rounding down, `ceil` – rounding up.

We check this on the lower left corner of our square, X = 270,000, Y = 4,759,000, for a 2 by 2 km tile:

```
x_km = floor(270000 / 2000) * 2000 / 1000 = 135 * 2 = 270
y_km = ceil(4759000 / 2000) * 2000 / 1000 = 2380 * 2 = 4760
```

Tile `270-4760`. It covers the square from 4,758,000 to 4,760,000 in Y, that is, it reaches a kilometre below our square, and that is fine: tiles are cut on their own grid, not on our frame.

## Which tiles cover our square

In X our square runs from 270 to 278 km, in Y from 4,759 to 4,767 km.

**2 by 2 km tiles** (first and second coverages). In X the corners are 270, 272, 274, 276 – four columns. In Y the corners are 4,760, 4,762, 4,764, 4,766, 4,768 – five rows: the bottom row takes in a kilometre below the square, the top row a kilometre above it. That gives 4 × 5 = 20 cells.

```{figure} ../../images/ch02-02-tile-grid-frame.svg
:alt: The grid of 2 × 2 km tiles over our square: 4 columns by 5 rows, 20 cells

The grid of 2 × 2 km tiles over our square: 4 columns by 5 rows, 20 cells
```

**1 by 1 km tiles** (third coverage). In X the corners are 270…277, in Y 4,760…4,767: 8 × 8 = 64 cells.

But we have two surveys in each coverage, and the Asturias and Castilla y León lots overlap at the border. So one cell may come twice, as a tile from each side. And some cell may not have been flown by one side at all. Here is how many tiles each survey has over our square:

| Survey | Tile size | Cells in the grid | Tiles over the square |
|---|---|---|---|
| Asturias 2012 | 2 × 2 km | 20 | 18 |
| León 2010 | 2 × 2 km | 20 | 20 |
| Asturias 2020–21 | 2 × 2 km | 20 | 14 |
| León 2021 | 2 × 2 km | 20 | 20 |
| Asturias 2024 | 1 × 1 km | 64 | 58 |
| León 2025 | 1 × 1 km | 64 | 56 |
| **Total** | | | **186** |

The Asturian lots have fewer tiles because the southern edge of our square is already beyond the pass, in León, and the Asturian aircraft did not fly there.

## Colour: one tile in two versions

In the first and second coverages each tile is published twice, with different colours for the points. The file `LEEME.txt` names the versions like this [4]:

- `COL` – colour from the PNOA orthophoto;
- `RGB` – ordinary colour from images taken at the time of the LiDAR survey;
- `CIR` – infrared colour from another flight over the same place;
- `IRC` – infrared colour taken at the time of the LiDAR survey.

Colour is not needed to calculate growth: we measure heights. So we need one version, the same for all coverages. We take the infrared one: `CIR` in the first coverage and `IRC` in the second. Living foliage strongly reflects near-infrared light, so in this colouring the forest on the screen stands out at once from roads and rock. This will be useful when we look at the clouds by eye. In the third coverage there is only one version, so there is nothing to choose.

## Downloading everything in one request

Looking for 186 tiles one by one takes a long time, and it is easy to make a mistake. In the Centro de Descargas you can upload a file with the boundary of your area, and the centre will find by itself all the tiles that it touches.

**Step 1. Map search.** On the coverage page we press «Buscar en mapa». On the left, under «Ámbito geográfico», there is an icon for uploading a file. It opens the section «Carga un fichero» with the button «Examinar». The centre accepts a Shapefile in a ZIP, KML, GPX or GeoJSON, in WGS84 (EPSG:4326). We choose the frame file `pajares_frame.geojson`, pick the coverage in the «Producto» list and press «Ver en mapa».

```{figure} ../../images/ch02-02-cnig-upload-frame.png
:alt: Map search with the frame file uploaded and the first coverage selected

Map search with the frame file uploaded and the first coverage selected
```

**Step 2. The list of tiles.** The centre shows all the tiles of this coverage that touch the frame. For the first coverage there are 80 of them: both sides of the pass and both colour versions. We press «Añadir todos», and they all go into the basket. We repeat steps 1–2 for the second and third coverages.

```{figure} ../../images/ch02-02-cnig-frame-query.png
:alt: The answer to the request with the frame – «LiDAR - 1ª Cobertura (2008-2015): 80 ficheros»

The answer to the request with the frame – «LiDAR - 1ª Cobertura (2008-2015): 80 ficheros»
```

**Step 3. The basket.** The basket holds 262 files: 80 of the first coverage, 68 of the second and 114 of the third. Without registration the centre gives out no more than 20 files [5], so for a download like this registration on the website is needed.

```{figure} ../../images/ch02-02-cnig-basket.png
:alt: The basket with files of all three coverages

The basket with files of all three coverages
```

**Step 4. Bulk download.** In the basket we press «Iniciar descarga», and on the last screen «Descargar todos los ficheros (utiliza Java)». The browser saves a small file with the extension `.jnlp`. It is opened by the program Open Web Start, which is installed from openwebstart.com [5]. In the program we choose a folder and press «Comenzar descarga». Each file has its own progress bar, and failed ones can be retried [5]. Our 186 tiles weigh about 14.2 GB, so the download takes several hours.

**Step 5. We keep what we need.** Of the 262 files, 76 are extra:

- 40 first-coverage tiles in the `COL` version;
- 34 second-coverage tiles in the `RGB` version;
- 2 tiles of the 2010 León lot recorded in UTM zone 29 (`758-4768` and `758-4770`). These are the same places we already have in zone 30, only in another coordinate system.

That leaves 186 tiles, exactly as many as in the table above. We sort them into coverage folders: `pnoa_cov1`, `pnoa_cov2`, `pnoa_cov3`.

## A frame file for your own area

The frame file is an ordinary text file in GeoJSON format. Here is ours in full:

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

For your own area, only the numbers in `coordinates` change and, if you like, the name in `name`. Three rules:

1. **Longitude first, then latitude.** This is what the GeoJSON standard requires [6]. On a Google map the coordinates are shown the other way round, latitude first [7]. If they are not swapped, the frame will end up in the Indian Ocean.
2. **Corners in order around the outline, with the first repeated at the end.** We have five pairs of numbers for four corners: the polygon has to close.
3. **Shrink the frame slightly inwards.** The edges of our square lie exactly on tile boundaries. If the frame touches a boundary, the centre will also add the neighbouring tile beyond it. That is why the corners are taken 10 m inside the square, for example not X = 270,000, Y = 4,759,000, but 270,010 and 4,759,010.

The file is created in any plain text editor: on macOS this is TextEdit in «Format → Make Plain Text» mode, on Windows Notepad. Save it with the extension `.geojson`. The finished file for our frame is in the `code/ch02` folder of the book's repository. The same file can be used to search the centre for other products too, not only LiDAR.

## Did you know

The year in a tile name and the flight date sometimes differ a great deal. The second-coverage lot of Asturias was flown from November 2020 to July 2021, yet the tile names say 2020. If we calculated growth from the years in the names, an error of half a year could easily eat up a noticeable part of the growth over a short interval. That is why we always take the dates from the strip tables, not from the name.

## Programmer's secrets

- **The tile name is an address.** From it, without a map, you can tell where the tile is and what its neighbours are. Keep the file names as the centre gave them, and do not rename them.
- **Count before and after.** Before the download, know how many files should arrive (186); after the download, count the files in each folder. If they match, you can carry on.
- **Remove the extras by a rule.** Remove colour versions and duplicates from another zone using a list that can be checked, not by eye.

## New terms

| Term | What it is |
|---|---|
| tile | one point cloud file: a 2 × 2 km or 1 × 1 km square |
| tile name | the file name, which records the year of the lot, the area, the upper left corner in km and the kind of data |
| upper left corner | the point after which a tile is named: X is its left edge, Y its upper edge |
| colour version | one and the same tile with the points coloured differently: `COL`, `RGB`, `CIR`, `IRC` |
| NPC01 | classification level of the third coverage: the first, automatic one |
| `LEEME.txt` | the CNIG file that explains the names and classes |
| frame file | a file with the boundary of an area, by which the download centre searches for tiles |
| GeoJSON | a text format for geographic shapes; its coordinates are longitude, latitude |
| bulk download | downloading all the files in the basket with one program |

## If something goes wrong

- **The corner is taken for the centre.** Then the tile 'slides' by a kilometre, and half of the tiles needed are not found. The number in the name is the upper left corner.
- **Y is rounded down.** In Y we round up, because the corner is the upper one.
- **Longitude and latitude are swapped in the frame file.** The centre looks for tiles in the ocean and finds nothing.
- **The frame lies exactly on tile boundaries.** Neighbouring tiles beyond the edge of the area get into the list. We shrink the frame 10 m inwards.
- **Both colour versions are kept.** Each cell is then counted twice, and twice the disk space is used.
- **Tiles of another UTM zone go unnoticed.** In the 2010 León lot, two tiles of our place are recorded in zone 29. In our coordinate system they will not fall into place.

## Your data

- **Your own tile.** Take the coordinate of your place in the UTM zone where it lies, and find its tile in each coverage with the formula.
- **Your own frame file.** Make a frame file for your area, upload it to the map search and compare the number of tiles with what you expected from the grid.
- **Your own count.** After the download, count the files in each folder and check them against the centre's answer, minus the extra colour versions.

## Three questions to think about

1. Why is the tile found by rounding down in X but up in Y?

::::{dropdown} Answer
The tile is named after its upper left corner. The left edge of the tile is the smallest X inside it, so in X we round down. The upper edge is the largest Y, so in Y we round up.
::::

2. The 2 × 2 km grid gives 20 cells over our square. Why does Asturias 2020–21 have only 14 tiles, and León 2021 has 20?

::::{dropdown} Answer
The lots are divided by community. The southern part of our square lies beyond the pass, in León, and the Asturian lot does not reach there. The León lot covers every cell of the square.
::::

3. Why shrink the frame 10 m inwards?

::::{dropdown} Answer
The edges of our square coincide with tile boundaries. A frame that touches a boundary will also catch the neighbouring tile beyond it. A shrunken frame touches only the tiles that really lie over the square.
::::

## Three exercises

1. A line tower stands at X = 275,430, Y = 4,763,180 (EPSG:25830). What are its tiles called in the first and in the third coverage (the corner only)?

::::{dropdown} Answer

```
2 km: x_km = floor(275430 / 2000) * 2 = 137 * 2 = 274
      y_km = ceil(4763180 / 2000) * 2 = 2382 * 2 = 4764
1 km: x_km = floor(275430 / 1000) = 275
      y_km = ceil(4763180 / 1000) = 4764
```

In the first coverage `274-4764`, in the third `275-4764`.
::::

2. Which step of the solution plan is built on the flight dates, and why is the year from the tile name no good for it?

::::{dropdown} Answer
Step 1, the strip passport: date, season and instrument of each strip. The year in the name is the year of the lot, and a lot is flown over months. A second-coverage tile of Asturias is named `2020`, yet the lot was flown from November 2020 to July 2021. The season cannot be told from the name, and whether the beech was in leaf depends on the season.
::::

3. In the third coverage the density is 5 points/m². How many points on average are there in one 1 × 1 km tile?

::::{dropdown} Answer

```
area = 1000 * 1000 = 1 000 000 m2
points = 5 * 1 000 000 = 5 000 000
```

About five million points per tile, and one survey has more than fifty tiles over the square.
::::

## Notes and sources

1. CNIG. LiDAR – 1ª Cobertura (2008–2015): «Superficies de 2x2 km de extensión», 327,609 files; licence and attribution wording `LiDAR-PNOA-cob1`. https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura – 7 December 2026.
2. CNIG. LiDAR – 2ª Cobertura (2015–2021): 2 × 2 km tiles, 1 × 1 km in some lots; 322,264 files. https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura – 7 December 2026.
3. CNIG. LiDAR – 3ª Cobertura (2022–2025): «Superficies de 1x1 km», 621,035 files; classification levels NPC01–NPC03. https://centrodedescargas.cnig.es/CentroDescargas/lidar-tercera-cobertura – 7 December 2026.
4. CNIG. Información auxiliar LiDAR, 1ª and 2ª cobertura, file `LEEME.txt`, section «Nomenclatura de ficheros». Coverage page → «Contenido auxiliar» → «Documentación auxiliar». Read 7 December 2026.
5. CNIG. Manual de descarga automática. https://centrodedescargas.cnig.es/CentroDescargas/txtInfoDesc/ManualDescargaAutomatica_ES.pdf – 7 December 2026.
6. IETF. RFC 7946, The GeoJSON Format, 2016, sections 3.1.1 and 4. https://www.rfc-editor.org/rfc/rfc7946 – 7 December 2026.
7. Google. Google Maps Help: how to find the coordinates of a place. https://support.google.com/maps/answer/18539 – 7 December 2026.
