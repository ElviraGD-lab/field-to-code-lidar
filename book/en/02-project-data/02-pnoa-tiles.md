---
title: "How are PNOA tiles organised, and how do we download all the tiles for the project?"
---

## Where we left off

We have the project data table: what is needed for forest growth, what each dataset is for, where it comes from and on what conditions. Its first row is the PNOA-LiDAR point clouds of three coverages over the 8 by 8 km square at Puerto de Pajares. The square is defined in the ETRS89 / UTM zone 30N system (EPSG:25830): X from 270,000 to 278,000 m, Y from 4,759,000 to 4,767,000 m. Over it lie six surveys, three on each side of the pass. So far there is nothing on the disk.

## What we want to know

How PNOA cuts the country into files and what the name of each file means. How to find the right file in each of the three coverages from the coordinate of any place. Which of several versions of one and the same file to take. How many files the project needs and how to download them all at once rather than one by one. How to make the same request for your own area. Whether this can be left to a program. By the end of the lesson we will have on the disk all the point clouds over the frame – from all six surveys. And we will have the answer to a question that will shape the future plugin: can it download the tiles by itself?

## Why the country comes in tiles

The point cloud of the whole of Spain is hundreds of thousands of files. The page of the first coverage in the CNIG download centre lists 327,609 of them [1], the page of the third 621,035 [3]. This cannot be downloaded or opened as a single file, so the country is cut into squares on the UTM grid. Each square is a separate file, and it is called a **tile**.

The tile size is written in the technical specifications for the contractor. In the first and second coverages a tile is 2 by 2 km, and its upper left corner sits on an even number of kilometres [5]. The second coverage also has 1 by 1 km tiles, but only in lots with higher density [2]. In the third coverage there are ten times as many points, the tile was reduced to 1 by 1 km, and its upper left corner sits on a whole kilometre [6].

A surveyor knows this from the sheet layout of topographic maps: the sheet reference tells at once where the sheet lies, and the neighbouring sheets can be found without a map.

## Reading a tile name

We take one real file of the first coverage of Asturias:

```
PNOA_2012_LOTE_AST_274-4764_ORT-CLA-CIR.laz
```

What each part means is explained by CNIG in the explanatory file `LEEME.txt` (Spanish for 'read me'), which comes with the auxiliary material of the coverage [4]:

| Part | What it means |
|---|---|
| `PNOA` | the programme |
| `2012` | year the lot was surveyed |
| `LOTE_AST` | the Asturias lot |
| `274-4764` | coordinates of the upper left corner in kilometres: X = 274,000 m, Y = 4,764,000 m |
| `ORT` | orthometric heights, that is, above sea level, as on a topographic map |
| `CLA` | the points are automatically classified: the contractor gave each one a class – ground, vegetation, building and so on |
| `CIR` | the colour of the points is taken from an infrared image from another flight over the same place |
| `.laz` | a point cloud in compressed form |

The main thing in the name is the number `274-4764`. It is the **upper left corner**, not the centre and not the lower corner. So the tile covers X from 274,000 to 276,000 m and Y from 4,762,000 to 4,764,000 m: from the number in the name, Y goes **down** and X goes to the right. We checked this against the file itself: its boundaries are recorded in it, and they are exactly these.

On the other side of the pass, the tile for the same place is called `PNOA_2010_LOTE4_CYL_274-4764_ORT-CLA-CIR.laz`: a different year, lot 4 of Castilla y León, but the same corner.

The tile of the second coverage for the same place in Asturias is called:

```
PNOA_2020_AST_274-4764_ORT-CLA-IRC.laz
```

Here the year is 2020, yet the lot was flown from November 2020 to July 2021. The name does not tell us when the aircraft flew over our tile: the year in the name is the year of the lot, not the flight date. The date is looked up in the strip tables. In Castilla y León the same tile of the second coverage is `PNOA_2021_CYL-NW_274-4764_ORT-CLA-IRC.laz`, the lot for the north-west of the community.

In the third coverage the name is built differently:

```
PNOA_2024_AST_274-4764_H30_NPC01.LAZ
```

`H30` is the letter H and the number of the UTM zone, 30. Spain lies in several UTM zones: the download centre accepts coordinates in zones 28 to 31 [3]. The zone number in the name tells us which coordinate system the points of the tile are in.

