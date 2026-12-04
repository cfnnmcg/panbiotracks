# Panbiotracks

A program to do tracks analysis, Léon Croizat's geometrical approach to biogeography (Croizat, 1958). Currently, it can build individual tracks, internal generalized tracks and generalized nodes. For more information about these concepts, please read the article mentioned in [How to cite](#how-to-cite). Its main functions are:

- Generate individual tracks from a list of locations in a comma-separated values (CSV) file and save the result to GeoPackage, GeoJSON or Shapefile (SHP).
- Construct internal generalized tracks (IGTs, see the associated paper) from a set of individual tracks and save the result to GeoPackage, GeoJSON, or SHP.
- Find generalized nodes (GNs, see the associated paper) from the intersections of generalized tracks and save the result to GeoPackage, GeoJSON, or SHP.
- Compute geometric congruence between individual tracks, by comparing their shape, distance and orientation. It returns a list of pairs of congruent shapes, along with a list of the groups or clusters found.

## How to run Panbiotracks

Panbiotracks can be run in two ways. You can clone this repository, install the appropriate dependencies and run `panbiotracks.py`. This ensures that you run the latests working version. You'll need Git and Python to be installed on your machine and to create a virtual environment.

### Cloning the repository and run from a virtual environment

Clone the repository and enter the directory:

```sh
$ git clone https://github.com/cfnnmcg/panbiotracks.git && cd panbiotracks
```

Create and activate a virtual environment using `venv` (depending on your machine, you may need to use `python3` instead of `python`), and install the required dependencies:

```sh
$ python -m venv venv

# If you're using Windows:
$ .\venv\Scripts\activate.bat

# If you're using Linux/macOS:
$ source ./venv/bin/activate

# Install dependencies
$ pip install .
```

And run Panbiotracks using Python:

```sh
$ python3 panbiotracks.py -h
```

### Self-contained executable

