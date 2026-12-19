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


Licencias

Este proyecto utiliza un esquema estándar de doble licencia para ciencia abierta:

Datos geoespaciales y tablas (Data/): Licencia Creative Commons Attribution 4.0 International (CC BY 4.0).

Código fuente y visor web (Scripts/, index.html): Licencia MIT.
