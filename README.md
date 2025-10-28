# README

Autor:in Readme: Backhaus, Henrike (ORCID: 0000-0002-8793-4185)
Datum: 28.10.2025
Lizenz der Daten: https://creativecommons.org/licenses/by-nc-sa/4.0/
Lizenz Readme.md: https://creativecommons.org/publicdomain/zero/1.0/

In diesem Repositorium hinterlege ich GIS-Daten zum Fundort Tell Chuera, Syrien, die während der Bearbeitung meiner Dissertation angefallen sind und anfallen.

## Metadaten

### Projektfinanzierung

Die Ausgrabungsarbeiten wurden in verschiedenen Projektphasen finanziert durch die DFG (*Projektnummer 5300036*).

### Höhenplan1990Orthmann.shp

Beschreibung: Digitalisat des Höhenplans aus Orthmann 1990.
Erstellt von: Henrike Backhaus.

### TCH-Grid.shp

Beschreibung: Visuelle Darstellung des Ausgrabungsnetzes von Tell Chuera inklusive Nomenklatur der Quadranten.
Erstellt von: Henrike Backhaus.

### TCH1990PlanFarbe.tif

DEM erstellt aus Höhenplan1990Orthmann.shp.
Erstellt von: Henrike Backhaus

### lokales Bezugssystem (KBS)

WKT
PROJCRS["unknown",
    BASEGEOGCRS["unknown",
        DATUM["Unknown based on WGS 84 ellipsoid",
            ELLIPSOID["WGS 84",6378137,298.257223563,
                LENGTHUNIT["metre",1],
                ID["EPSG",7030]]],
        PRIMEM["Greenwich",0,
            ANGLEUNIT["degree",0.0174532925199433],
            ID["EPSG",8901]]],
    CONVERSION["unknown",
        METHOD["Transverse Mercator",
            ID["EPSG",9807]],
        PARAMETER["Latitude of natural origin",0,
            ANGLEUNIT["degree",0.0174532925199433],
            ID["EPSG",8801]],
        PARAMETER["Longitude of natural origin",0,
            ANGLEUNIT["degree",0.0174532925199433],
            ID["EPSG",8802]],
        PARAMETER["Scale factor at natural origin",1,
            SCALEUNIT["unity",1],
            ID["EPSG",8805]],
        PARAMETER["False easting",0,
            LENGTHUNIT["metre",1],
            ID["EPSG",8806]],
        PARAMETER["False northing",0,
            LENGTHUNIT["metre",1],
            ID["EPSG",8807]]],
    CS[Cartesian,2],
        AXIS["(E)",east,
            ORDER[1],
            LENGTHUNIT["metre",1,
                ID["EPSG",9001]]],
        AXIS["(N)",north,
            ORDER[2],
            LENGTHUNIT["metre",1,
                ID["EPSG",9001]]]]
Proj4
+proj=tmerc +lat_0=0 +lon_0=0 +k=1 +x_0=0 +y_0=0 +ellps=WGS84 +units=m +no_defs