As an alternative, a self-contained executable is provided that can be used without installing Python or its dependencies. Go to the [Releases page](https://github.com/cfnnmcg/panbiotracks/releases) and download the appropriate file according to your operating system. Once downloaded, open the directory where you saved the executable and open it from a terminal window,  such as Windows Terminal, PowerShell, macOS Terminal or GNOME Terminal. For a more detailed explanation and usage examples, please refer to the [Wiki](https://github.com/cfnnmcg/panbiotracks/wiki).

## Basic usage

```sh
panbiotracks [MODE] -i [INPUT_FILE(S)] {-o [OUTPUT_FILE_OR_DIRECTORY]} {-of [OUTPUT_FILE_FORMAT]} {-dt [DISTANCE_THRESHOLD]} {-st [SIMILARITY_THRESHOLD]} {-ot [ORIENTATION_THRESHOLD]} {-icrs [CRS]}
```

To get basic help, type:

```sh
panbiotracks -h
```

For help with a specific mode:

```sh
panbiotracks [MODE] -h
```

To check Panbiotracks version, run:

```sh
panbiotracks -v
```

### Individual Tracks

```sh
panbiotracks I -i [SPECIES_LOCATIONS.csv] -o [OUTPUT_DIRECTORY] -of [OUTPUT_FORMAT]
```

Where `SPECIES_LOCATIONS.csv` is a single CSV file containing the columns `species,lat,lon`. `OUTPUT_DIRECTORY` is the name of the directory (folder) where the output files will be saved. If the input CSV file contains data for multiple taxa, Panbiotracks will generate an output file for each taxon, using the names in the `species` column. The optional parmeter `-of` specifies the file format in which the output file(s) will be saved.

### Internal Generalized Tracks

```sh
panbiotracks P -i [FILES_OR_PATH_WITH_WILDCARD] -o [OUTPUT_FILE] -of [OUTPUT_FORMAT]
```

Where `FILES_OR_PATH_WITH_WILDCARD` is a set of individual tracks files in the GeoPackage, GeoJSON or Shapefile format, or the path to a directory containing these files, that will be used to build the internal generalized track. `OUTPUT_FILE` is the path and/or name of the output file, **without** file extension. The optional parmeter `-of` specifies the file format in which the output file(s) will be saved.

### Panbiogeographic Nodes

```sh
panbiotracks N -i [FILES_OR_PATH_WITH_WILDCARD] -o [OUTPUT_FILE] -of [OUTPUT_FORMAT]
```

Where `[FILES_OR_PATH_WITH_WILDCARD]` is a set of generalized tracks files in the GeoPackage, GeoJSON or Shapefile format, or the path to a directory containing these files, that will be used to find generalized nodes. `OUTPUT_FILE` is the path and/or name of the output file, **without** file extension. If the output directory doesn't exists, Panbiotracks will create it. The optional parmeter `-of` specifies the file format in which the output file(s) will be saved.

### Computing geometric congruence

```sh
panbiotracks G -i [FILES_OR_PATH_WITH_WILDCARD] -st [SIMILARITY_THRESHOLD] -dt [DISTANCE_THRESHOLD] -ot [ORIENTATION_THRESHOLD] -icrs [PROCESSING_CRS]
```

Where `[FILES_OR_PATH_WITH_WILDCARD]` is a set of individual tracks files in the GeoPackage, GeoJSON or Shapefile format, or the path to a directory containing these files. The parmeteres `-st`, `-dt`, `-ot` and `-icrs` are optional. `SIMILARITY_THRESHOLD`, `DISTANCE_THRESHOLD` and `ORIENTATION_THRESHOLD` are decimal values between 0 and 1, that control how permissive or restrictive will be Panbiotracks when computing geometric congruence. If any of these parameters is not provided, Panbiotracks will use 0.1 as the default value. `[PROCESSING_CRS]` is a text string indicating the Coordinate Reference System which be used to compute the distances between tracks. It should be a value accepted by **Pyproj**. For more information, see <https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.from_user_input>. If not provided, Panbiotracks will use EPGS:4087.

## Input files

### For Individual Tracks

A comma-separated file (CSV) with three columns/headers: **species**, **lat** and **lon**, in that order. A single file can contain data from multiple taxa. Latitude and longitude data must be in decimal degrees.

```csv
species,lat,lon
species1,24.983,-105.883
species1,23.423,-104.26
species2,36.2942,-105.246
species2,38.183333,-106.207222
```

### For Internal Generalized Tracks

A set of files in GeoPackage, GeoJSON or ESRI Shapefile format, each one containing an individual track. There must be at least two of them, separated by a space. File paths can be relative or absolute.

```sh
/home/user/individual_track-1.gpkg /home/user/individual_track-2.geojson /home/user/individual_track-3.shp
```

It's possible to enter a path with wildcards, like

```sh
/home/user/*.gpkg
```

In this case, Panbiotracks will use *all* of the input files within the directory to build the generalized tracks.

### For Generalized Nodes

A set of files GeoPackage, GeoJSON or ESRI Shapefile format, each one containing a generalized track. There must be at least two of them, separated by a space. File paths can be relative or absolute.

```sh
/home/user/generalized_track-1.gpkg /home/user/generalized_track-2.geojson /home/user/generalized_track-3.shp
```

It's possible to enter a path with wildcards, like

```sh
/home/user/*.gpkg
```

In this case, Panbiotracks will use *all* of the input files within the directory to generate the generalized nodes.

### For computing geometric congruence

A set of files in GeoPackage, GeoJSON or ESRI Shapefile format, each one containing an individual track. There must be at least two of them, separated by a space. File paths can be relative or absolute.

```sh
/home/user/individual_track-1.gpkg /home/user/individual_track-2.geojson /home/user/individual_track-3.shp
```

It's possible to enter a path with wildcards, like

```sh
/home/user/*.gpkg
```

In this case, Panbiotracks will use *all* of the input files within the directory to build the generalized tracks.

## Output File Format

Optional argument. Specifies the format of the output file(s). Can be `gpkg` for GeoPackage, `gjs` for GeoJSON or `shp` for ESRI Shapefile. If this argument is not provided, Panbiotracks will save to the GeoPackage format by default.

```sh
-of {gpkg, gjs, shp}
```

## To do

- Update the program to generate generalized tracks and nodes that are more faithful to their formal definition.
- Improve algorithms.

## References

- Croizat, L.1958. Panbiogeography. Vols. 1 y 2. Published by the author, Caracas.
- Morrone, J. J. (2015). Track analysis beyond panbiogeography. Journal of Biogeography, 42(3), 413-425. <https://doi.org/10.1111/jbi.12467>

## Acknowledgements

This program was made as a fulfillment of the author for obtaining a M.Sc. degree in the Posgrado en Ciencias Biológicas, Universidad Nacional Autónoma de México, Mexico. The author thanks the Consejo Nacional de Humanidades, Ciencias y Tecnologías (CONAHCyT) for the support of this research through a graduate scholarship.

## How to cite

Castillo-García, C. F., Morrone, J. J., Salgado-Ugarte, I. H., & Espinosa, D. (2025). Panbiotracks: Software for track analysis. *Revista Mexicana de Biodiversidad*, 96, e965429-e965429. <https://doi.org/10.22201/ib.20078706e.2025.96.5429>
