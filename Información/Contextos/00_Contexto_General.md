---
id: CTX-00
version: 2.1
fecha_actualizacion: 2026-09-25
---

# Contexto general

## Proyecto

Copec S.A. se encuentra en un proceso de migración de su ERP desde SAP ECC hacia SAP S/4HANA. La organización aprovechó esta transición para evaluar el estado de los datos relacionados con la migración y con procesos operacionales que dependen de ellos.

El trabajo se concentra en calidad de datos, completitud, consistencia, duplicidad y trazabilidad. También considera la auditoría de modificaciones realizadas en SAP mediante usuarios, transacciones, tablas, campos y fechas.

## Problema

Los datos maestros son utilizados por distintas áreas y líneas de negocio. Los criterios de registro no siempre son uniformes, por lo que pueden existir valores faltantes, duplicados, clasificaciones descentralizadas y relaciones inconsistentes.

Antes de una migración no basta con identificar campos vacíos. Es necesario comprender si el dato es aplicable, por qué se encuentra informado o ausente, qué proceso lo utiliza y qué impacto puede tener su condición.

## Objetivo general

Diseñar e implementar un procedimiento sistemático para perfilar, preparar, integrar, transformar y evaluar datos provenientes de SAP mediante herramientas de Ingeniería de Datos, con el propósito de apoyar su preparación para SAP S/4HANA y mejorar la trazabilidad de las modificaciones realizadas en datos maestros.

## Líneas de trabajo

1. Homologación de holdings.
2. Rediseño de estructuras de centros de beneficio para medios de pago.
3. Análisis de completitud de vistas de materiales.
4. Gestión y unificación de contactos para Business Partner.
5. Auditoría de transacciones y usuarios SAP.
6. Auditoría de modificaciones en el maestro de clientes `KNA1`.
7. Implementación de tareas CDC desde SAP hacia BigQuery.

Las primeras seis actividades se desarrollaron en notebooks Jupyter, que se conservan para estudiar el desarrollo realizado, no para ejecutarlos. Para las tablas utilizadas en esos desarrollos, Nelson configuró varias tareas CDC en AecorSoft Data Integrator sobre una máquina virtual de Copec. `CDHDR` y `CDPOS` utilizaron Append para auditoría; las demás tablas identificadas utilizaron Merge. La configuración general está descrita en esta carpeta; no se dispone aquí de datos replicados ni métricas de operación por tarea.

## Entorno

- Google Cloud Platform.
- BigQuery y varios datasets de trabajo.
- Jupyter Notebooks en formato `.ipynb`.
- Python 3.12.
- Pandas y NumPy como bibliotecas principales documentadas.
- Reportes Excel y dashboards de Looker Studio informados por Nelson como medios de visualización de inconsistencias. No se conserva acceso a los dashboards; las capturas o imágenes de ejemplo se incorporarán posteriormente y se identificarán como tales.

Los desarrollos utilizaron distintos datasets y fuentes: varios notebooks contienen consultas a BigQuery y el análisis de centros de beneficio lee extractos de datos. Tras finalizar la migración, se prevé utilizar datasets correspondientes a SAP S/4HANA. Esta descripción del trabajo original no implica que los notebooks deban ejecutarse ahora.

## Procedimiento común

1. Data Profiling.
2. Data Pre-Cleaning.
3. Data Blending.
4. Data Post-Cleaning.
5. Data Transformation.
6. Data Quality.

Data Quality debe tratarse como una actividad transversal del procedimiento, aunque no todos los notebooks conservan una sección final con ese nombre.

## Límite del contexto

Este archivo describe información estable. No contiene conteos, porcentajes ni resultados porque dependían del dataset y de las condiciones con que se obtuvieron. Tampoco afirma que una corrección haya sido aplicada en producción si solo fue analizada o preparada.
