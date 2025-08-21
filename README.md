# Interpolación Piezométrica con GDAL

Este proyecto genera **superficies interpoladas (GeoTIFF)** a partir de datos puntuales de pozos piezométricos en el **acuífero Conejos-Médanos**, empleando el método **IDW (Inverse Distance Weighting)** de GDAL.

## Descripción

- Los datos de entrada son coordenadas de pozos en **NAD27 / UTM zona 13N (EPSG:26713)** junto con los niveles piezométricos por año.  
- La interpolación se realiza con `gdal_grid`, definiendo:
  - Algoritmo **IDW** con potencia = 2.0.  
  - Límites espaciales expandidos con un **buffer** alrededor del polígono del acuífero (`aol_conejos.shp`) para evitar bordes recortados.  
  - Resolución espacial en metros/píxel (`-tr`).  
  - Sistema de referencia **EPSG:26713** asignado al raster de salida.  
- Los resultados se exportan como **GeoTIFFs** y se visualizan en mosaico, sobreponiendo el límite del acuífero para validación.

## Requisitos

- [Python 3.10+](https://www.python.org/)
- [GDAL](https://gdal.org/) (ejecutable `gdal_grid` disponible en PATH)
- Librerías Python:
  - `geopandas`
  - `rasterio`
  - `matplotlib`
  - `numpy`

## Uso

1. Prepara los datos de entrada (`.csv`) con las columnas:
   - `x_nad27` → coordenada X (m)
   - `y_nad27` → coordenada Y (m)
   - `valor`   → nivel piezométrico  

2. Ejecuta el script de interpolación:
   ```bash
   python generar_interpolacion.py
