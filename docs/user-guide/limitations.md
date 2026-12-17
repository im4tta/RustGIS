# Known Limitations

This page collects in one place the limits described across the guide: how much memory RustGIS
plans for, how many features it reads, when it draws a sample, what the web app can't do and what
happens without a datum grid. Each section links to the page with the full detail, and that page
is the reference: where a number here and there differ, the linked page is right.

RustGIS says when it meets one of these limits. A file or result past a limit is refused, naming
the limit, rather than read in part; a sample says it is one; a loss of data or accuracy is
reported with a [loss code](loss-codes.md). On the command line, `rustgis-cli run --strict` stops
after the first command that reports a loss you haven't allowed
([Command line](../cli.md#strict-runs)).

## Memory

On the desktop most limits follow the computer's memory (or a container's memory limit, when it is
lower): each plans for a quarter of it, between a floor and a ceiling, and for less when RustGIS
already holds a lot or other programs leave little free. So a job that runs on one computer can be
refused on a smaller one, or a minute later on the same one; the error names the limit. `gp.env`
returns the limits on this computer (`limits`). The web app uses fixed limits, the floors below,
since a browser doesn't say how much memory it has.

| Limit | Web app | Desktop |
| --- | --- | --- |
| Samples a raster read holds (cells × bands, `rasterSamples`) | 32 million | 120 million, up to 1 billion (about 500 million with 16 GB) |
| Pixels of a raster a tool makes (`outputPixels`) | 64 million | 64 million, up to 512 million |
| Features read from a service page by page (`pagedFeatures`) | 100,000 | 100,000, up to 1 million |
| Cells of a Kernel Density raster (`densityCells`) | 16 million | 16 million, up to 512 million |
| Memory for Buffer's output (`bufferBytes`) | 128 MiB | 512 MiB, up to 8 GiB |
| A file read into memory whole (`fileBytes`: CityGML, CityJSON, zips, DXF, GeoJSON not read in place) | 256 MiB | 256 MiB, up to 4 GiB (about 512 MiB for every 16 GiB) |
| KML, KMZ, LandXML, RSS, Atom and GeoRSS files | 256 MiB | 256 MiB |
| A project file saved or opened (`projectBytes`) | 512 MiB | 512 MiB, up to 4 GiB |
| Undo and Redo (`undoBytes`) | 256 MiB | 256 MiB, up to 4 GiB; at most 200 steps either way |
| A download | 256 MiB | 512 MiB |
| Features read whole from a file read in place (the whole-read budget) | up to 1 GiB | a quarter of memory, 256 MiB to 4 GiB; a custom cap up to three-quarters |
| Features kept for the view across a map's streamed layers | 48 MiB | 128 MiB |

When Undo and Redo outgrow their budget, the oldest Undo steps go first, with a message. An edit
that needs a copy of a layer first checks that the copy fits, and frees Undo steps to make room
when it doesn't; nothing is checked in the web app.

Details: [the limits table](analysis.md#analysis-workflows) (`gp.env`), [large files and the
whole-read budget](data.md#large-files), [streamed view memory](data.md#streamed-view-memory),
[files on the web](data-formats.md#files-on-the-web). On a phone the limits plan from what the
system allows, and every whole file is held to 256 MiB ([Field Work](field-work.md#memory)).

## Feature and point counts

| What | Web app | Desktop |
| --- | --- | --- |
| A GeoPackage, GeoParquet, FlatGeobuf or (desktop) Shapefile file is read in place, a view at a time, rather than loaded whole | past 100,000 features | past 100,000 features |
| Features a file read in place holds | no limit; whole reads within the whole-read budget | no limit; whole reads within the whole-read budget |
| Features read at once from other sources (a large GeoJSON read in place, LAS/LAZ, databases, a file by its web address) | 500,000 | 2 million |
| Feature tables a GeoPackage adds | 32 | 32 |
| Datasets a File Geodatabase loads | — (desktop only) | 512, up to 2 GiB per table |
| LiDAR points kept, as an evenly spread sample | 500,000 | 2 million |
| LAZ points read | the first 40 million | the first 400 million |
| LiDAR points a tool, export or Load All Features takes | 500,000 | 2 million |

A source past its limit is refused, not processed as a sample, and tools, exports and **Load All
Features** refuse a point cloud past its limit: use a smaller extract. A layer read in place can't
be edited until you choose **Load All Features**. Details: [Large files](data.md#large-files),
[Supported Data Formats](data-formats.md#vector-and-tabular-files).

## Sampled drawing

These draw a sample, and say so; zoom in, or load the layer, to see every feature:

- **A file read in place** draws an evenly spread sample when its view holds more than 250,000
  features (100,000 in the web app). Its tooltip in Layers says so.
- **Streamed layers in one map** share the memory for the view's features (above); complex records
  can bring a layer's sample below that count. The sample is marked as incomplete, and a feature
  too large to fit is a layer error rather than left out.
- **A large database table** (PostgreSQL and PostGIS, past 100,000 rows) is read a view at a time,
  and the server sends an evenly spread sample when more rows match than a view draws.
- **A point cloud** keeps its sample from when it was read; zooming in doesn't bring back points
  left out of it.

Details: [Large files](data.md#large-files), [PostgreSQL and PostGIS](data.md#postgresql-and-postgis).

## What the web app can't do

The [web app](https://web.rustgis.app) runs most of RustGIS in the browser, but the browser sets
limits a desktop doesn't:

- **One thread.** Work that uses several threads on the desktop runs on one.
- **Lower memory limits** (the tables above).
- **No external programs.** Formats read through GDAL or DuckDB, database connections, File
  Geodatabase folders, ArcGIS packages (unpack one and add the data inside) and PDF or GeoPDF files
  need the desktop app or `rustgis-cli`.
- **Files are uploaded,** not opened by path, and commands can't write to a folder: exports are
  downloads. A GeoParquet or FlatGeobuf file read in place by its web address isn't read whole:
  download it to load it.
- **Web data needs CORS.** A server must allow requests from web pages; one that doesn't (such as
  the Census geocoder) needs a CORS-enabled proxy. A request carrying a login isn't redirected.
- **No system keychain.** Logins last for the session.
- **No waiting for tiles.** An export whose web tiles haven't all arrived says so rather than
  waiting for them.
- **No assistant agents** and no sign-in that returns to a local address.

Details: [Supported Data Formats](data-formats.md), [Data Sources](data.md#data-sources),
[AI Assistant](assistant.md).

## Coordinates and datum grids

- **Datum grids aren't downloaded unless you ask.** The most accurate transformation between two
  datums often needs a grid file. Without it, RustGIS uses the next transformation PROJ lists and
  says so ([`approximated.transformation`](loss-codes.md#approximated.transformation)): for NAD27,
  positions can be off by up to about 10 m. **Settings › Datum Grids** downloads the grids.
- **A grid named in a file's own definition isn't applied** (a WKT `BOUNDCRS`, `PROJ4_GRIDS` or
  `+nadgrids`). The system's own shift to WGS 84 is used when it has one, with a notice naming the
  grid.
- **Heights, measures and epochs.** Z and M values are dropped on import, there are no vertical or
  compound coordinate systems yet, and a coordinate epoch isn't kept.
- **Datums with no known transformation** to WGS 84 are read as WGS 84, possibly a few hundred
  metres off.

RustGIS suits mapping and analysis where an error of a metre or less is invisible; it isn't yet a
tool for survey-grade work. Details: [Datum grids](coordinates.md#datum-grids),
[What isn't kept yet](coordinates.md#what-isnt-kept-yet),
[What it's suited for today](coordinates.md#what-its-suited-for-today).
