# GeoBeach-CL
High-resolution sandy beach polygon inventory (n=667) and GEE Random Forest pipeline for Chile.


Visor Web Interactivo (Acceso Abierto):
https://tomasv2-code.github.io/GeoBeach-CL/


Atributos disponibles (GeoBeachCL_667.geojson, 667Playas.shp, GeoBeach-CL.xlsx):

-id: Identificador numérico secuencial (0 a 666).

-Zona: Macro-región costera (Norte, Centro-Norte, Centro, Centro-Sur, Sur, Austral).

-Lon_cent / lat_cent: Coordenadas del centroide en grados decimales (WGS 84, EPSG:4326).

-area_m2: Superficie geodésica del polígono ($\text{m}^2$).

-perim_m: Perímetro geodésico del polígono ($\text{m}$).

-length_m: Longitud costera estimada ($\text{Perímetro} / 2$, en metros).

-compacidad: Índice de compacidad geométrica ($\text{Perímetro}^2 / (\text{Área} + 1)$).




Cómo citar

Si utilizas los datos o el código de GeoBeach-CL en tu investigación, por favor cita el repositorio [![DOI](https://zenodo.org/badge/github/1502716713.svg)](https://doi.org/10.5281/zenodo.25416793)

Veloso Valeria, T. (2026). tomasv2-code/GeoBeach-CL: GeoBeach-CL v1.0.0: Inventario de polígonos de arena (n=667) (Version V1.0.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25416794


Licencias

Este proyecto utiliza un esquema estándar de doble licencia para ciencia abierta:

Datos geoespaciales y tablas (Data/): Licencia Creative Commons Attribution 4.0 International (CC BY 4.0).

Código fuente y visor web (Scripts/, index.html): Licencia MIT.
