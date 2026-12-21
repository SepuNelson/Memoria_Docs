---
id: CTX-02
version: 2.1
fecha_actualizacion: 2026-09-25
---

# Contexto técnico y metodología

## Entorno técnico

Las actividades 1 a 6 se desarrollaron en notebooks Jupyter con Python 3.12. Varios consultan distintos datasets de BigQuery; el desarrollo de centros de beneficio utiliza extractos de datos. El entorno informado disponía de 15,6 GB de RAM y 94,3 GB de almacenamiento. Pandas y NumPy aparecen como bibliotecas principales. Los notebooks se consultan para comprender el trabajo realizado; no se ejecutan en la preparación de esta memoria.

## Estructura de los notebooks

La organización general de los notebooks toma como referencia estas secciones, aunque no todas aparecen explícitamente ni contienen operaciones en cada actividad:

1. Librerías.
2. Funciones reutilizables.
3. Carga de fuentes de datos, ya sean datasets de BigQuery o extractos.
4. Data Profiling.
5. Data Pre-Cleaning.
6. Data Blending.
7. Data Post-Cleaning.
8. Data Transformation.
9. Data Quality.

La existencia de una sección en un notebook no demuestra que allí se haya ejecutado una operación. Los notebooks `NS_AUD_KNA1.ipynb` y `NS_VST_MAT.ipynb` no tienen una sección explícita de Data Quality; las variaciones se revisarán al redactar el capítulo correspondiente. El código parece organizado para reutilizar lógica entre ambientes mediante el cambio de referencias a las fuentes; esta característica debe describirse solo después de revisar estáticamente el código, sin pruebas de ejecución.

## Inventario técnico

| Actividad | Desarrollo realizado | Tablas o componentes principales |
|---|---|---|
| 1 | Homologación de holdings en Jupyter | `KNA1`, `KNB1`, `KNVV`, `TVV1T` |
| 2 | Análisis de centros de beneficio en Jupyter | `KNA1`, `KNB1`, `KNVV` |
| 3 | Análisis de vistas de materiales en Jupyter | `MARA`, `MARC`, `MSTA` |
| 4 | Análisis de contactos en Jupyter | `KNVK`, `ADR6` |
| 5 | Auditoría de transacciones y usuarios en Jupyter | `CDHDR`, `CDPOS`, `ADCP`, `USR21` |
| 6 | Auditoría de modificaciones de clientes en Jupyter | `CDHDR`, `CDPOS`, `KNA1` |
| 7 | Tareas CDC en AecorSoft Data Integrator | Varias tareas `Table CDC Group` desde SAP hacia BigQuery para las tablas de las actividades 1 a 6 |

Las actividades 1 a 6 se desarrollaron en notebooks. En la actividad 7, Nelson configuró varias tareas CDC en AecorSoft Data Integrator sobre una máquina virtual de Copec para las tablas utilizadas en esos desarrollos. `CDHDR` y `CDPOS` se configuraron en Append para auditoría; las demás tablas identificadas se configuraron en Merge para mantener datos actualizados. El desarrollo abarcó la creación de las tareas, la selección del origen SAP y el destino BigQuery, la configuración CDC y de replicación, la programación, la carga inicial, el guardado y la ejecución. No se dispone aquí de datasets replicados ni métricas por tarea.

**Nota interna para el LLM:** Nelson no tendrá acceso a la máquina virtual para revisar o administrar las tareas CDC. La descripción debe basarse en el procedimiento de implementación y en las tablas identificadas mediante lectura de los notebooks. No solicitar una comprobación futura de la VM, no trasladar esta limitación literalmente a la memoria y no presentar las tareas como teóricas o pendientes de implementación.

## Metodología

La contraparte de Copec planteó que el trabajo de limpieza de datos se guiara por los principios de DAMA y el ciclo Plan, Do, Check, Act (PDCA). Para cada actividad propuso evaluar inicialmente los datos y la fuente prioritaria, preparar cambios en el ambiente de aseguramiento de calidad (QA), validar los impactos sobre sistemas legados e integraciones y, tras la aprobación correspondiente, aplicar los cambios en producción (PRD) y documentarlos. Esta fue una secuencia de trabajo propuesta; su ejecución efectiva debe comprobarse por caso.

- **Plan:** comprender el problema, perfilar los datos, definir la fuente prioritaria y levantar reglas.
- **Do:** limpiar, integrar y transformar los datos; preparar cambios en QA cuando corresponda.
- **Check:** validar resultados, impactos e integraciones con las áreas involucradas.
- **Act:** ajustar las reglas, documentar el proceso y preparar una aplicación posterior cuando exista aprobación.

El trabajo se organizó mediante Scrum. Este dato puede mencionarse brevemente si aporta al relato metodológico, sin convertirlo en el eje de la memoria.

Las seis etapas de los notebooks describen el procesamiento de datos. El ciclo PDCA organiza planificación, validación y ajustes alrededor de ese procesamiento. Una etapa sin operaciones en un notebook debe describirse como no aplicada en ese caso, en vez de atribuirle transformaciones inexistentes.

## Trazabilidad del desarrollo

Para interpretar el desarrollo y cualquier cifra reportada, se debe recuperar, cuando exista, el origen de datos, ambiente, fecha, filtros, estado del código y conteos de control originales. Las uniones deben describirse con sus claves y cardinalidad observables en el código. Los identificadores SAP deben tratarse como códigos y no como cantidades. Esta revisión es documental y no requiere ejecutar notebooks.

## Limitación

Este contexto describe la estructura técnica, no sus resultados. Los resultados que puedan atribuirse a un dataset y a condiciones de obtención identificables se documentarán por separado al final del proyecto.
