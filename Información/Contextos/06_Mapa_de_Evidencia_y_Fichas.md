---
id: CTX-06
version: 1.0
fecha_actualizacion: 2026-09-25
---

# Mapa de evidencia y fichas de los desarrollos

Este archivo orienta a un LLM; no es texto para copiar literalmente en la memoria. `Indice.md` y `Desarrollos/` son inmutables. Los notebooks se leen estáticamente —código y celdas explicativas— y no se ejecutan. Las rutas de datasets y salidas indicadas abajo son referencias observadas en el código original, no una configuración universal ni prueba de que los datos o archivos de salida sigan disponibles.

## Estados que debe distinguir la redacción

| Estado | Cuándo usarlo | Qué no permite afirmar |
|---|---|---|
| **Implementado y confirmado por Nelson** | Trabajo cuya realización confirmó Nelson, como las tareas CDC y sus modalidades. | Métricas, parámetros o estado actual no documentados. |
| **Observado en el código** | Consultas, uniones, reglas, transformaciones o instrucciones de exportación presentes en un notebook. | Que la celda se ejecutó en el estado conservado, que un archivo existe hoy o que hubo corrección productiva. |
| **Informado por Nelson** | Hechos comunicados por Nelson sin artefacto accesible, como el uso de dashboards de Looker Studio. | Frecuencia, cobertura, desempeño o contenido exacto de un dashboard no conservado. |
| **Propuesto o sujeto a validación** | Rediseños, reglas de negocio por confirmar o aplicaciones posteriores en QA/PRD. | Presentarlos como aprobados o implantados. |
| **Pendiente / no verificable** | Cifras sin procedencia completa, matriz de permisos ausente o métricas CDC no disponibles. | Completar el vacío por inferencia o con el título del índice. |

Un hecho puede tener más de una fuente. En caso de tensión, conservar la diferencia de alcance: la confirmación de Nelson establece que una actividad se realizó; el notebook permite describir el código conservado; el manual CDC describe los pasos; ninguno de ellos sustituye métricas o validación de negocio no disponibles. La bibliografía sustenta conceptos generales, no hechos internos de Copec. `Indice.md` define estructura, nunca evidencia.

## Mapa de fuentes por capítulo

| Capítulo o sección | Fuente para redactar | Límite obligatorio |
|---|---|---|
| 1. Contexto, problema y alcance | `00_Contexto_General.md`, `03_Casos_de_Uso.md` y `04_Contexto_Pipeline_CDC.md`; fuente institucional verificable para datos corporativos concretos. | Objetivos específicos aún no conservados; no usar el índice para afirmar origen S/4HANA, vulnerabilidades o correcciones. |
| 2. Estado del arte y marco conceptual | Bibliografía comprobada de `Referencias/` y documentación primaria pertinente; casos de uso solo como ilustración. | No atribuir a Copec una capacidad general de SAP, GCP o ADI solo por describirla teóricamente. |
| 3. Propuesta de solución | `02_Contexto_Tecnico_y_Metodologia.md`, `03_Casos_de_Uso.md`, `04_Contexto_Pipeline_CDC.md` y lectura estática de los notebooks cuando se describa el diseño derivado de ellos. | Separar procedimiento común, variantes por caso e implementación; no inventar una orquestación de los notebooks. |
| 4.1 Entorno y estructura | `02_Contexto_Tecnico_y_Metodologia.md` y seis notebooks. | Las características históricas del entorno no prueban configuración actual; no todas las fases aparecen en todos los notebooks. |
| 4.2 CDC e ingesta | `04_Contexto_Pipeline_CDC.md`, sección «Manual de creación» del PDF CDC y confirmaciones de Nelson. | La modalidad por tabla está confirmada; nombres, agrupación exacta, cron y métricas por tarea no lo están. |
| 4.3 Casos de uso | Notebook indicado en cada ficha de abajo; `03_Casos_de_Uso.md` como síntesis. | Narrar el desarrollo visible en código, no ejecución nueva, aprobación de negocio ni corrección en SAP. |
| 4.4 Reportes y dashboards | Instrucciones de exportación en los notebooks; relato de Nelson sobre Looker Studio; imágenes que aporte después. | Una función de exportación no prueba que el archivo se conserve; una imagen de ejemplo no prueba monitoreo continuo. |
| 5. Resultados | `Resultados/00_Registro_Provisional.md` solo como registro de candidatos y fuentes originales que se puedan identificar. | Capítulo reservado para después. No introducir cifras, comparaciones pre/post ni desempeño CDC sin procedencia verificable. |

## Fichas para el capítulo 4.3

### CU-01 Homologación de holdings — `NS_HOM_HOL.ipynb`

- **Fuentes observadas:** consultas BigQuery a `KNA1`, `KNB1`, `KNVV` y `TVV1T` bajo `ds_sap_qa`.
- **Desarrollo visible:** separación y limpieza de `BEZEI`; búsqueda de denominaciones similares o duplicadas; unión `KNVV`–`TVV1T` por `KVGR1`, relación con `KNB1` por `KUNNR` y consulta de nombres en `KNA1` para `KUNNR` y `KNRZE`. Se inspeccionan denominaciones distintas asociadas a clientes y relaciones.
- **Salida codificada:** llamada a exportación de tablas de reporte a Excel.
- **Límite:** no presentar la pertenencia final a un holding como regla validada ni los hallazgos como correcciones realizadas.

