---
title: "How to read this book"
---

## What this book is

**This is the diary of one engineering project.** We build an open tool, `canopy-growth`, which calculates how fast forest grows from Spain's free national LiDAR surveys. We start with an empty folder and go all the way to a working tool and a result.

We learn LiDAR from scratch, as the work goes along. Each new thing appears when the project needs it, and not before.

**Each lesson is a step in the project, not a textbook topic.**

## Who it's for

For an engineer, technician or student who knows the field: surveying, coordinates, maps, QGIS. To begin with, there's no need to know LiDAR or to be able to write programs.

The whole path can be repeated on another site. Wherever our own data needs to go in, there's a 'Your data' note: it says exactly what to replace.

## What we learn here, and what we take ready-made

Here we learn from scratch:

- how LiDAR measures, and how accurate a single point is;
- what's inside a point cloud file;
- how to process point clouds with PDAL;
- how to build a digital terrain model (DTM) and canopy height;
- how to compare two surveys and tell growth apart from error;
- how to turn code into a tool: a package, tests, a plugin.

Some tools we only use. Other books in the *From Field to Code* series teach them: Python and QGIS plugins – *PyQGIS from Scratch*; statistics – *Spatial Statistics from Scratch*; satellite imagery – *Remote Sensing from Scratch*. Wherever we need one of these tools, we name the book and the chapter and give a short explanation, enough for our step.

## How a lesson works

Every lesson is built the same way:

1. **Where we left off** – briefly, so there's no need to page back.
2. **What we want to know** – the question, our hypothesis and how we'll check it. This is written before the calculation.
3. **Input data** – a table of all the numbers with their sources, followed by the steps: sketch, formula, calculation, code, a check by a second method.
4. **What we found** – the result side by side with the hypothesis. If they don't match, that's a result too.
5. **If something goes wrong** – the errors we ran into, and how we found the cause.
6. **Your data** – what to replace for another site.
7. **Summary** – new terms and new code.
8. **Questions for an engineer** – two or three questions to check understanding, with the answer under each.
9. **Exercises** – three short memory exercises.
10. **The open question.**
11. **Notes and sources.**

## Where the numbers come from

**Every number in the book has a source.** In this order:

1. our own data, which we downloaded and calculated ourselves;
2. official documents: survey specifications, flight metadata, instrument certificates, regulations;
3. scientific papers;
4. the press – only to report an event, never for a calculation.

There are no made-up examples in the book. If a number we need doesn't exist yet, we say so.

## How we check ourselves

A number can look plausible and still be wrong. So we have three rules:

- **The threshold is written down before the calculation.** First we decide what result we'll count as good, and only then do we calculate.
- **Every calculation is checked by a second method** – like a check measurement in the field.
- **A negative result is published just like a positive one.** If an old survey doesn't let us measure growth, we say so with a number.

## What we need for the work

A computer running Windows, macOS or Linux, and free disk space for the data. All the software is free and open. We install each program when we first need it, and show every step.

The lesson code is in the book's repository, in the `code/` folder. The tool's code is in the `canopy-growth` repository.

## If there's a mistake

The book and the tool are open. A mistake in the text or the code can be reported on the book's repository page, under Issues: which lesson, what's wrong, and what it should be.

The book's text is published under the CC BY 4.0 licence, and the code under the Apache-2.0 licence. LiDAR data: PNOA cedido por © Instituto Geográfico Nacional.

**The project's first question: who needs forest growth rates, and why.**
