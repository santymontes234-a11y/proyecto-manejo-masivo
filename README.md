# Proyecto 8: Taxis de Nueva York (PySpark)

Análisis de viajes en taxi amarillo de NYC con PySpark: doble join con la tabla de zonas, limpieza, categorización con `when/otherwise`, agregaciones, Window Functions (top 5 destinos por barrio de origen), SQL sobre vistas temporales y media móvil.

## Datos
- Viajes (Parquet): https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
- Zonas (CSV): `taxi_zone_lookup.csv`

El notebook descarga los datos con `wget` en la carpeta `DATOS/` (no incluida en el repositorio).

## Cómo ejecutarlo
```bash
pip install pyspark jupyter
jupyter notebook proyecto8_taxis_nyc.ipynb
```
Requiere Java 8/11/17 instalado.