`NPC01` is the classification level. Under the technical specifications it is the first automatic classification of the cloud [7]. CNIG states plainly that files are first published with a basic classification level and later replaced by the following levels, NPC02 and NPC03 [3]. So a tile we downloaded today may be a different file on the website a year from now. This matters for repeatability, and we will come back to it under the mistakes.

## One name, different squares

This is an easy place to go wrong. Tile `274-4764` exists in both the first and the third coverage, but they are different squares:

```
            X 274 000    275 000    276 000
Y 4 764 000  +----------+----------+
             | 274-4764 | 275-4764 |
             |  (3rd)   |  (3rd)   |
Y 4 763 000  +----------+----------+   the whole 2 × 2 km square is
             | 274-4763 | 275-4763 |   tile 274-4764 of the 1st and 2nd coverages
             |  (3rd)   |  (3rd)   |
Y 4 762 000  +----------+----------+
```

A tile of the first coverage covers 4 km², while the tile of the third coverage with the same name covers only its upper left quarter. To get one and the same place in all the coverages, for one 2 × 2 km tile we need to take four 1 × 1 km tiles: `274-4764`, `275-4764`, `274-4763`, `275-4763`.

## How to find a tile from a coordinate

Since the name is a corner, it can be calculated from the coordinate of any point. Without a map, without the website, and in the same way for any place in Spain.

**Data for the calculation**

| Symbol | What it is | Value | Units | Source |
|---|---|---|---|---|
| `x` | easting of the point, ETRS89 / UTM 30N | 275,400 | m | a point inside our frame, taken as an example |
| `y` | northing of the point | 4,762,700 | m | the same |
| `tile_size` | side of the tile | 2,000 (1st and 2nd coverages), 1,000 (3rd) | m | PNOA technical specifications [5], [6] |

The X of the tile's left edge is the nearest multiple of the tile size **below** the point. The Y of the upper edge is the nearest multiple **above** it, because the tile is named after its upper edge:

```
x_km = floor(x / tile_size) * tile_size / 1000
y_km = ceil(y / tile_size) * tile_size / 1000
```

`floor` rounds down to a whole number, `ceil` rounds up.

First and second coverages, `tile_size = 2000`:

```
x_km = floor(275400 / 2000) * 2 = floor(137.7) * 2 = 137 * 2 = 274
y_km = ceil(4762700 / 2000) * 2 = ceil(2381.35) * 2 = 2382 * 2 = 4764
```

Tile `274-4764`.

Third coverage, `tile_size = 1000`:

```
x_km = floor(275.4) = 275
y_km = ceil(4762.7) = 4763
```

Tile `275-4763`.

We check this a second way, by the boundaries. Tile `274-4764` covers X 274,000–276,000 and Y 4,762,000–4,764,000 – our point (275,400; 4,762,700) is inside. Tile `275-4763` covers X 275,000–276,000 and Y 4,762,000–4,763,000 – the point is inside too. Both answers agree.

One caveat. If a point lies exactly on the boundary between tiles, the formula will pick one of the two neighbours. This is rare, but for a point on a boundary we look at both tiles.

## Which tiles the project needs

The project needs the whole 8 × 8 km frame: X 270,000–278,000, Y 4,759,000–4,767,000. This is the whole area of the first part of the project at Puerto de Pajares; no other clouds will be needed here. The second area, in the north of Galicia, we will choose and download in chapter 17, once the method has been fixed.

How many tiles cover the frame is worked out by the same rule as the tile name.

**First and second coverages, 2 × 2 km tiles.** In X the frame runs from 270 to 278 km: these are tiles 270, 272, 274 and 276, four columns. In Y the name of a tile is its upper edge. The lower edge of the frame, 4,759 km, falls in the tile from 4,758 to 4,760 km, and the upper edge, 4,767 km, in the tile from 4,766 to 4,768 km. So the rows are 4,760, 4,762, 4,764, 4,766 and 4,768, five in all. That gives 4 × 5 = 20 cells.

**Third coverage, 1 × 1 km tiles.** In X the tiles run from 270 to 277, in Y from 4,760 to 4,767. That gives 8 × 8 = 64 cells.

Each cell was flown by the Asturias lot, the Castilla y León lot or both: the border between the communities runs through the frame, and the lots were flown with a margin beyond their own border. How many tiles each lot has cannot be worked out by calculation; only the download centre knows. Here is its answer to a request for the frame [11] (how to make such a request is explained below):

