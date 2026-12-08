# RetailPro — Análisis de ventas

## Descripción

RetailPro es un proyecto de análisis de datos orientado a explorar el desempeño comercial de un distribuidor de tecnología. Integra consultas SQL, preparación de datos y análisis con herramientas de inteligencia de negocios.

## Herramientas utilizadas

- **SQL Server y SSMS:** creación y consulta de la base de datos relacional.
- **Excel:** fuente de datos tabulares.
- **Power BI y Power Query:** preparación, transformación y modelado.
- **DAX:** creación de medidas e indicadores para el análisis.

## Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `ventas_tech_db.sql` | Creación, carga y validación de la base Ventas_Tech_DB. |
| `m4_consultas_negocio.sql` | Resumen mensual, ranking de productos y clientes recurrentes. |
| `m5_consultas_joins.sql` | Consultas con INNER JOIN, LEFT JOIN y UNION ALL. |

## Cómo ejecutar los scripts

1. Abrir SQL Server Management Studio y conectarse a una instancia de SQL Server con permisos para crear bases de datos.
2. Ejecutar `ventas_tech_db.sql` para crear y cargar la base Ventas_Tech_DB.
3. Ejecutar `m4_consultas_negocio.sql` para obtener los indicadores comerciales.
4. Ejecutar `m5_consultas_joins.sql` para analizar las relaciones entre ventas, clientes, productos y categorías.

## Consideraciones metodológicas

La clasificación Online/Presencial utilizada en una consulta de M5 es ilustrativa y no representa canales de venta reales.

Los resultados corresponden a los datos disponibles en el proyecto y deben interpretarse dentro de ese alcance.

## Autoría

Proyecto académico RetailPro — Data Analytics.
  ilustrativa y no representa canales reales de la base original.
- No deben interpretarse asociaciones como causas ni presentarse
  importes estimados como cifras contables sin validar su definición.
Estado del proyecto
El repositorio reúne scripts SQL y documentación asociada al proyecto
RetailPro. Mantener los archivos y resultados actualizados a medida que
se incorporen nuevas entregas.
