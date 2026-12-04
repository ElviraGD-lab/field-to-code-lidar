---
title: "How to use this book"
---

## What kind of book this is

This is not a textbook written by someone who already knew everything. It is a diary: we carry out a real project and write down every step in the order in which it was done. What the project is and what it is for is told in the prologue. Here we explain how to use the book.

Its structure is simple. There is a question: can three PNOA coverages be used to measure how much the forest at Puerto de Pajares has grown, and to tell that growth from survey error? To answer it we need a tool, and we build it from an empty page, step by step. Each lesson adds one thing to the tool. That is why the theory does not come as a separate block at the start: it appears at the moment when we cannot take the next step without it.

## What you will be able to do at the end

Understand how an aircraft with a laser obtains a point and how far that point can be trusted. Read a point cloud: what is in the file, which height system it uses, who assigned the classes and how. Work with PDAL, the main open tool for point clouds, from the command line and from Python. Build a terrain model and canopy height. Compare surveys from different years and different instruments: align them, find where they disagree, and work out which change is real and which is noise. And bring the calculation to a form in which another person can use it: a package with tests, an open repository, a plugin for QGIS.

Behind this list stands one skill, and it is the reason for the whole undertaking: not to trust a number until you understand where it came from and how wrong it can be.

## What is not in the book

We teach from scratch our own subject – LiDAR, point clouds and PDAL – and everything our result stands on. The statistics the project needs (median and NMAD, percentiles, least squares, the bootstrap), the slope and aspect of a hillside, and how a plugin for QGIS is built are also worked out here from scratch, in the lesson where we first need them. Other books of the series go deeper – *Spatial Statistics from Scratch* and *PyQGIS from Scratch*; the second one also teaches the Python language itself. We still spell out every line of code in words on the spot: what it does and why it is written that way.

Nor is there an overview of everything LiDAR can do. Individual trees, buildings, drone surveys, terrestrial scanners – all of this exists, but our project does not need it, and we do not go there. What we do need, though, is worked through to the end.

## What you will need

A computer with macOS, Windows or Linux. We work on macOS; where something is done differently on other systems, we say so on the spot. The commands for Windows and Linux are taken from the programs' documentation, and we honestly mark those we have not run ourselves.

The programs are all free and open:

- **QGIS** – to look at point clouds and maps. We have version 4.4.
- **PDAL** with **Python** – all the processing. We have PDAL 2.10 and Python 3.12.
- **VS Code** – an editor in which it is convenient to write and run code.
- **Git** – to get the tool's repository and to keep your own work.

There is no need to install them now. The first lessons have no code: we work out what we are building and gather the data. Before the first program there will be a separate lesson where the whole workplace is set up, step by step, and the same lesson shows how to lay out, run and save the file of each lesson.

The data are open, from the Spanish National Geographic Institute and other public bodies; where to get each dataset is told in the lessons on data. You will need around twenty gigabytes of disk space; this is an estimate, and we will know the exact figure once we have downloaded everything.

Only one skill is needed: working confidently with a map in QGIS using the mouse – opening a layer, changing the style, measuring a distance. You do not need to know how to write code beforehand. But if you have never opened a terminal, the book *PyQGIS from Scratch* will make things easier.

## How a lesson is built

Each lesson answers one question, and that question is its title. Inside, the order is always the same, so that no effort goes on searching:

- **Where we left off** – what has already been done and what is on the disk.
- **What we want to know** – why the project needs this step.
- The explanation itself, brick by brick. Before every calculation the data are written out: what we take, from where, in which units.
- **Did you know** – something curious on the topic.
- **Programmer's secrets** – techniques that save time.
- **New terms** – what appeared in this lesson.
- **If something goes wrong** – what can go wrong and what it looks like.
- **Your data** – where to put in your own area and what should come out.
- **Three questions to think about** on the main point of the lesson and **Three exercises**: one on the new topic, two for revision. The answers are hidden behind a button.
- **Notes and sources** – everything we used, with links.

Lessons assume nothing about one another. Everything needed from earlier material is repeated on the spot: both the command and its explanation. This is deliberate. A command is remembered not the first time, but the tenth.

## How to learn so that it stays with you

Type the code by hand; do not copy it. It is slower, and that is exactly why it works: while you type, you notice what the line is made of.

Do not open the answer before you have tried yourself. An exercise solved with a mistake teaches more than a correct solution that was only read.

Check your result against ours. The lesson always says what should come out. If yours is different, that is no reason to be upset; it is the most useful minute of the lesson: it means there is something to understand.

And put in your own data. The book is written on one mountain pass, but every step can be repeated on any area of Spain that has PNOA surveys.

## What may be used and where to report mistakes

The book is open and lives in the repository [field-to-code-lidar](https://github.com/ElviraGD-lab/field-to-code-lidar). The text and figures may be used under the CC BY 4.0 licence, the code under Apache-2.0: use it, change it, just credit the source. The finished files of each lesson will appear in the `code/` folder as the lessons are written; for now it is empty. The tool itself is in a separate repository, [canopy-growth](https://github.com/ElviraGD-lab/canopy-growth).

If you find a mistake – in the text, in a number, in code that does not run – please let us know. For the book this goes to the [Issues of its repository](https://github.com/ElviraGD-lab/field-to-code-lidar/issues/new): the page, what is wrong and, if you know, how it should be. For code that does not work, add the command, the full text of the error, your operating system and the versions of PDAL and Python. Mistakes in the tool itself go to the Issues of `canopy-growth`.

The PNOA data we use belong to the National Geographic Institute of Spain, and the credit line is compulsory. CNIG gives its exact wording on the page of each coverage: for the point clouds, `LiDAR-PNOA-cob<coverage> <year> CC-BY 4.0 scne.es` – for example `LiDAR-PNOA-cob3 2022-2025 CC-BY 4.0 scne.es` – and for anything we build from them, the same words after `Obra derivada de`.

## Notes and sources

1. Book repository: https://github.com/ElviraGD-lab/field-to-code-lidar – files `README.md`, `CONTRIBUTING.md`, `LICENSE`, `LICENSE-docs`; read 1 December 2026.
2. Tool repository: https://github.com/ElviraGD-lab/canopy-growth – `environment.yml` (Python 3.12, `libpdal-core` 2.10); read 1 December 2026.
3. Versions on our computer: PDAL 2.10.2, Python 3.12.16 – run 1 December 2026; QGIS 4.4 – installed 1 December 2026.
4. Centro de Descargas, CNIG: https://centrodedescargas.cnig.es – accessed 1 December 2026.