| Coverage | Lot | Tiles | Size in the CNIG list, MB (rounded to tenths) |
|---|---|---|---|
| 1st | Asturias 2012 | 18 | 369.4 |
| 1st | Castilla y León 2010 | 20 | 353.4 |
| 2nd | Asturias 2020/21 | 14 | 1,494.6 |
| 2nd | Castilla y León 2021 | 20 | 2,976.4 |
| 3rd | Asturias 2024 | 58 | 3,509.1 |
| 3rd | Castilla y León 2025 | 56 | 4,860.1 |
| | **total** | **186** | **13,563.0** |

We check this against the calculation. Castilla y León has 20 tiles in both the first and the second coverage, that is, every cell is filled. Asturias 2012 lacks two cells of the bottom row, `274-4760` and `276-4760`: they lie entirely on the León side. Asturias 2020/21 lacks the whole bottom row and two more cells, `276-4762` and `276-4764`. In the third coverage there are 58 + 56 = 114 tiles for 64 cells: many cells were flown by both lots. There are no empty cells.

The sizes show how the data have grown. A first-coverage tile of Asturias, 4 km², weighs about 20 MB, while the four third-coverage tiles over the same 4 km² weigh about 244 MB, almost twelve times as much.

## Colour: one tile in two versions

In the first and second coverages each tile is published twice, in two colour versions [1], [2]. The only difference is the colour given to the points:

- `COL` and `RGB` – ordinary colour. In the first coverage it was taken from the PNOA orthophoto, in the second from an image taken on the same flight as the LiDAR.
- `CIR` and `IRC` – infrared colour. In the first coverage it was taken from another flight over the same place, in the second from an image from the same flight [4].

The points themselves are the same in both versions. We checked this on a León tile of the first coverage: the `CIR` and `COL` files have the same boundaries and the same number of points, 3,796,964. Colour is not needed for forest height: we calculate growth from the coordinates of the points. There is no reason to download both versions – that is twice the time and twice the space.

We take the **infrared version**: `CIR` in the first coverage, `IRC` in the second. If we need to tell forest from meadow by eye, it is more convenient: living foliage strongly reflects near-infrared light, and in this colouring vegetation stands out at once. In the third coverage there is nothing to choose: there is one file per tile, and the points are coloured with four bands at once – red, green, blue and infrared [3].

## Can tiles be downloaded with code?

This question matters to us, and not out of curiosity. We want the plugin to work on any area of Spain: a person draws an area, and the tool fetches the tiles it needs by itself. If CNIG allows a program to download files, the plugin can do this itself. If not, the tool has to work with a folder of tiles the person has downloaded beforehand.

Here is what we found. For many files CNIG offers bulk download: the files are collected in a basket, then a Java application is launched that downloads them to the computer [8]. This is convenient for a person, but a program cannot call such an application by itself. For terrain models CNIG has programmatic access – the standard web interface OGC API – Coverages, through which a program requests a piece of a terrain model [10]. For point clouds we found no such description, either on the product pages or in the download guide [1]–[3], [8].

'We did not find it' does not yet mean 'it does not exist', and we write it honestly that way. But a tool for other people cannot be built on a method that is not described anywhere and may stop working any day. So the decision for the project is this: `canopy-growth` and the plugin work with a folder of tiles downloaded by a person. From the file names the tool works out by itself which tiles are needed for the area and checks that they are all there, while the person downloads them with the basket or bulk download. This is what we will do now. If CNIG ever opens access for programs, it will not be hard to add: nothing else changes because of it.

## Downloading everything in one request

There is no need to look for tiles one by one. On its map search page the download centre accepts a file with the outline of an area and finds by itself all the tiles that this outline touches. A Shapefile in a ZIP archive, KML, GPX or GeoJSON will do, with the coordinates in the file in WGS84 [11].

Such a file for our frame is ready: `pajares_frame.geojson`, in the book's repository, in the folder `code/ch02/` [12]. It is an ordinary text file. If we open it in any text editor, we can see inside the four corners of the frame, written as longitude and latitude. Each side of the frame in it is moved 10 m inwards. The edges of the frame lie exactly on tile boundaries, and without this shift the search could catch neighbouring tiles beyond the frame.

The steps are:

1. On the map search page [11], choose to upload a file and select `pajares_frame.geojson`. Below, choose the product – LiDAR of the 1st coverage – and press the button that shows the results on the map.

```{figure} ../../images/ch02-02-cnig-upload-frame.png
:alt: The map search panel with the file `pajares_frame.geojson` uploaded and the product LiDAR 1ª Cobertura selected

The map search panel with the file `pajares_frame.geojson` uploaded and the product LiDAR 1ª Cobertura selected
```

2. The server answers with a list of all the files that touch the frame: for the first coverage there are 80 of them. We add them all to the basket at once.

```{figure} ../../images/ch02-02-cnig-frame-query.png
:alt: The answer to the request with the frame file for the 1st coverage: '80 ficheros', with both colour versions of each tile in the list

The answer to the request with the frame file for the 1st coverage: '80 ficheros', with both colour versions of each tile in the list
```

3. The same for the 2nd coverage (68 files) and the 3rd (114 files). The basket now holds 262 files.

```{figure} ../../images/ch02-02-cnig-basket.png
:alt: The download centre basket with 262 files and the button to start the download

The download centre basket with 262 files and the button to start the download
```

4. From the basket we start the bulk download [8] and download everything into one empty folder, for example `data/raw/_download/`. According to the CNIG list this is 17,769 MB.

5. We sort the files by coverage using the year in the name: 2010 and 2012 into `data/raw/pnoa_cov1/`, 2020 and 2021 into `data/raw/pnoa_cov2/`, 2024 and 2025 into `data/raw/pnoa_cov3/`.

6. We delete what the project does not need – 76 files. These are the ordinary-colour files of the first and second coverages: 40 files with `COL` in the name and 34 with `RGB`. And two more tiles of zone 29, about which more below. That leaves 186.

We can avoid downloading the extra files at all. The search results have a filter by colour version: if before adding to the basket we choose the infrared version of each lot in it, only the files we need go into the basket, and the download is 4 GB smaller. We added everything at once: it is simpler, and the extra files are deleted in a minute.

The two zone 29 tiles are `PNOA_2010_LOTE4_CYL_758-4768_ORT-CLA-CIR.laz` and `PNOA_2010_LOTE4_CYL_758-4770_ORT-CLA-CIR.laz`. This is the same ground at the western edge of the frame, only in the neighbouring UTM zone, zone 29: the 2010 Castilla y León lot was delivered as tiles in both zones. We work in zone 30, so we delete these two tiles.

We check that everything is in place. In Finder, at the bottom of the folder window, we can see how many items it holds: there should be 38 in `pnoa_cov1`, 34 in `pnoa_cov2` and 114 in `pnoa_cov3`.

In the list on the website the name is written with hyphens and in capital letters, for example `PNOA-2024-AST-274-4764-H30-NPC01.LAZ` [3]. In the downloaded file the parts are separated by underscores. The name reads the same.

Registering is not required, but it is useful. According to CNIG, a registered user downloads without limits and sees the history of their downloads [9]. For a hundred or so files this comes in handy.

We never change or rename the original files: the name is the tile's passport, and anyone who wants to repeat our work will find the tile by it. Next to them we write down the download date and the page the files were taken from.

## A frame file for your own area

The file `pajares_frame.geojson` is not a program but a text with coordinates. To search for the tiles of your own area, no programming is needed: it is enough to change the four corners in it.

We open the file in a plain text editor: TextEdit on macOS, Notepad on Windows. Inside there is this:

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

Only the five lines inside `"coordinates"` need changing. Each of them is one corner: `[longitude, latitude]` in WGS84 degrees [13]. In our file these are the south-west, south-east, north-east and north-west corners, and the last line repeats the first: the outline has to close. The word `pajares_frame` can be replaced with your own name. Everything else stays as it is.

Where to get the coordinates of your corners. The easiest place is Google Maps: right-click a point on the map, and its coordinates in degrees appear in the first line of the menu; clicking them copies them [14]. Google writes latitude first, then longitude, for example `43.020789, -5.822545`. In our file they have to go the other way round: `[-5.822545, 43.020789]`.

Three rules for the file to be read:

- **Longitude first, then latitude.** Our area, like most of Spain, lies west of Greenwich, so its longitude is negative, with a minus sign.
- **A decimal point, not a comma.** `43.02`, not `43,02`: in this file the comma separates numbers.
- **Save as plain text with the ending `.geojson`.** In TextEdit, first turn the document into plain text (Format → Make Plain Text), otherwise the file is saved with formatting and the website will not understand it.