### CU-02 Centros de beneficio — `NS_RES_CEBE.ipynb`

- **Fuentes observadas:** extractos de `KNA1`, `KNB1` y varias particiones de `KNVV` leídos desde archivos; no consulta directa a BigQuery en este desarrollo.
- **Desarrollo visible:** normalización de `KUNNR` y `KNRZE`, combinación de particiones `KNVV`, unión con `KNB1` por `KUNNR`, segmentación de registros según `KNRZE` y controles de `KVGR2`/`KVGR3`; cruces adicionales por `KUNNR` y por la clave organizacional `KUNNR`–`VKORG`–`VTWEG`–`SPART`.
- **Salida codificada:** llamada a exportación de un reporte Excel.
- **Límite:** describir el diagnóstico y la preparación del rediseño, no una aplicación confirmada en QA o PRD.

### CU-03 Vistas de materiales — `NS_VST_MAT.ipynb`

- **Fuentes observadas:** consultas BigQuery a `MARA`, `MARC` y `MSTA` bajo `ds_sap_scp_prd`.
- **Desarrollo visible:** unión de `MARA`–`MARC` por `MATNR`, de `MSTA`–`MARA` por `MATNR`, interpretación de `PSTAT` y `STATM` con el diccionario de letras, construcción de estructuras por material y centro, y grillas de vistas para su revisión.
- **Salidas codificadas:** escrituras a tablas `ds_dq` mediante `pandas_gbq.to_gbq`.
- **Límite:** el notebook no tiene encabezado explícito «Data Quality». La ausencia de una vista no es por sí misma un error: depende de su aplicabilidad según las reglas entregadas por negocio. Las escrituras codificadas no prueban disponibilidad actual de las tablas de salida.

### CU-04 Contactos — `NS_CNT_BP.ipynb`

- **Fuentes observadas:** consultas BigQuery a `KNVK` y `ADR6` bajo `ds_sap_scp_prd_pm`; `KNVV` no es fuente de este caso.
- **Desarrollo visible:** unión `KNVK.PRSNR`–`ADR6.PERSNUMBER`; controles sobre formato y ausencia de teléfono/correo, duplicidad de `SMTP_ADDR`, `TELF1` y `PARNR`, además de exploración de similitud de nombres.
- **Salida codificada:** existe una función para exportar Excel; la llamada encontrada está comentada, por lo que el notebook no acredita por sí solo un archivo final generado.
- **Límite:** los duplicados señalados son candidatos; no se ha confirmado una resolución de identidad ni un *golden record* de Salesforce.

### CU-05 Auditoría de transacciones — `NS_AUD_TRX.ipynb`

- **Fuentes observadas:** `CDHDR`/`CDPOS` en `ds_sap_scp_tm2`, `ADCP` en `ds_sap_scp_tm2` y `USR21` en `ds_sap_scp_tm3`, según las consultas conservadas.
- **Desarrollo visible:** selección acotada por usuarios, transacciones y fechas; unión de documentos de cambio, unión `USR21`–`ADCP` por `PERSNUMBER`, normalización de identificadores de usuario y relación de modificaciones con atributos de usuario.
- **Salida codificada:** la llamada a `pandas_gbq.to_gbq` está comentada.
- **Límite:** no hubo matriz de permisos ni cruce de actividad con roles. Es trazabilidad de modificaciones observadas, no detección de transacciones fuera de perfil.

### CU-06 Auditoría de KNA1 — `NS_AUD_KNA1.ipynb`

- **Fuentes observadas:** `CDHDR`/`CDPOS` en `ds_sap_scp_tm2` y `KNA1` en `ds_sap_scp_prd`.
- **Desarrollo visible:** consulta y unión de documentos de cambio, normalización de identificadores y unión de la auditoría con `KNA1` mediante `OBJECTID`–`KUNNR`; preparación de campos de usuario, transacción, cambio y maestro de clientes.
- **Salida codificada:** escritura a una tabla `ds_dq` mediante `pandas_gbq.to_gbq`.
- **Límite:** no hay encabezado explícito «Data Quality» ni evidencia accesible de frecuencia o desempeño del dashboard. El notebook aún conserva algunos objetos de salida; revisar cualquier extracto antes de publicarlo, sin editar el archivo inmutable.

## Actividad 7: CDC

No se deriva de un séptimo notebook. Nelson confirmó que configuró y ejecutó varias tareas en AecorSoft Data Integrator para las tablas identificadas en los seis notebooks. `CDHDR` y `CDPOS` se configuraron en Append; las demás, en Merge. La sección «Manual de creación» documenta el procedimiento utilizado. No se conocen la agrupación exacta por tarea, los parámetros particulares de programación ni métricas operativas. No presentar esta actividad como teórica ni solicitar acceso futuro a la VM.