If the edge of your area lies exactly on a round kilometre of the UTM grid, as ours does, move the corners slightly inwards. We moved them by 10 m, which is about 0.0001 degrees. Otherwise the search may catch neighbouring tiles beyond the edge.

The finished file is uploaded to the map search in exactly the same way as ours. The same file can be used to search the download centre for other products too, for example terrain models: the product is chosen in the same list [11].

## Did you know

The `LEEME.txt` of the first coverage has a short note that is easy to miss. In the `2017_NAVARRA` lot (that is its name in this file, although the coverage page gives the years 2008-2015) the class codes are different from those in the rest of the country: there class 12 means the 2014 terrain model, not strip overlap as everywhere else, and class 11 is noise [4]. One and the same number in one and the same field of the file means different things in different lots. That is why the explanatory file is worth reading before trusting the classes, especially when data from several lots are combined in one piece of work.

## Programmer's secrets

- **The tile name is the key.** Do not rename downloaded files. Everything we need to know about a tile is already written in its name, and the program will find tiles precisely by it.
- **One folder per coverage.** Tiles with the same number from different coverages lie side by side but do not get mixed up.
- **A tile is calculated, not searched for.** The formula with `floor` and `ceil` gives the tile name for any point. We will soon teach it to a program.
- **`LEEME.txt` next to the data.** Put it in the same folder as the clouds: in six months there will be no need to remember what `CIR` or class 12 means.
- **First count, then download.** When we know in advance how many cells there should be, the server's answer can be checked in a minute, and an extra or missing tile shows at once.
- **The download date on the same day.** Third-coverage files change their classification level, so without a date it is impossible to say which version we calculated from.

## New terms

| Term | What it is |
|---|---|
| tile | one cloud file, a 2 × 2 km square (1st and 2nd coverages) or 1 × 1 km (3rd) |
| tile name | coordinates of the upper left corner in kilometres, for example `274-4764` |
| upper left corner | the point after which a tile is named: the smallest X and the largest Y |
| colour version | the same tile with the points coloured differently: `COL`/`RGB` – ordinary colour, `CIR`/`IRC` – infrared; the points are the same |
| classification level | in the 3rd coverage: `NPC01` – the first automatic classification, then `NPC02`, `NPC03` |
| UTM zone | in a 3rd-coverage tile name – `H30`: the letter H and the zone number; our area is in zone 30 |
| basket | the list of files on the CNIG website that are downloaded together |
| bulk download | the official CNIG way of downloading many files: a Java application launched from the basket |
| search by file | a search in the download centre by an area outline from a file (Shapefile, KML, GPX, GeoJSON) |
| GeoJSON | a text file with the coordinates of an outline; a corner is written as `[longitude, latitude]` in WGS84 |
| `LEEME.txt` | the name of CNIG's explanatory file for a coverage: file names, classes, dates |

## If something goes wrong

- **One name is taken for one place.** Tile `274-4764` of the first coverage covers 4 km², that of the third only a quarter of it. If they are compared as the same square, three quarters of the 'difference' will simply be someone else's ground.
- **The corner is taken for the lower one.** If we think `4764` is the lower edge, the tile shifts a whole tile upwards, and the points are looked for in the wrong place.
- **Both colour versions are downloaded.** Twice the time and space for the same points: the first-coverage folder will hold 76 files instead of 38.
- **Zone 29 tiles arrive.** `758-4768` and `758-4770` in the first coverage are the same ground in another coordinate system. We do not need them.
- **Latitude and longitude are swapped.** Google Maps gives latitude first, while in a GeoJSON file longitude is written first. If they are not swapped, the outline ends up far from the area (with our corners, in the Indian Ocean), and the search finds nothing.
- **The file is saved with formatting.** By default TextEdit saves a document with formatting. The website will not read such a file: first plain text, then save with the ending `.geojson`.
- **The size 'does not add up'.** CNIG writes 'MB' but actually counts in units of 1,048,576 bytes (the tile `PNOA_2010_LOTE4_CYL_274-4764_ORT-CLA-CIR.laz` is 20.78 in the list and 21,785,563 bytes on disk). Finder counts in millions of bytes, so it will show CNIG's 13,563 'MB' as about 14.2 GB.
- **The year in the name is taken for the flight date.** `PNOA_2020_AST…` was flown somewhere between November 2020 and July 2021, and exactly when over our tile is not written in the name.
- **The level and the date are not recorded.** `NPC01` on the website will in time be replaced by `NPC02`. Without a record of what exactly was downloaded and when, the result cannot be repeated.
- **Tiles are selected by strip, not by area.** A survey strip is long and extends far beyond the area. If we take all the tiles the strips over our square pass across, tiles beyond its edge get into the list. Tiles have to be selected by the boundaries of the area.
- **The browser renamed a file.** If such a file was already in the downloads folder, the browser adds '(1)' to the name, and the name stops being the tile's passport. It is better to download straight into an empty folder.

## Your data

- **Your own tile.** Take the coordinates of your place in its UTM zone and calculate the tile name in the first and third coverages with the formula. Then find this tile on the coverage page in the download centre: the name should match.
- **Your own lot.** Look in the name to see which lot and year your tile has in each coverage, and find in `LEEME.txt` what the letters after the coordinates mean.
- **Your whole area.** Count how many cells of each coverage cover your area. Then make your own frame file and a request in the download centre, and compare the answer with your calculation: did every cell get a tile?

## Three questions to think about

1. Why are tile `274-4764` of the first coverage and tile `274-4764` of the third coverage not the same place?

::::{dropdown} Answer
The tile name is the coordinates of its upper left corner, and the tiles have different sizes. In the first coverage the 2 × 2 km tile covers X 274,000–276,000 and Y 4,762,000–4,764,000. In the third, the 1 × 1 km tile with the same corner covers X 274,000–275,000 and Y 4,763,000–4,764,000, only the upper left quarter. To cover the same place, four tiles of the third coverage are needed.
::::

2. Why do we download only one colour version, and why the infrared one?

::::{dropdown} Answer
The points in the two versions are the same; only the colour differs, and we calculate forest growth from the coordinates. The second version adds nothing except time and disk space. We take the infrared one because living foliage stands out strongly in it, and forest is easier to tell from meadow by eye. In the third coverage there is nothing to choose: there is one file, with both ordinary colour and an infrared band.
::::

3. Why does the answer to 'can tiles be downloaded with code?' matter for the project?

::::{dropdown} Answer
The design of the plugin depends on it. If CNIG gave programmatic access to the clouds, the plugin could download the tiles for a drawn area by itself. We found no described access, and a tool cannot be built on an undescribed method. So `canopy-growth` works with a folder of tiles downloaded by a person: it works out from the names which tiles are needed and checks that they are all there.
::::

## Three exercises

1. A point lies at X = 271,300, Y = 4,765,600 (ETRS89 / UTM 30N). What is the name of the tile containing this point in the first coverage and in the third? Which four tiles of the third coverage cover tile `276-4762` of the first coverage?

::::{dropdown} Answer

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

In the first coverage the tile is `270-4766`, in the third `271-4766`. Tile `276-4762` of the first coverage covers X 276,000–278,000 and Y 4,760,000–4,762,000. It is covered by the third-coverage tiles `276-4762`, `277-4762`, `276-4761` and `277-4761`.
::::

2. A second-coverage tile of Asturias is called `PNOA_2020_AST_274-4764_ORT-CLA-IRC.laz`. Can we tell from this name that the forest over the tile was surveyed in 2020? Why does this matter for beech growth?

::::{dropdown} Answer
We cannot. The name carries the year of the lot, and the Asturias lot of the second coverage was flown from November 2020 to July 2021; the flight date over our place is not recorded in this lot's strip tables. For beech this matters: in winter it is leafless, in summer it is in leaf. The laser sees above all the foliage, and a leafless forest looks different to it. While the date is unknown, so is whether this survey can be compared with the summer ones.
::::

3. We downloaded the tile `PNOA_2024_AST_274-4764_H30_NPC01.LAZ`. Answer the four questions for a dataset: where it lies and what it is called, how to get it, what format and coordinate system it is in, and what may be done with it.

::::{dropdown} Answer
- *Where and what it is called:* the CNIG download centre, page LiDAR 3ª Cobertura; file `PNOA_2024_AST_274-4764_H30_NPC01.LAZ`, classification level NPC01, download date.
- *How to get it:* free, from the basket on the website; registration is not required but removes the limits on the number of downloads.
- *Format and system:* LAZ, a compressed point cloud; ETRS89 / UTM zone 30 (EPSG:25830), orthometric heights; the points are coloured with RGB and infrared bands.
- *What may be done with it:* an IGN licence compatible with CC BY 4.0: it may be used and changed, provided the source is credited with the wording CNIG gives on the coverage page. For the files themselves this is `LiDAR-PNOA-cob3 2022-2025 CC-BY 4.0 scne.es`, and for what we have built from them, `Obra derivada de LiDAR-PNOA-cob3 2022-2025 CC-BY 4.0 scne.es` [3].
::::

## Notes and sources

1. Centro de Descargas del CNIG. LiDAR 1ª Cobertura (2008-2015): product description, 2 × 2 km tiles, RGB and IRC versions, number of files. https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura – 4 December 2026.
2. Centro de Descargas del CNIG. LiDAR 2ª Cobertura (2015-2021): 2 × 2 km tiles (1 × 1 km in higher-density lots), RGB and IRC versions. https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura – 3 December 2026.
3. Centro de Descargas del CNIG. LiDAR 3ª Cobertura (2022-2025): 1 × 1 km tiles, RGBI colour, classification levels NPC01–NPC03, UTM zones 28–31, number of files, attribution wording. https://centrodedescargas.cnig.es/CentroDescargas/lidar-tercera-cobertura – 4 December 2026.
4. CNIG. Información auxiliar LiDAR 1ª cobertura, file `LEEME.txt`: sections «Nomenclatura de ficheros» and «Clasificación de los ficheros». Downloaded from the coverage page: https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura – 3 December 2026.
5. Instituto Geográfico Nacional. Especificaciones Técnicas para el Plan Nacional de Ortofotografía Aérea LiDAR (PNOA-LiDAR), 2020, section «Distribución de hojas». https://pnoa.ign.es/resources/archivos/EspTec/191003_Especificaciones_VL_2020.pdf – 3 December 2026.
6. Instituto Geográfico Nacional. 241004-LID3-SPC-LID-00122-IGN, Ed. 2.0, Especificaciones técnicas, nube de puntos, 3ª cobertura, section «Distribución de hojas». https://pnoa.ign.es/resources/archivos/EspTec/241004-LID3-SPC-LID-00122-IGN%20%20Ed%202.0%20Esp.%20Tec.NP.pdf – 3 December 2026.
7. Instituto Geográfico Nacional. Especificaciones técnicas de la clasificación datos LiDAR 3ª cobertura, version 260320, «Nomenclatura NPC01». https://pnoa.ign.es/resources/archivos/EspTec/Especificaciones_tecnicas_clasificacion-LID3.pdf – 3 December 2026.
8. Instituto Geográfico Nacional, CNIG. Descarga masiva de archivos con Java. https://centrodedescargas.cnig.es/CentroDescargas/txtInfoDesc/ManualDescargaAutomatica_ES.pdf – 5 December 2026.
9. Moral Fernández L., Velasco Tirado A. 2025. The CNIG Download Centre. Free and open use of Spain's geospatial data. *Abstracts of the ICA* 10: 201. https://doi.org/10.5194/ica-abs-10-201-2025
10. Instituto Geográfico Nacional, CNIG. API de acceso y descarga de coberturas (OGC API – Coverages) del Sistema Cartográfico Nacional. https://api-coverages.idee.es – 3 December 2026.
11. Centro de Descargas del CNIG. Buscar en mapa: search by uploaded file (Shapefile in ZIP, KML, GPX or GeoJSON; coordinates in WGS84, EPSG:4326); answer to the request for the frame for the three coverages; colour version filter. https://centrodedescargas.cnig.es/CentroDescargas/buscar-mapa – 4 December 2026.
12. Frame file `pajares_frame.geojson`, book repository. https://github.com/ElviraGD-lab/field-to-code-lidar/tree/main/code/ch02
13. Butler H. et al. 2016. RFC 7946. The GeoJSON Format: coordinates in WGS84, 'longitude, latitude' order, closed outline. https://www.rfc-editor.org/rfc/rfc7946
14. Google. Google Maps Help: Search by latitude & longitude – coordinates by right-click, latitude before longitude. https://support.google.com/maps/answer/18539 – 4 December 2026.
